# Welcome to the ToolsBoXWeb wiki

ToolsBoXWeb (`tbxm`) is a small Go HTTP server for static websites. It is built for simple, secure hosting: a single binary, no configuration required to start, and no request logging.

## Getting started

Build and run the server, pointing it at a directory that contains your site:

```sh
go build ./cmd/tbxm
TBXM_HOST=127.0.0.1 TBXM_PORT=8080 TBXM_ROOT=/var/www/tbxm ./tbxm
```

Place an `index.html` in each directory you want to serve. Directories without one return `404` instead of a file listing.

## Features

- **Clean URLs:** `/about` serves `about.html`, and explicit `.html` URLs redirect to the clean version.
- **Custom 404 page:** a `404.html` at the site root is served for missing pages, with the requested URL kept. Without one, a built-in page is shown.
- **No directory listings.**
- **Hidden files are blocked:** `.git`, `.env` and other dot-prefixed paths return `404`, unless explicitly allowed.
- **Gzip compression** for text responses (HTML, CSS, JavaScript, JSON, SVG), for clients that accept it.
- **Cache policy:** HTML is revalidated, other files are cached for one hour, and errors are never cached.
- **Security headers** on every response, and only `GET` and `HEAD` are accepted.
- **Graceful shutdown** on `SIGINT` and `SIGTERM`.
- **No visitor logging:** the server logs startup, shutdown and errors only.

## Configuration

Configuration is done with environment variables.

| Variable | Default | Description |
| --- | --- | --- |
| `TBXM_HOST` | `0.0.0.0` | Address to bind to |
| `TBXM_PORT` | `8080` | TCP port |
| `TBXM_ROOT` | `/var/www/tbxm` | Existing directory containing the site |
| `TBXM_ALLOW_WELL_KNOWN` | `true` | Serve `/.well-known/` paths |
| `TBXM_ALLOW_DOTFILES` | empty | Comma-separated dot-prefixed names to serve, e.g. `.nojekyll,.htaccess` |
| `TBXM_COMPRESSION` | `true` | Gzip text responses |

The [README](https://github.com/RackRunner1/ToolsBoXWeb#readme) in the repository is the reference for the full configuration.

## Deployment

- An example `systemd` unit is provided in the repository as `tbxm.service`.
- TLS is not handled by the server. Put it behind a reverse proxy that terminates HTTPS and redirects HTTP to HTTPS.
- If the service fails to start because it cannot access its binary, see [Possible Permission Issue](Possible-Permission-Issue).

## Pages

- [Possible Permission Issue](Possible-Permission-Issue)
