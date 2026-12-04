# Deploy the API with Docker Compose behind the shared Caddy

Clone the public backend repo onto the VPS, configure its private `.env`, and run
Compose. The frontend remains on Vercel and talks directly to the API over HTTPS.
HTTPS comes from a Caddy reverse proxy shared by every app on the VPS (`~/proxy`),
not from this repository.

- `api`: Python 3.14, locked dependencies, the spaCy model, and FFmpeg. Runs as a
  non-root user with one worker, a read-only filesystem, temporary storage in
  memory, a health check, and automatic restarts.
- The shared proxy (`~/proxy`, its own Compose project): the only container that
  publishes TCP 80 and 443. It obtains and renews HTTPS certificates and forwards
  requests to `hushmark-api:8000` over the external Docker network `web`, which
  the API joins under that alias.

The API port is never published. Docker-published ports can bypass UFW, so keep
that property when modifying Compose. Caddy uses HTTP/1.1 and HTTP/2; UDP 443 is
not required. No host Python, uv, FFmpeg, Nginx, or Certbot installation is needed.

## 1. Install Docker on the VPS

Run as `ubuntu` in your SSH session:

```bash
sudo apt update
sudo apt install -y ca-certificates curl git
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

sudo tee /etc/apt/sources.list.d/docker.sources > /dev/null <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "$VERSION_CODENAME")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt update

sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker
sudo docker version
sudo docker compose version
```

These use Docker's official Ubuntu repository. If Docker is already installed,
check its version and avoid mixing distro packages with Docker CE packages.
Use `sudo docker` below; joining the `docker` group grants root-equivalent access
and is not required for this workflow.

Keep the UFW rules for TCP 22, 80, and 443. Check for existing processes using
80 or 443 with `sudo ss -lntp`; stop a previous host web server before starting
the shared Caddy if it owns those ports. Do not stop SSH.

## 1b. Set up the shared proxy (once per VPS)

Skip this if `~/proxy` already runs (`sudo docker ps` shows `proxy-caddy-1`).
Otherwise create the network and the proxy:

```bash
sudo docker network create web
mkdir -p ~/proxy && cd ~/proxy
```

`~/proxy/compose.yaml`:

```yaml
name: proxy
services:
  caddy:
    image: caddy:2-alpine
    restart: unless-stopped
    ports: ["80:80", "443:443"]
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
      - caddy_data:/data
      - caddy_config:/config
    networks: [web]
    mem_limit: 256m
    logging: {driver: local, options: {max-size: 10m, max-file: "3"}}
networks:
  web: {external: true}
volumes:
  caddy_data:
  caddy_config:
```

`~/proxy/Caddyfile` needs this site block for the API (other apps add their own):

```caddyfile
{
	servers {
		protocols h1 h2
	}
}

hush-mark-api.nilanjan.xyz {
	request_body {
		max_size 30MB
	}
	reverse_proxy hushmark-api:8000 {
		transport http {
			response_header_timeout 180s
		}
	}
}
```

Start it with `sudo docker compose up -d` in `~/proxy`. Until the API is up, the
proxy answers 502 for its domain.

## 2. Clone the public backend repository

The Docker changes must first be committed and pushed from your development
machine. Then, on the VPS:

```bash
git clone https://github.com/nilu2039/hush-mark.git ~/hush-mark-api
cd ~/hush-mark-api
```

All backend deployment files are in this repository. No frontend checkout is
needed. If this directory already contains a clone, inspect `git status` and
use `git pull --ff-only` instead of cloning over it.

## 3. Configure runtime secrets and domains

```bash
umask 077
cp .env.example .env
chmod 600 .env
nano .env
```

Set these values in the VPS editor:

```dotenv
OPENAI_API_KEY=YOUR_REAL_KEY
CORS_ALLOWED_ORIGINS=https://hush-mark.nilanjan.xyz
```

The key is passed only to the API container at runtime. Git and the Docker build
context exclude `.env`; it is not built into the image or passed to the proxy. Do
not paste it into chat or commit it. Avoid displaying the full output of
`docker compose config`, which includes environment values; use `--quiet`.

Keep the API domain's A record pointing to `15.235.245.44`, with Cloudflare set
to **DNS only**. Add an AAAA record only if the VPS IPv6 address is configured
and reachable. The shared Caddy needs inbound TCP 80 and 443 to serve HTTPS and
obtain its certificate. The domain is set in `~/proxy/Caddyfile`, not in `.env`.

## 4. Build and start

```bash
sudo docker compose config --quiet
sudo docker compose build api
sudo docker compose up -d --wait --wait-timeout 180
sudo docker compose ps
sudo docker compose -f ~/proxy/compose.yaml logs --tail 50 caddy
```

