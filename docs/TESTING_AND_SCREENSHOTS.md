# Test Plan & Evidence Status

> **Implementation status:** Project SHIELD is currently a planning/documentation baseline. The test cases below are proposed acceptance tests, not tests that have been executed against a working Android app or backend.

## Planned functional acceptance tests

| ID | Scenario | Expected result |
|---|---|---|
| SH-F-01 | Register with valid synthetic account details | Account is created |
| SH-F-02 | Submit invalid or duplicate account details | Request is rejected with a safe validation message |
| SH-F-03 | Sign in and sign out | Session starts and ends as expected |
| SH-F-04 | Register an authorized device | Device is associated with the signed-in owner |
| SH-F-05 | Attempt to access another user's device | Request is denied |
| SH-F-06 | Decline an optional permission | Core features remain available; optional data is not collected |
| SH-F-07 | Revoke previously granted consent | Further processing for that data category stops |
| SH-F-08 | Submit a synthetic test event | Expected advisory alert is displayed |
| SH-F-09 | No recent location update is available | Dashboard clearly displays a no-data/stale state |
| SH-F-10 | Delete an account or request data deletion | Documented deletion process is followed |

## Planned security acceptance tests

- Unauthenticated requests to protected endpoints are rejected.
- User A cannot read, update, or delete User B's devices or alerts.
- Consent revocation is enforced by the backend, not only hidden in the UI.
- Secrets are not committed to source control or written to logs.
- Input validation, rate limits, and secure session handling are verified.
- No covert monitoring or bypass of Android permission controls is implemented.

## Evidence to add after implementation

When a working app exists, save real screenshots in `docs/screenshots/`:

1. `owner-dashboard.png` — dashboard using synthetic demo data
2. `consent-settings.png` — permission explanation and opt-in/opt-out controls
3. `device-registration.png` — authorized device registration
4. `advisory-alert.png` — sample alert with timestamp and explanation
5. `test-results.png` — actual automated test report

Until the app is implemented, use the existing architecture and flowchart diagrams as **design diagrams**, not application screenshots. Do not fabricate test results or claim proposed tests have passed.

## Test execution record template

| Date | App/backend version | Test ID | Expected result | Actual result | Pass/Fail |
|---|---|---|---|---|---|
| Not run | Not implemented | — | — | — | Not run |
