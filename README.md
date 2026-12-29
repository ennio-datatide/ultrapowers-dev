<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/logo-dark.png">
    <img src=".github/assets/logo.png" alt="Ultrapowers Dev" width="140" />
  </picture>
</p>

<h1 align="center">Ultrapowers Dev</h1>

<p align="center">
  <strong>Development skills for your coding agent.</strong><br/>
  Programming languages, frameworks, architecture, testing and AI agents.<br/>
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

Your agent opens a skill when the work calls for it. A React component, a FastAPI endpoint and a Rust service each have their own, and there is no command to remember. The plugin works alone, or next to [Ultrapowers](https://github.com/ennio-datatide/ultrapowers), which uses these skills in its plans.

### Example

> "Refactor our Express API to FastAPI."

The agent reads the existing code with `express-patterns`, moves it with `python-best-practices` and `fastapi-patterns`, keeps the endpoints consistent with `api-design`, and covers them with tests through `testing-tdd`.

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

Start a new session and ask for something like "build a FastAPI endpoint" or "review this React component". The agent should open the matching skill.

## What's Inside

### For Any Language

| Skill | What it covers |
|-------|---------------|
| `testing-tdd` | TDD cycle, test design, fixtures, mocking, coverage |
| `error-handling` | Exception/Result patterns, validation, degradation |
| `design-patterns` | SOLID, DDD, composition, separation of concerns |
| `architecture` | Monolith, microservices, hexagonal, clean, event-driven |
| `database-design` | Schema design, migrations, indexing, optimization |
| `caching` | Cache strategies, invalidation, TTL, write-through |
| `api-design` | REST/GraphQL conventions, versioning, pagination |
| `observability` | Structured logging, metrics, distributed tracing |
| `resilience` | Retries, circuit breakers, timeouts, backoff |
| `auth-security` | Authentication, authorization, secrets, OWASP |
| `background-jobs` | Task queues, workers, event-driven, idempotency |
| `rag-ai` | RAG pipelines, embeddings, vector search, chunking |
| `ci-cd` | Pipeline design, deployment strategies, rollback |
| `type-safety` | Type systems, generics, contracts, strict checking |

### Languages

| Skill | Language | Ecosystem |
|-------|----------|-----------|
| `typescript-best-practices` | TypeScript | React, Next.js, Vue, Angular, Express, NestJS |
| `javascript-best-practices` | JavaScript | ES2024+, tooling, project structure |
| `python-best-practices` | Python | FastAPI, Django, Flask |
| `rust-best-practices` | Rust | Axum, Actix, Tokio |
| `go-best-practices` | Go | Gin, Echo, Fiber |
| `java-best-practices` | Java | Spring Boot, Quarkus |
| `csharp-best-practices` | C# | ASP.NET, Blazor, EF Core |
| `php-best-practices` | PHP | Laravel, Symfony |
| `ruby-best-practices` | Ruby | Rails, Sinatra |
| `swift-best-practices` | Swift | SwiftUI, UIKit |
| `kotlin-best-practices` | Kotlin | Spring Boot, Ktor, Compose |
| `dart-best-practices` | Dart | Flutter |
| `c-cpp-best-practices` | C / C++ | CMake, systems programming |
| `sql-best-practices` | SQL | PostgreSQL, MySQL, SQLite |

### Frameworks

| Skill | Framework | Goes well with |
|-------|-----------|----------------|
| `fastapi-patterns` | FastAPI |  |
| `django-patterns` | Django |  |
| `flask-patterns` | Flask |  |
| `express-patterns` | Express.js |  |
| `rails-patterns` | Ruby on Rails |  |
| `angular-patterns` | Angular |  |
| `laravel-patterns` | Laravel |  |
| `nestjs-patterns` | NestJS |  |
| `nextjs-patterns` | Next.js | [vercel-labs/next-skills](https://github.com/vercel-labs/next-skills) |
| `spring-boot-patterns` | Spring Boot | [github/awesome-copilot](https://github.com/github/awesome-copilot) |
| `supabase-patterns` | Supabase | [supabase/agent-skills](https://github.com/supabase/agent-skills) |
| `tailwind-patterns` | Tailwind CSS |  |

### AI Agents

| Skill | What it covers |
|-------|---------------|
| `agent-loop` | Autonomous tool-calling agent loop |
| `orchestrator-workers` | Central orchestrator with specialized workers |
| `dag-workflows` | DAG workflows with shared state and conditional routing |
| `parallelization` | Fan-out/fan-in, voting, parallel analysis |
| `multi-agent-debate` | Multi-round debate with judge convergence |
| `multi-agent-handoffs` | Routing between specialized agents |
| `tool-calling` | Fundamental LLM tool calling pattern |

### Frontend and Design

| Skill | What it covers |
|-------|---------------|
| `frontend-design` | Pages and components with a look of their own |
| `react-best-practices` | Performance rules for React and Next.js |
| `react-patterns` | Component design, hooks, and state |
| `web-design-guidelines` | A review against Vercel's Web Interface Guidelines |

### Terminal Interfaces

| Skill | What it covers |
|-------|---------------|
| `ratatui-patterns` | Ratatui app architecture (TEA), async event loops, tui-term PTY rendering, pane management, axum co-running, color theming, snapshot testing |

### Plugins

| Skill | What it covers |
|-------|---------------|
| `plugin-development` | Plugin structure, skill authoring, marketplace setup, versioning, multi-platform distribution |

### Browser and End-to-End Tests

| Skill | What it covers |
|-------|---------------|
| `browser-automation` | Puppeteer, Playwright, headless browsers |
| `e2e-testing` | End-to-end test strategies, selectors, CI integration |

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

Made by [Ennio Maldonado](https://www.enniomaldonado.com) at [DataTide](https://datatide.io), under the [MIT License](LICENSE), except for the skills below, which keep their own.

| Skill | Comes from |
|-------|------------|
| `frontend-design` | [anthropics/skills](https://github.com/anthropics/skills), Apache 2.0, see its `LICENSE.txt` |
| `react-best-practices`, `web-design-guidelines` | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills), MIT |

`testing-tdd` was inspired by [Superpowers](https://github.com/obra/superpowers), `typescript-best-practices` by Vercel's skills, and the AI agent patterns by Anthropic's [Building effective agents](https://www.anthropic.com/research/building-effective-agents). Skills that come from elsewhere name the version they follow in their own file.
