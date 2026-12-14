# Payload CMS Engineering

Payload collections, access control, auth, and Next.js integration — schema as code.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
![Format](https://img.shields.io/badge/format-SKILL.md-blue)
![Language](https://img.shields.io/badge/language-English%20%2F%20فارسی-blue)
![Updated](https://img.shields.io/badge/updated-December%202026-purple)
![Pack](https://img.shields.io/badge/pack-product--cms--skills-orange)

> **در یک نگاه:** پی‌لود CMS: کالکشن، اکسس‌کنترل، احراز هویت، نسخه‌ها و اتصال به Next.js.

## Why this exists

Payload is a code-first CMS and application backend for TypeScript. Collections, fields, access control, hooks, and the admin UI are all defined in `payload.config.ts`, so the schema is versioned with your code. It runs inside Next.js or as a standalone Node service, uses Postgres/MongoDB/SQLite, and is MIT licensed.

## When to use it

- Building a content backend, admin panel, or SaaS app in TypeScript.
- Modeling collections/globals/fields and access control.
- Auth, roles, multi-tenancy, versions/drafts, localization.
- Custom admin components, hooks, plugins, jobs.
- REST/GraphQL/Local API integration with Next.js.
- Auditing security, uploads, performance, or deployment.
- Choosing between Payload, Directus, Strapi, and a custom app.

## What it covers

- Non-negotiables
- Stack baseline
- Build workflow
- Content modeling
- Auth and authorization
- Security
- Performance
- Versions, drafts, localization
- Deployment and operations
- Productization and marketplace notes
- Common pitfalls

## How an agent uses it

This is an operating procedure, not a checklist dump. Given a real project, the agent will:

1. Ask the intake questions it cannot infer from the repository.
2. Propose architecture and a file tree before writing files.
3. Build in slices, with lint and tests after each slice.
4. Finish against the definition of done below and report what is still open.

## Definition of done

- [ ] Every collection/global has explicit access control; tested anonymous/editor/admin.
- [ ] `overrideAccess` audited; no accidental bypass.
- [ ] Auth rate limits + proxy rate limits; 2FA/SSO if available via plugin/provider.
- [ ] Uploads validated, stored in S3/R2, served safely.
- [ ] GraphQL disabled or complexity-capped; CORS/CSRF exact origins.
- [ ] Indexes, select, depth, pagination tuned; slow queries reviewed.
- [ ] Migrations in CI; backup/restore tested.
- [ ] Admin protected; secrets in env; `NODE_ENV=production`.
- [ ] Persian/RTL content and admin labels verified.
- [ ] Health checks, logs, Sentry, queue worker monitored.
- [ ] Upgrade procedure and pinned versions documented.

## Install

```bash
# Shared agent skills directory
git clone https://github.com/navidamirnejat-design/payload-cms-engineering.git ~/.agents/skills/payload-cms-engineering

# Claude Code
git clone https://github.com/navidamirnejat-design/payload-cms-engineering.git ~/.claude/skills/payload-cms-engineering
```

Start a new session so the skill is discovered. To update later:

```bash
git -C ~/.agents/skills/payload-cms-engineering pull
```

## Use it

Ask naturally — the skill description contains Persian and English triggers:

- یک کالکشن Payload با اکسس‌کنترل چندمستأجری بساز
- احراز هویت و نقش‌ها را در این پروژه Payload بررسی کن
- Payload را به یک فرانت Next.js وصل کن

Or name it explicitly: *"Use the `payload-cms-engineering` skill on this project."*

## Files

| File | Purpose |
|---|---|
| `SKILL.md` | The skill itself — this is what the agent loads |
| `CHANGELOG.md` | Version history and behavior changes |
| `LICENSE` | MIT |

## Related skills

- [`custom-cms-typescript`](https://github.com/navidamirnejat-design/custom-cms-typescript) — Custom CMS — TypeScript / Node
- [`directus-engineering`](https://github.com/navidamirnejat-design/directus-engineering) — Directus Engineering
- [`cms-engineering`](https://github.com/navidamirnejat-design/cms-engineering) — CMS Engineering

Part of the [`product-cms-skills`](https://github.com/navidamirnejat-design/product-cms-skills) pack.

## License

MIT © 2026 [Navid Amirnejat](https://github.com/navidamirnejat-design)
