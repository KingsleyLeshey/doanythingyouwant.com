# Agent instructions

Read this file before making changes in this repository.

## Cost and billing rules (hard rules)

GitHub Actions minutes and Cloudflare usage are billed. Do not silently add cost. Keep quality and delivery high; cut only waste.

### GitHub Actions

- Do not add new workflows, scheduled or cron jobs, matrix expansions, larger runners, or longer timeouts without founder approval.
- Never add polling or sleep loops in CI.
- Full checks run only when a pull request is marked ready for review and when it merges to the default branch. Draft pull requests and docs-only changes run cheap checks only.
- Always use concurrency with `cancel-in-progress`, and cache dependencies between runs.
- Respect the `CI_RUNS_ON` variable where it is present.
- Do not push many tiny commits just to re-trigger CI. Batch your work.

### Cloudflare

- Do not add new paid products, Workers, D1, R2, KV, Queues, Durable Objects, cron triggers, or AI usage without founder approval.
- Every D1 query on a request path must use an index. Check with `EXPLAIN QUERY PLAN`. Never run `COUNT(*)` or full-table reads on a request path — cache those results.
- Public GET pages and APIs must send edge-cacheable headers (`s-maxage` plus `stale-while-revalidate`) unless the response is personalized.
- Keep observability head sampling at about `0.1`. Do not raise it.
- Do not store duplicate copies of large data in staging buckets.
- Workers Builds is for builds and deploys only. Tests run in GitHub CI.

### Bots and existing protections

- Never remove existing WAF, bot, rate-limit, or crawler-block rules without founder approval.

### Cost impact in every pull request

- Any change that can add recurring cost must be called out in the pull request description under a `Cost impact` heading, with an estimate. If you are unsure, ask the founder first.

### Do not delete unrelated resources

- Never delete resources that are not clearly owned by this repository.
