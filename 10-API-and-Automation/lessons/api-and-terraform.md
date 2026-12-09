# API fundamentals and configuration as code

## Objectives and prerequisites

Explain authentication, request safety, pagination, and a reviewable config-as-code workflow. Do not use real credentials in exercises.

## REST API essentials

Datadog documents an HTTP REST API with resource URLs, JSON payloads, and standard HTTP status codes. API keys authenticate a Datadog organization; some endpoints also require an application key. Required scopes/permissions and site endpoint vary by endpoint/account. Use the endpoint's official reference for method, headers, body, pagination, and limits.

Safe request shape (illustrative only; do not substitute a real key inline):

```bash
curl --silent --show-error \
  --header "DD-API-KEY: ${DD_API_KEY}" \
  --header "DD-APPLICATION-KEY: ${DD_APP_KEY}" \
  "https://api.<DD_SITE>/api/v1/monitor"
```

Use environment variables sourced from a secret manager in a controlled shell, never echo them, commit them, or paste them in chat. Start with read-only endpoints and least-privilege credentials. `DD_SITE` must be the correct Datadog site for the organization.

## Pagination and error handling

Do not assume a list endpoint returns every item in one response. Follow the endpoint's documented page/cursor/offset contract until completion. Handle rate limits and transient errors with bounded backoff; surface permanent 4xx errors and validate response schemas. Avoid unbounded retry loops or repeated write requests where idempotency is not established.

Generic pseudocode:

```text
cursor = initial cursor
while cursor indicates more results:
    response = request(page=cursor)
    if rate limited or transient failure: bounded backoff, then retry
    if permanent failure: stop and report endpoint/status
    validate schema; process items idempotently
    cursor = documented next-page value
```

This illustrates safe client logic, not the behavior of every Datadog endpoint.

## Configuration as code workflow

1. Read the current resource schema and import/ownership guidance.
2. Store configuration without secrets; protect Terraform state as sensitive.
3. Review plan output and diffs; apply in a test organization/workspace where possible.
4. Confirm the resulting resource in Datadog and validate alert routing.
5. Track drift, provider/API version, reviewer, and rollback.

## Exercise and expected result

Write pseudocode to inventory monitors using documented pagination and read-only access. Expected: it handles continuation, reports errors, avoids logging keys, and deduplicates items safely.

## Knowledge check

1. Do all API endpoints require application keys? **No; consult each endpoint.**
2. What does pagination protect against? **Incomplete inventories and oversized responses.**
3. Is Terraform state safe to publish? **No; it can contain sensitive values and requires protection.**

## Further reading

- [Datadog API reference](https://docs.datadoghq.com/api/latest/)
- [Using the API](https://docs.datadoghq.com/api/latest/using-the-api/)
- [API and application keys](https://docs.datadoghq.com/account_management/api-app-keys/)
- [Datadog Terraform provider](https://registry.terraform.io/providers/DataDog/datadog/latest/docs)