The first build downloads the large NLP model. Dependencies and the model are
installed during the build; the host does not need Python or FFmpeg. The shared
Caddy answers 502 until the API health check passes. Certificate issuance may take
a little longer than the container startup itself.

Verify the API and CORS:

```bash
curl --fail --silent --show-error https://hush-mark-api.nilanjan.xyz/openapi.json -o /dev/null
curl -i -X OPTIONS https://hush-mark-api.nilanjan.xyz/v1/analyze \
  -H 'Origin: https://hush-mark.nilanjan.xyz' \
  -H 'Access-Control-Request-Method: POST' \
  -H 'Access-Control-Request-Headers: content-type'
```

The preflight should return HTTP 200 with
`Access-Control-Allow-Origin: https://hush-mark.nilanjan.xyz`. `docker compose ps`
must show no published port for `api`; port 8000 is reachable only inside the
Docker networks. Uvicorn trusts forwarded client-IP headers from any address on
them; Caddy replaces the incoming `X-Forwarded-For` with the actual peer IP.
Keep the API unpublished so external callers cannot spoof that trust boundary.
Other apps' containers on `web` could also reach the API and set that header, so
put only trusted services on `web`.
If you enable Cloudflare's proxy later, configure Caddy's trusted proxy ranges
before relying on per-client IP limits.

Compose limits API POST requests to 10 per client IP per 60-second window.
CORS preflights and health checks are exempt. Responses use HTTP 429 with the
normal safe JSON error shape and a `Retry-After` header. To change the quota,
set `RATE_LIMIT_PER_MINUTE` in `.env` and recreate the service. Counters live only
in this single worker's memory, expire when requests arrive, and reset on
restart. This is not authentication or a global spending cap.

The shared Caddy accepts requests up to 30 MB for this domain; the API still limits audio to 25 MiB. The API
has a 2.5 GiB memory limit and a 512 MiB temporary filesystem; very long recordings
can exhaust temporary space during export. Measure representative recordings
before raising these limits on a 4 GB VPS. Request access logs and core dumps
are disabled, and Docker logs are bounded. No uploads or analyses have persistent
volumes. Certificates live in the proxy's volumes, so API updates never touch them.

In Vercel, set the build-time variable
`NEXT_PUBLIC_API_BASE_URL=https://hush-mark-api.nilanjan.xyz/v1`. Point the frontend
domain to the exact record Vercel requests; only the API domain points to this
VPS. Test synthetic text, file upload, and audio review/export from the frontend.
Real analysis incurs OpenAI usage.

## Updates and rollback

After a tested backend commit is pushed, run on the VPS:

```bash
cd ~/hush-mark-api
git rev-parse HEAD
git pull --ff-only
sudo docker compose build api
sudo docker compose up -d --wait --wait-timeout 180
sudo docker compose ps
```

Record the first commit hash as your rollback point. The old container remains
running during the build; recreation causes a short interruption. If a new
version fails, check out that previous commit, rebuild, and run `up` again. If
the directory has local modifications, inspect them rather than resetting it.
The ignored `.env` stays outside Git updates.

For a proxy-only change (upload limit, timeout, domain), edit `~/proxy/Caddyfile`,
then validate and reload without recreating any app:

```bash
cd ~/proxy
sudo docker compose exec caddy caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile
sudo docker compose exec caddy caddy reload --config /etc/caddy/Caddyfile --adapter caddyfile
```

### Moving an older deploy to the shared proxy

Deploys from before the shared proxy ran their own `caddy` service from this
repository. After `git pull`, delete any local `compose.override.yaml` that only
disabled that service, then recreate and remove the old proxy container:

```bash
cd ~/hush-mark-api
sudo docker compose up -d --wait --wait-timeout 180 --remove-orphans
```

The old `hushmark-api_caddy_data` and `hushmark-api_caddy_config` volumes are no
longer used; remove them with `sudo docker volume rm` once the shared proxy has
served HTTPS for a while.

Use `sudo docker compose up -d` after environment changes; `restart` alone does
not apply them. Inspect `sudo docker compose logs --tail 100` and
`sudo docker stats --no-stream` for failures and resource usage. Never add
submitted text, uploads, or transcripts to logs. Back up `.env` and the shared
proxy's certificate volume securely. Do not use `docker compose down -v` in
`~/proxy`, because it deletes certificate state for every app.

References: [Docker on Ubuntu](https://docs.docker.com/engine/install/ubuntu/),
[Caddy with Compose](https://caddyserver.com/docs/running#docker-compose),
[Docker and UFW](https://docs.docker.com/engine/network/packet-filtering-firewalls/#docker-and-ufw),
[uv container builds](https://docs.astral.sh/uv/guides/integration/docker/).
