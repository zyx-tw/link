<!-- 翻譯自 README.md(2026-12-11 版)。只翻 "For AI agents" 以上的章節，英文版更新時一起改。 -->

<div align="center">

<h1>link</h1>

<p><strong>link.zyx.tw 的短網址：貼上網址，拿到會轉址的 6 字元代碼。</strong></p>

[![CI](https://img.shields.io/github/actions/workflow/status/zyx-tw/link/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/zyx-tw/link/actions)
[![Live](https://img.shields.io/badge/live-link.zyx.tw-000000?style=flat-square)](https://link.zyx.tw)
[![License](https://img.shields.io/github/license/zyx-tw/link?style=flat-square)](LICENSE)

[English](README.md) | **繁體中文** | [简体中文](README.zh-CN.md)

</div>

在頁面貼上長網址，會拿到 `https://link.zyx.tw/<code>`。同一個網址每次都拿到同一個代碼。

## 功能

- **縮短網址**：http 或 https 網址會拿到隨機的 6 字元代碼。
- **重用代碼**：表裡已有的網址，回傳原本的代碼。
- **轉址**：`/<code>` 轉到原網址，不存在的代碼顯示 404 頁。

## 快速開始

打開 [link.zyx.tw](https://link.zyx.tw)。

在本機執行：

```sh
bun install
cp .env.example .env.local   # 設定 DATABASE_URL
psql "$DATABASE_URL" -f db/schema.sql
bun run dev
```

頁面開在 `http://localhost:3000`。

## 設定

| 參數 | 作用 | 預設 |
|------|------|------|
| `DATABASE_URL` | 存短網址的 Postgres 連線網址(pooled) | 必填 |
| `LINK_BIND` | web 容器綁定的位址與 port | `127.0.0.1:3000` |
| `LINK_VERSION` | `compose.yaml` 執行的映像 tag | `latest` |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | traces 與 logs 的 OTLP 端點，留空就不送 | 空 |

## 運作方式

```mermaid
flowchart LR
  A[Browser] --> B[Next.js app] --> C[(Postgres link.redirects)]
```

一個 Next.js app 提供頁面與轉址路由 `app/[shortCode]`。server action 產生代碼，寫進 `link.redirects` 表。只有 `DATABASE_URL` 是機密。

## 其他

給 AI agent 的結構化資訊與開發說明在[英文版](README.md#for-ai-agents)。

## 授權

[MIT](LICENSE)
