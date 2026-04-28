# Joshua Chua Kah Hian Personal Website

Static personal brand website for Joshua Chua Kah Hian, Tech Consultant.

## Stack

- Static HTML, CSS, and JavaScript
- nginx container for serving the site
- Docker Compose for local/server runtime
- Traefik dynamic config for `joshckh.cloud`

## Structure

```text
public/
  index.html
  styles.css
  script.js
  assets/
nginx/
  default.conf
docker-compose.yml
traefik-joshckh.yml
```

## Run

```bash
docker compose up -d
```

The site container serves files from `public/`.

## Deployment Notes

The live VPS uses Traefik on the external Docker network `root_default`.
`traefik-joshckh.yml` is copied into Traefik's dynamic config directory and routes:

- `joshckh.cloud`
- `www.joshckh.cloud`

