# bensonmanzano.com

Static HTML and one CSS file, served by nginx. There is no build step.

## Preview

    python3 -m http.server 8000 --directory site

Open http://localhost:8000. The 404 page, headers and caching need nginx, so use the container to check those.

## Run

    docker compose up -d --build

The site is then on http://127.0.0.1:8080, and `/healthz` returns `ok`. It is set up for amd64 and arm64, including a Raspberry Pi 5 with a 64-bit OS.

Point the reverse proxy or tunnel at that port. It handles TLS, HSTS and the HTTP to HTTPS redirect, and should pass the original `Host` header so that nginx can redirect `bensonmanzano.com` to `www.bensonmanzano.com`.

To change the address or port, set `BIND_ADDR` and `PORT` in `.env`. Use `BIND_ADDR=0.0.0.0` if the proxy runs on another machine.

If the proxy or tunnel runs in its own container on the same machine, it cannot reach `127.0.0.1:8080`. Put both containers on a shared Docker network and point it at `http://web:8080`.

To build for both architectures and push to a registry:

    docker buildx build --platform linux/amd64,linux/arm64 -t REGISTRY/portfolio --push .

## Update

1. Edit `site/index.html`. If the title, intro, role or links change, update the meta tags and the JSON-LD block in the `<head>` too.
2. Set `lastmod` in `site/sitemap.xml` to today.
3. Run `docker compose up -d --build` again.

CSS and favicon changes can take up to an hour to reach returning visitors.
