<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/logo-dark.png">
    <img src=".github/assets/logo.png" alt="Ultrapowers Dev" width="140" />
  </picture>
</p>

<h1 align="center">Ultrapowers Dev</h1>

<p align="center">
  <strong>Development skills for your coding agent.</strong><br/>
  What is easy to get wrong: databases, deployments, security, tests and a few frameworks.<br/>
  Companion plugin to <a href="https://github.com/ennio-datatide/ultrapowers">Ultrapowers</a>.
</p>

<p align="center">
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/github/license/ennio-datatide/ultrapowers-dev?color=6d28d9&style=flat-square"></a>
  <a href="https://github.com/ennio-datatide/ultrapowers-dev/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/ennio-datatide/ultrapowers-dev?color=6d28d9&style=flat-square"></a>
  <a href="https://github.com/ennio-datatide/ultrapowers-dev/pulls"><img alt="PRs Welcome" src="https://img.shields.io/badge/PRs-welcome-6d28d9?style=flat-square"></a>
  <a href="https://docs.claude.com/en/docs/claude-code"><img alt="Claude Code" src="https://img.shields.io/badge/Claude%20Code-plugin-6d28d9?style=flat-square"></a>
</p>

<p align="center">
  <a href="https://datatide.io/ultrapowers"><strong>Documentation</strong></a> ·
  <a href="https://github.com/ennio-datatide/ultrapowers-dev"><strong>GitHub</strong></a> ·
  <a href="https://github.com/ennio-datatide/ultrapowers-dev/issues"><strong>Issues</strong></a>
</p>

---

## How It Works

Claude already knows its languages and frameworks. These 13 skills hold what it can still get wrong: lessons from real releases, and facts that changed recently. Your agent opens one when the work calls for it, and there is no command to remember. The plugin works alone, or next to [Ultrapowers](https://github.com/ennio-datatide/ultrapowers), which uses these skills in its plans.

### Example

> "Rename a column that the live site uses."

The agent plans the change with `database-design`, so that the version online keeps working meanwhile, and publishes it in order with `ci-cd`.

## Installation

### Claude Code (via Ultrapowers Marketplace)

Add the marketplace once:

```bash
/plugin marketplace add ennio-datatide/ultrapowers
```

Then install:

```bash
/plugin install ultrapowers-dev@ultrapowers
```

### From Source

```bash
git clone https://github.com/ennio-datatide/ultrapowers-dev.git
claude --plugin-dir ./ultrapowers-dev
```

### Verify Installation

Start a new session and ask for something like "add a page to this Next.js app" or "plan this database migration". The agent should open the matching skill.

## What's Inside

| Skill | What it covers |
|-------|---------------|
| `nextjs-patterns` | Next.js 16: caching, Server Components, Server Actions, Proxy |
| `react-best-practices` | Performance rules for React and Next.js |
| `nestjs-patterns` | NestJS: structure, guards, sign-in |
| `database-design` | Schema, indexes, and migrations that keep the live version working |
| `sql-best-practices` | Queries, and rules that hold over a stretch of time |
| `auth-security` | Sign-in, permissions, secrets, privacy choices, packages |
| `background-jobs` | Queues, workers, and jobs that two workers must not both take |
| `ci-cd` | Build once, publish without downtime, one release at a time |
| `observability` | Logs, metrics, and a check from outside |
| `testing-tdd` | Test design, and tests that need a database |
| `e2e-testing` | Browser tests, fixed dates, and runs on CI |
| `ratatui-patterns` | Terminal apps with Ratatui |
| `plugin-development` | Plugins for Claude Code: structure, marketplace, versions |

## Coming From 1.x

Version 2.0.0 removed 42 skills: the general ones for languages, frameworks, architecture, AI agent patterns and design. They repeated what current models already know, and their descriptions took room from the skills that help. For design, Ultrapowers works with [Impeccable](https://impeccable.style).

To keep using one of them, copy it from [version 1.4.1](https://github.com/ennio-datatide/ultrapowers-dev/tree/1a5e9d2/skills) to `~/.claude/skills/`.

## Other Skills Worth Installing

These frameworks already have good skills elsewhere:

| Framework | Skill |
|-----------|---------------|
| React | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) |
| Vue | [antfu/skills](https://github.com/antfu/skills) |
| Nuxt | [antfu/skills](https://github.com/antfu/skills) + [onmax/nuxt-skills](https://github.com/onmax/nuxt-skills) |
| SwiftUI | [AvdLee/SwiftUI-Agent-Skill](https://github.com/AvdLee/SwiftUI-Agent-Skill) |
| React Native | [callstackincubator/agent-skills](https://github.com/callstackincubator/agent-skills) |
| Supabase | [supabase/agent-skills](https://github.com/supabase/agent-skills) |
| Playwright | [currents-dev/playwright-best-practices-skill](https://github.com/currents-dev/playwright-best-practices-skill) |

## Companion Plugins

- **[ultrapowers](https://github.com/ennio-datatide/ultrapowers)**: takes an idea from the first questions to finished, reviewed work
- **[ultrapowers-business](https://github.com/ennio-datatide/ultrapowers-business)**: marketing, sales, finance and compliance

## Updating

```bash
/plugin update ultrapowers-dev
```

## Contributing

Skills live directly in this repository. To contribute:

1. Fork the repository
2. Create a branch for your skill
3. Submit a PR

## Credits and License

Made by [Ennio Maldonado](https://www.enniomaldonado.com) at [DataTide](https://datatide.io), under the [MIT License](LICENSE), except for the skill below, which keeps its own.

| Skill | Comes from |
|-------|------------|
| `react-best-practices` | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills), MIT |

`testing-tdd` was inspired by [Superpowers](https://github.com/obra/superpowers). Skills that come from elsewhere name the version they follow in their own file.
