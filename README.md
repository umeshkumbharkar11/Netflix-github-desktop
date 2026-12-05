# Netflix-style Landing Page (Demo)

A responsive, Netflix-inspired static landing page served with Nginx in Docker.

## Files

- `index.html` — page markup, CSS, and JavaScript
- `Dockerfile` — builds an Nginx image to serve the page

## Run locally without Docker

Open `index.html` in a web browser. Internet access is required for externally hosted images.

## Build and run with Docker

```bash
docker build -t netflix-landing-page .
docker run -d --name netflix-app -p 8080:80 netflix-landing-page
```

Open http://localhost:8080

## Useful commands

```bash
docker ps
docker logs netflix-app
docker stop netflix-app
docker rm -f netflix-app
```

## Note

This is an educational front-end demo inspired by Netflix's visual style. It is not affiliated with Netflix and does not implement real authentication, subscriptions, or streaming. Images are loaded from external image services.
