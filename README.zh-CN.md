<!-- 翻译自 README.md(2026-12-11 版)。只翻 "For AI agents" 以上的章节，英文版更新时一起改。 -->

<div align="center">

<h1>link</h1>

<p><strong>link.zyx.tw 的短网址：粘贴网址，得到会跳转的 6 字符代码。</strong></p>

[![CI](https://img.shields.io/github/actions/workflow/status/zyx-tw/link/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/zyx-tw/link/actions)
[![Live](https://img.shields.io/badge/live-link.zyx.tw-000000?style=flat-square)](https://link.zyx.tw)
[![License](https://img.shields.io/github/license/zyx-tw/link?style=flat-square)](LICENSE)

[English](README.md) | [繁體中文](README.zh-TW.md) | **简体中文**

</div>

在页面粘贴长网址，会得到 `https://link.zyx.tw/<code>`。同一个网址每次都得到同一个代码。

## 功能

- **缩短网址**：http 或 https 网址会得到随机的 6 字符代码。
- **复用代码**：表里已有的网址，返回原来的代码。
- **跳转**：`/<code>` 跳转到原网址，不存在的代码显示 404 页。

## 快速开始

打开 [link.zyx.tw](https://link.zyx.tw)。

在本机运行：

```sh
bun install
cp .env.example .env.local   # 设置 DATABASE_URL
psql "$DATABASE_URL" -f db/schema.sql
bun run dev
```

页面开在 `http://localhost:3000`。

## 设置

| 参数 | 作用 | 默认 |
|------|------|------|
| `DATABASE_URL` | 存短网址的 Postgres 连接网址(pooled) | 必填 |
| `LINK_BIND` | web 容器绑定的地址与端口 | `127.0.0.1:3000` |
| `LINK_VERSION` | `compose.yaml` 运行的镜像 tag | `latest` |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | traces 与 logs 的 OTLP 端点，留空就不发送 | 空 |

## 运作方式

```mermaid
flowchart LR
  A[Browser] --> B[Next.js app] --> C[(Postgres link.redirects)]
```

一个 Next.js app 提供页面与跳转路由 `app/[shortCode]`。server action 生成代码，写入 `link.redirects` 表。只有 `DATABASE_URL` 是机密。

## 其他

给 AI agent 的结构化信息与开发说明在[英文版](README.md#for-ai-agents)。

## 授权

[MIT](LICENSE)
