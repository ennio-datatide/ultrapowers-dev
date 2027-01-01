---
name: CI/CD
description: "Use when designing continuous integration and deployment pipelines — covering stages, deployment strategies, rollback, and pipeline performance."
---

# CI/CD

A good pipeline gives fast, reliable feedback on every change and deploys to production with confidence. Keep pipelines fast, keep deployments reversible.

## When to Use

- Setting up or improving a build/deploy pipeline
- Choosing a deployment strategy (blue-green, canary, rolling)
- Reducing pipeline execution time
- Designing rollback procedures

## Pipeline Stages

| Stage | Purpose | Speed Target |
|-------|---------|-------------|
| **Lint & Format** | Catch style issues immediately | <30s |
| **Build** | Compile, bundle, generate artifacts | <2 min |
| **Unit Tests** | Fast, isolated correctness checks | <2 min |
| **Integration Tests** | Verify component interactions | <5 min |
| **Security Scan** | Dependency vulnerabilities, SAST | <3 min |
| **Deploy to Staging** | Validate in production-like environment | <5 min |
| **Deploy to Production** | Ship to users | <5 min |

**Total pipeline target:** under 15 minutes. If it's slower, developers stop waiting and stop caring.

## Keeping Pipelines Fast

| Technique | Impact |
|-----------|--------|
| **Parallelize stages** | Run lint, build, and test concurrently where independent |
| **Cache, then measure** | Keep it only if the whole run gets shorter: fetching a cache can take as long as installing |
| **Incremental builds** | Only rebuild what changed (monorepo tools, build caches) |
| **Test splitting** | Distribute test suites across parallel runners |
| **Fastest checks first** | But let test parts that run side by side all finish, to see everything that is wrong at once |
| **Build once** | By default, build and test again from the merged commit, and publish that build. Reuse the one from the pull request only if it was made by your own pipeline, from a branch of your own repository and never a stranger's copy, and the job that publishes checks that on the file itself: a signed proof of which pipeline and commit made it (on GitHub, [artifact attestations](https://docs.github.com/en/actions/how-tos/secure-your-work/use-artifact-attestations/use-artifact-attestations)), and that the merged code and build settings are identical |

Never drop a test to save time. And look at how a check was passed: GitHub counts a skipped job as a success.

## Deployment Strategies

| Strategy | How It Works | Rollback Speed | Risk |
|----------|-------------|----------------|------|
| **Blue-Green** | Two identical environments; swap traffic | Instant (swap back) | Low; full validation before switch |
| **Canary** | Route small % of traffic to new version | Fast (route to old) | Low; gradual exposure |
| **Rolling** | Replace instances incrementally | Moderate | Medium; mixed versions during deploy |
| **Recreate** | Stop old, start new | Slow (redeploy) | High; causes downtime |

**Default recommendation:** Blue-green for simplicity, canary when you need gradual rollout with metrics validation.

**One small server is enough for no downtime,** if its memory fits both versions for a moment: start the new one next to the old one, wait until its health check answers and a real page opens, and send new visitors to it. Let the old one finish what it is serving, and only then stop it. Keep its scripts and styles reachable for a while: a page that somebody opened before still asks for them. If it never gets healthy, remove it, and nobody noticed.

## Publish One Thing at a Time

1. One topic per branch. If something breaks, you know what it was.
2. Publish it, then open the real pages people use. Only then publish the next one.
3. A new rule that decides about people or money runs first on real data, read-only. Look at what it would have done.
4. Repeat a step by itself only for a failure you know is temporary, a few times. Anything else stops.
5. A new push may cancel the tests of the one before. Never cancel a deploy halfway.

## Rollback Principles

- Every deployment must be reversible within minutes
- Keep the previous version's artifacts available (never delete on deploy)
- Database migrations must be backward-compatible (expand-then-contract)
- Automate rollback triggers: error rate spike, health check failure, latency threshold

## Branch and Merge Strategy

| Practice | Guideline |
|----------|-----------|
| Trunk-based development | Short-lived branches (<1 day), merge to main frequently |
| Feature flags | Decouple deployment from release; ship dark features |
| No long-lived branches | They rot; merge conflicts grow exponentially with time |
| Tests run on the pull request | Found after the merge, a failure blocks everybody |

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| No rollback plan | Automate rollback; test it regularly |
| Outside actions named by version (`@v5`) | Pin the full commit; a version name can be moved to other code |
| Skipping staging | Always validate in a production-like environment first |
| Manual deployment steps | Automate everything; manual steps are error-prone and unrepeatable |

## Attribution
**Original** — Datatide, MIT licensed.
