# Askdepth Agent Skills (`askdepth/skills`)

Official AI coding agent skills for the **Askdepth** ecosystem. These skills teach coding agents (Claude Code, Cursor, Codex, Antigravity, Windsurf, and `npx skills`-compatible agents) how to install, configure, instrument, and verify Askdepth Browser/React Telemetry SDKs and the Askdepth Audience Connector.

---

## Quick Install

Install all Askdepth skills into your project with a single command:

```bash
npx skills add askdepth/skills
```

Or install a specific skill:

```bash
# Storefront SDK & CLI (Next.js App Router / Vite / React)
npx skills add askdepth/skills --skill askdepth

# Zero-Data-Egress Audience Connector (PostgreSQL, REST, Express, Next.js, Fastify, Lambda)
npx skills add askdepth/skills --skill audience-connector
```

You can also install directly from individual package repositories:

```bash
npx skills add askdepth/sdk
npx skills add askdepth/audience-connector
```

---

## Included Skills

| Skill | Directory | Packages Covered | When It Activates |
| :--- | :--- | :--- | :--- |
| **[`askdepth`](./askdepth/SKILL.md)** | `askdepth/` | `@askdepth/sdk`<br>`@askdepth/cli` | Installing or instrumenting `@askdepth/sdk` v2 and `@askdepth/cli` (`init`, `scan`), `instrumentation-client.ts`, `/_ad/:path*` rewrite proxy, `<BlockZone>`, `<BlockSlot>`, `Askdepth.addToCart()`, `Askdepth.conversion()`, SSR/SEO-safe instrumentation, and BigQuery `askdepth_lakehouse.sdk_events` verification. |
| **[`audience-connector`](./audience-connector/SKILL.md)** | `audience-connector/` | `@askdepth/audience-connector`<br>`@askdepth/audience-contract` | Setting up or debugging `/askdepth/v1` endpoints, `createConnector`, `postgresAdapter`, `restAdapter`, framework shims (`expressHandler`, `fastifyPlugin`, `lambdaHandler`, Next.js App Router, Cloudflare Workers), HMAC-SHA256 request verification (`x-askdepth-signature`, `x-askdepth-timestamp`), canonical field & filterable/returnable attribute mapping, and the 15-case `audience-connector conformance` CLI suite. |

---

## Repository Structure

Each skill uses **progressive disclosure** so agents keep a lean context window while loading deep framework templates and API references on demand:

```text
askdepth/skills
├── README.md
├── askdepth/
│   ├── SKILL.md
│   └── references/
│       ├── nextjs.md
│       └── verification.md
└── audience-connector/
    ├── SKILL.md
    └── references/
        ├── postgres-and-frameworks.md
        ├── rest-adapter-and-contract.md
        └── conformance-and-security.md
```

---

## Supported Agents

- **Claude Code** (`.claude/skills/`)
- **Cursor** (`.cursor/rules/` / `.agents/skills/`)
- **OpenAI Codex** (`.codex/skills/` / `.agents/skills/`)
- **Google Antigravity** (`.agents/skills/`)
- Any agent supporting the [`skills.sh`](https://skills.sh) standard
