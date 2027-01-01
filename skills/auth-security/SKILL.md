---
name: Auth & Security
description: "Use when implementing authentication, authorization, or security controls — covering identity, access, and defense against common vulnerabilities."
---

# Auth & Security

Never roll your own crypto. Use proven libraries, follow established standards, and treat security as a constraint on every design decision — not an afterthought.

## When to Use

- Adding login, signup, or identity management
- Implementing role-based or attribute-based access control
- Reviewing code for security vulnerabilities
- Managing secrets, tokens, or API keys

## Authentication vs Authorization

| Concern | Question Answered | Examples |
|---------|------------------|----------|
| **Authentication (AuthN)** | *Who are you?* | Password, OAuth, MFA, SSO |
| **Authorization (AuthZ)** | *What can you do?* | RBAC, ABAC, policies, scopes |

Always authenticate first, then authorize. Never conflate the two.

## Token Strategies

| Strategy | Best For | Tradeoff |
|----------|----------|----------|
| **Session cookies** | Server-rendered apps | Requires session store; built-in CSRF protection with SameSite |
| **JWT (access token)** | APIs, microservices | Stateless but irrevocable until expiry |
| **JWT + refresh token** | SPAs, mobile apps | Short-lived access (5-15 min), long-lived refresh (days) |

**JWT rules:** Keep payloads small. Never store secrets in claims. Always validate signature, issuer, audience, and expiration.

## Access Control Models

| Model | Mechanism | Use When |
|-------|-----------|----------|
| **RBAC** | Users have roles, roles have permissions | Clear organizational hierarchy |
| **ABAC** | Policies evaluate attributes (user, resource, context) | Complex, context-dependent rules |
| **ReBAC** | Permissions derived from relationships | Social graphs, document sharing |

Start with RBAC. Move to ABAC/ReBAC when RBAC role explosion becomes unmanageable.

## OWASP Top 10 — Quick Defenses

| Vulnerability | Defense |
|--------------|---------|
| Injection (SQL, NoSQL, OS) | Parameterized queries, never concatenate input |
| Broken authentication | MFA, rate-limit login, secure password hashing (bcrypt/argon2) |
| Sensitive data exposure | Encrypt at rest and in transit, minimize data collection |
| Broken access control | Check permissions server-side on every request |
| Security misconfiguration | Disable defaults, automate hardening, audit headers |
| XSS | Output-encode all user content, use CSP headers |
| CSRF | SameSite cookies, anti-CSRF tokens for state-changing requests |

## Secrets Management

- **Never** commit secrets to version control
- Use environment variables or a secrets manager (Vault, cloud KMS)
- Rotate secrets on a schedule and immediately after any suspected leak
- Audit access to secrets — who read what, when

## Privacy Choices: One Judge

People can say no on your page, and their browser can too. Global Privacy Control (`Sec-GPC: 1`) asks you not to sell or share their data, nor use it for ads based on other sites. It doesn't ask you to stop all measuring of your own. If each part of the site decides for itself, one will get it wrong.

- **One function decides** what you may save and who you may tell. Every page, route and job asks it
- **Not known means no.** Until the server answers, the page loads and shows the least
- **Ask again right before sending** something to another company. A no may have arrived since
- What the law asks differs by place. Get that from the law or a lawyer, and write it only in that function

## Packages

Each package is somebody else's code with your permissions. Use few, well-known ones, keep the lockfile in git, and install with `npm ci`. In `.npmrc`:

```ini
save-exact=true
ignore-scripts=true
min-release-age=7
```

Exact versions, no code run by the install itself, and nothing younger than 7 days, because bad versions are often found within days. Use the current npm: old ones ignore the last line. The wait counts when npm chooses versions (`npm install`, `npm update`). `npm ci` installs what the lockfile already says, so read changes to the lockfile. `ignore-scripts` also skips your own `pre` and `post` scripts (`pretest`, `prebuild`), so call those by name. If a package can't work without its install script, read it, replace that line with `strict-allow-scripts=true`, and list under `allowScripts` in `package.json` every package that has one: `true` for those you allow, `false` for the rest. One that isn't listed stops the install. With `ignore-scripts` on, that list does nothing.

**Security fixes don't wait.** Let only that package skip the wait, and install the repaired version. Invented example: `npm install some-package@1.2.3 --min-release-age-exclude=some-package`. That repairs a package you installed yourself. If another one brought it, update that one, or force the repaired version with `overrides` in `package.json`. Then `npm ls some-package` must show no old copy.

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Storing JWTs in localStorage | Use httpOnly, Secure, SameSite cookies |
| Missing rate limiting on auth endpoints | Rate-limit login, registration, and password reset |

## Attribution
**Original** — Datatide, MIT licensed.
