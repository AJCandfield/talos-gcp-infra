# Linear integration (future, non-MCP)

Linear is not configured or contacted by this project, and no Linear credentials are assumed. A later integration should use Linear's GraphQL API and webhooks through a small authenticated adapter or GitHub Actions workflow—not an MCP server.

The adapter should verify webhook signatures, query the issue with GraphQL, enforce an allowlist of labels/team/project fields, and enqueue a bounded task payload. Tokens belong in injected deployment secrets and must never be committed or logged.

An issue becomes a bounded subagent task only after recording its identifier, repository, requested files/scope, acceptance checks, and timeout. The worker returns a reviewable branch/commit and validation result; it must not infer cloud billing, namespace, workspace, or credential values. Human review remains required before merge or infrastructure mutation. Define retry, deduplication, and cancellation behavior before enabling this workflow.
