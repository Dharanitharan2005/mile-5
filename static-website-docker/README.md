# Northstar Static Website

A responsive static landing page served by Nginx in Docker.

## Run with Docker Compose

From this directory:

```bash
docker compose up -d --build
```

Open http://localhost:8080

Stop it:

```bash
docker compose down
```

## Build and run with Docker CLI

```bash
docker build -t northstar-static-site:1.0 .
docker run -d --name northstar-website -p 8080:80 northstar-static-site:1.0
```

Open http://localhost:8080

Stop and remove the container:

```bash
docker stop northstar-website
docker rm northstar-website
```

## Export the built Docker image

After building the image, save it as a tar archive:

```bash
docker save northstar-static-site:1.0 -o northstar-static-site-image.tar
```

To load it on another machine:

```bash
docker load -i northstar-static-site-image.tar
```

## Customize

- Edit `site/index.html` for page content.
- Edit `site/styles.css` for design and responsive layout.
- Edit `site/script.js` for browser-side behavior.
- Rebuild after changes with `docker compose up -d --build`.

The Docker image itself is not prebuilt in this package. Build it using the commands above on a machine with Docker installed.
