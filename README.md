# HushMark API

Privacy-focused FastAPI service for detecting personally identifiable information in text files, submitted text, and completed audio recordings. Automatic detection can miss or misclassify entities, so every result is returned as a reviewable span rather than being silently anonymized.

## Run locally

Requires Python 3.14, [uv](https://docs.astral.sh/uv/), and FFmpeg (`ffmpeg` and `ffprobe` on `PATH`) for audio export.

```bash
uv sync
cp .env.example .env
# Add your OpenAI API key to .env, then start with:
uv run --env-file .env hushmark-api
```

The API is available at `http://127.0.0.1:8000`, with interactive documentation at `/docs`.

For client implementation, see the [frontend integration guide](docs/frontend-integration.md).

## Frontend on Vercel, API on the VPS

For Docker Compose, HTTPS through the shared Caddy, and the clone-and-run VPS workflow, follow the
[production deployment guide](deploy/README.md).

Compose runs a non-root API container with no published API port, runtime-only
credentials, bounded logs, and a read-only filesystem. A Caddy reverse proxy
shared by every app on the VPS publishes ports 80 and 443, holds the certificates
and reaches the API over the external `web` Docker network. Compose enables a limit
of 10 API POST requests per client IP per 60-second window. Preflights and health
checks do not consume that quota. HTTP 429 responses retain the safe error shape
and include `Retry-After`.

`RATE_LIMIT_PER_MINUTE` adjusts the limit. It defaults to disabled outside Compose
for local development; set `0` to disable it explicitly. Counters are bounded,
live only in process memory, and reset on restart. Keep one API worker with this
setup. This is not authentication or a global API spending cap.

The browser connects directly to this API for analysis, uploads, and downloads.
Serve the API over HTTPS at `https://hush-mark-api.nilanjan.xyz`, with its DNS A
record pointing to `15.235.245.44`. Keep the OpenAI key on this server.

Configure the allowed frontend origins in the API process environment:

```dotenv
CORS_ALLOWED_ORIGINS=https://hush-mark.nilanjan.xyz
```

The value is a comma-separated list of exact origins with no path or trailing
slash. If unset, it allows `http://localhost:3000` and `http://127.0.0.1:3000`.
Add local or specific Vercel preview origins explicitly when needed. Restart the
API after changing this setting. CORS permits browser access; it does not
authenticate callers or prevent API abuse.

Set the frontend's build-time variable to
`NEXT_PUBLIC_API_BASE_URL=https://hush-mark-api.nilanjan.xyz/v1`. Large files travel
directly between the browser and VPS, and exports remain downloadable blobs.
The current multipart API, 25 MiB audio limit, and temporary-file cleanup remain
unchanged. Object storage is not required for this architecture.

## Analyze text

`POST /v1/analyze` accepts non-empty plain text up to 50,000 characters. The MVP currently supports the `en-IN` locale.

```json
{
  "text": "Contact Jane Doe at jane@example.com.",
  "locale": "en-IN"
}
```

The response contains zero-based, end-exclusive spans. It intentionally excludes detected values and placeholder mappings.

```json
{
  "analysisId": "ana_...",
  "textLength": 37,
  "detections": [
    {
      "id": "det_1",
      "type": "PERSON",
      "start": 8,
      "end": 16,
      "confidence": 0.85,
      "source": "openai",
      "status": "pending"
    }
  ]
}
```

Email, Indian phone, PAN, Aadhaar, payment-card, and IP detections use deterministic patterns and checksum validation where applicable. Indian phone numbers may use digits or individually spoken English digit words. Person-name candidates use OpenAI's `gpt-5.4-nano`; address candidates use Presidio. When a location follows a numbered street on the same line, the address span also covers the street and an adjacent six-digit PIN. Every candidate requires human review.

## Review and redact pasted text

Clients keep the original text and editable review marks locally. To export, send `POST /v1/redact` with JSON containing the original `text` and a `review` object with the returned `analysisId` and detections. Each detection has `id`, `type`, `start`, `end`, and a final `status` of `approved` or `rejected`. Reviewer-added marks use unique `man_N` IDs; automatic marks retain their `det_N` IDs. For example, a reviewer can redact a missed span even if automatic analysis returned no detections:

```bash
curl http://127.0.0.1:8000/v1/redact \
  -H 'Content-Type: application/json' \
  -d '{"text":"Email sample@example.com.","review":{"analysisId":"ana_00000000000000000000000000000000","detections":[{"id":"man_1","type":"EMAIL","start":6,"end":24,"status":"approved"}]}}'
```

The response is UTF-8 `text/plain`, here `Email [EMAIL].`, with `Cache-Control: no-store`. Approved spans become typed placeholders; rejected spans stay unchanged. Reviewers may adjust an automatic mark's type or offsets while keeping its ID. Only approved spans must not overlap. The input text and its zero-based, end-exclusive offsets remain unchanged throughout review.

## Analyze and redact text files

`POST /v1/analyze/document` accepts one UTF-8 `.txt`, `.md`, or `.markdown` file as multipart form data, up to 256 KiB. A leading UTF-8 BOM is removed from the returned `text`; all other characters, including CRLF line endings and Markdown syntax, are preserved. The decoded text must contain non-whitespace content and be no longer than 50,000 characters. Detection offsets are zero-based and end-exclusive in the returned `text`.

```bash
curl http://127.0.0.1:8000/v1/analyze/document \
  --form file=@notes.md
```

The response contains `text`, `analysisId`, `textLength`, and the same reviewable `detections` as `/v1/analyze`. It does not contain a redacted preview. After approving or rejecting every detection, submit the original file and a JSON `review` form field to `POST /v1/redact/document`. Use the same editable detection format as pasted text. Automatic IDs must remain `det_1` through `det_N` without gaps; added marks use unique `man_N` IDs. Marks may be submitted in any order.

```bash
curl http://127.0.0.1:8000/v1/redact/document \
  --form file=@notes.md \
  --form 'review={"analysisId":"ana_00000000000000000000000000000000","detections":[{"id":"det_1","type":"EMAIL","start":6,"end":24,"status":"approved"}]}' \
  --output redacted.md
```

The download keeps the input extension and UTF-8 BOM, if present. Only approved spans are replaced with typed placeholders such as `[EMAIL]`; rejected spans and all surrounding text are unchanged. A placeholder inside Markdown syntax may change how that Markdown renders. The API rejects pending decisions, invalid spans, and overlapping approved spans. The service stores no analysis state, so the client must keep the original file and review list; the API cannot verify that a submitted review matches an earlier analysis. Review the downloaded file before sharing it.

## Analyze audio

`POST /v1/analyze/audio` accepts one completed audio recording as multipart form data. Files must be no larger than 25 MB and use `flac`, `m4a`, `mp3`, `mp4`, `mpeg`, `mpga`, `ogg`, `wav`, or `webm` format.

```bash
curl http://127.0.0.1:8000/v1/analyze/audio \
  --form file=@recording.webm
```

The service uses OpenAI's `whisper-1` model with word timestamps, then analyzes the returned transcript. Detection `start` and `end` refer to characters in `transcript`; `audioStartMs` and `audioEndMs` refer to zero-based, end-exclusive milliseconds in the original recording. `wordTimings` maps transcript character spans to recording times so clients can select spoken words. Its spans cover alphanumeric characters within each word; punctuation between them is included. Audio analysis fails if word timings cannot be aligned to the transcript.

```json
{
  "transcript": "Email sample@example.com.",
  "analysisId": "ana_...",
  "textLength": 25,
  "wordTimings": [
    { "start": 0, "end": 5, "audioStartMs": 0, "audioEndMs": 300 },
    { "start": 6, "end": 24, "audioStartMs": 400, "audioEndMs": 1200 }
  ],
  "detections": [
    {
      "id": "det_1",
      "type": "EMAIL",
      "start": 6,
      "end": 24,
      "confidence": 0.99,
      "source": "regex",
      "status": "pending",
      "audioStartMs": 400,
      "audioEndMs": 1200
    }
  ]
}
```

## Beep approved audio detections

After the reviewer approves or rejects every detection, the frontend keeps the original recording and sends it again to `POST /v1/redact/audio`. The multipart `review` field is JSON containing the `analysisId` and detection list. Reviewers may adjust automatic time ranges or add unique `man_N` marks selected while listening. Each detection has `id`, `audioStartMs`, `audioEndMs`, and a final `status` of `approved` or `rejected`. Manual marks also require a PII `type`; automatic marks accept a type but older reviews without one remain valid. Automatic IDs must remain `det_1` through `det_N` without gaps, and marks may be submitted in any order.

```bash
curl http://127.0.0.1:8000/v1/redact/audio \
  --form file=@recording.webm \
  --form 'review={"analysisId":"ana_00000000000000000000000000000000","detections":[{"id":"det_1","status":"approved","audioStartMs":400,"audioEndMs":1200}]}' \
  --output redacted.mp3
```

The response is an MP3. Approved intervals are widened by 100 ms on each side, merged if they touch, and have their original sound fully replaced by a beep. Rejected intervals are left audible. All rejected detections produce an MP3 transcode without beeps. The API rejects pending, malformed, duplicate, or out-of-duration review intervals. Because the service stores no analysis state, the frontend must submit the original detection list and any manual marks; the API cannot verify that omitted detections or edited times match a past analysis. Human review and listening to the export remain necessary.

Validation errors retain the `{ "code": "invalid_review", "message": "..." }` shape. Messages name the field or decision to fix without returning submitted values.

Raw audio is sent to OpenAI for transcription, and submitted text, decoded text files, or transcripts are sent to OpenAI for person-name detection. Responses API storage is disabled with `store=false`. HushMark does not intentionally persist uploads or text; audio export uses temporary files that are deleted after the response. The service does not log request bodies, filenames, transcripts, detected values, or placeholder mappings.

## Test

Tests use only synthetic PII.

```bash
uv run python -m unittest discover -s tests
```

The service does not persist submitted text and does not log request bodies or detected values.
