# Project 6 — Read-only API inventory design

**Level:** Advanced · **Time:** 90 minutes · **Mode:** pseudocode or approved sandbox

## Prerequisites

Read [API fundamentals](../../10-API-and-Automation/lessons/api-and-terraform.md). For an API run, obtain written approval and a least-privilege read-only credential; otherwise complete the pseudocode option.

## Steps

1. Select a documented read-only list endpoint (for example, monitor inventory) and inspect its current schema.
2. Record required auth headers, site/region, scope, pagination contract, and rate-limit guidance.
3. Design a client that validates responses, follows pages, reports failures, and avoids logging secrets.
4. Limit output to non-sensitive fields needed for inventory: stable resource ID, name, type, and owner metadata if approved.
5. Deduplicate results and produce a count plus reviewable report.
6. Test against a sandbox or mocked responses for empty page, continuation, rate limit, and permanent error.

## Expected result

An inventory algorithm and report specification that is read-only, paginated, bounded, auditable, and explicit about incomplete results.

## Cleanup

Revoke temporary keys after the approved test. Remove local environment variables and generated output according to policy; never commit secrets or sensitive inventory.

## Troubleshooting

On 401/403, verify site, key type, scope, and permissions without printing credentials. On incomplete results, inspect pagination metadata. On 429, use documented bounded backoff; do not retry forever.

### 📌 Author
*DevOps | Cloud | DevSecOps | FinOps Learning Journey*
