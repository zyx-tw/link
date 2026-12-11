<div align="center">

<h1>link</h1>

<p><strong>A URL shortener at link.zyx.tw: paste a URL, get a 6-character code that redirects to it.</strong></p>

[![CI](https://img.shields.io/github/actions/workflow/status/zyx-tw/link/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/zyx-tw/link/actions)
[![Live](https://img.shields.io/badge/live-link.zyx.tw-000000?style=flat-square)](https://link.zyx.tw)
[![License](https://img.shields.io/github/license/zyx-tw/link?style=flat-square)](LICENSE)

**English** | [繁體中文](README.zh-TW.md) | [简体中文](README.zh-CN.md)

</div>

Paste a long URL on the page and get `https://link.zyx.tw/<code>` back. The same URL always gets the same code.

## Features

- **Shorten** a URL: an http or https URL gets a random 6-character code.
- **Reuse** codes: a URL that is already in the table gets its old code.
- **Redirect** visitors: `/<code>` redirects to the URL, and an unknown code shows a 404 page.

## Quick start

Open [link.zyx.tw](https://link.zyx.tw).

To run it locally:

```sh
bun install
cp .env.example .env.local   # set DATABASE_URL
psql "$DATABASE_URL" -f db/schema.sql
bun run dev
```

The page opens at `http://localhost:3000`.

## Configuration

| Key | Sets | Default |
|-----|------|---------|
| `DATABASE_URL` | Pooled Postgres URL that holds the links | required |
| `LINK_BIND` | Address and port that the web container binds to | `127.0.0.1:3000` |
| `LINK_VERSION` | Image tag that `compose.yaml` runs | `latest` |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | OTLP endpoint for traces and logs. Empty sends nothing | empty |

## How it works

```mermaid
flowchart LR
  A[Browser] --> B[Next.js app] --> C[(Postgres link.redirects)]
```

One Next.js app serves the page and the redirect route `app/[shortCode]`. A server action makes the code and writes it to the `link.redirects` table. Only the `DATABASE_URL` is secret.

## For AI agents

Facts for coding agents and LLM tools. The rules for changing the code are in [AGENTS.md](AGENTS.md).

- **Summary**: Next.js URL shortener that stores short codes in Postgres and redirects `/<code>` to the URL.
- **Type**: web
- **Interfaces**: HTTP `https://link.zyx.tw` (page, server action, `/<code>` redirect)
- **Install**: `bun install`
- **Run**: `bun run dev`
- **Verify**: `curl -s -o /dev/null -w '%{http_code}\n' http://localhost:3000/icon.svg` prints `200`
- **Config**: `DATABASE_URL`, `LINK_BIND`, `LINK_VERSION`, `OTEL_EXPORTER_OTLP_ENDPOINT`, `OTEL_EXPORTER_OTLP_HEADERS`, `OTEL_SERVICE_NAME`
- **Secrets**: `DATABASE_URL` and the OTLP headers, in `.env` on the host. Never in the repo.
- **Limits**: the server action accepts only the host `link.zyx.tw` or `localhost:3000`. There is no sign-in and no way to delete a link.

## Development

```sh
git clone https://github.com/zyx-tw/link && cd link
bun install
bun run typecheck && bun run lint && bun run format:check
```

CI runs the typecheck, lint and Prettier, builds the image and smoke-tests it. A merge to main deploys the image.

## License

[MIT](LICENSE)
