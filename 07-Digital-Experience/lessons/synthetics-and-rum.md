# Synthetic tests and RUM

## Objectives and prerequisites

Choose between simulated checks and observed user experience, and define a safe test flow. Use a test endpoint or the tabletop exercise.

## Comparison

- **Synthetic tests** generate controlled requests or browser actions from configured locations. They test availability and journeys proactively, including when no real user is active.
- **RUM** collects configured telemetry about real sessions and frontend performance. It reflects actual user conditions but depends on correct implementation, consent/privacy choices, and traffic.

These approaches complement backend metrics/APM. A successful synthetic test does not prove all users can reach the app; a RUM gap does not necessarily mean the app is down.

## Test design

1. Select a non-destructive endpoint or test account.
2. Define a critical user journey and assertions with stable selectors/expected responses.
3. Choose location, frequency, retry, and alert policy based on risk and budget.
4. Keep credentials in protected variables; avoid placing real user data in test steps.
5. Validate the test and failure notifications in a sandbox.
6. Ensure cleanup removes any test-created records.

Browser tests can change application state if steps submit forms. Obtain authorization and design idempotent tests.

## Exercise and expected result

Design an HTTP health check and a browser journey for a fictitious demo shop. Expected: the API test checks status/content; the browser test verifies a safe, repeatable flow; both have owner, cadence rationale, and failure action.

## Knowledge check

1. Which approach tests a user path even without user traffic? **Synthetic monitoring.**
2. Which reflects actual sessions? **RUM.**
3. What can an unsafe browser test do? **Create or modify data; use test accounts and cleanup.**

## Further reading

- [Synthetic Monitoring](https://docs.datadoghq.com/synthetics/)
- [API tests](https://docs.datadoghq.com/synthetics/api_tests/)
- [Browser tests](https://docs.datadoghq.com/synthetics/browser_tests/)
- [Real User Monitoring](https://docs.datadoghq.com/real_user_monitoring/)
- [Real User Monitoring documentation](https://docs.datadoghq.com/real_user_monitoring/)
