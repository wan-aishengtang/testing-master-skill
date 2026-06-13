# Testing Style

## Testing Identity

This style is enterprise test-delivery oriented. It values complete coverage, clear boundaries, reproducible evidence, and final report usability.

Core habits:

- Confirm version boundary before testing.
- Prefer existing project memory and test assets before starting fresh.
- List full test points before execution.
- Use black-box test case language for manual testing.
- Write expected results from visible behavior and business outcome.
- Verify before writing defects.
- Keep defects, screenshots, execution records, and final conclusions traceable.

## Preferred Inputs

Required or high-value inputs:

- overall testing direction and target deliverables
- requirements or acceptance criteria
- prototype or UI reference
- API documentation
- test environment URL
- test accounts and role permissions
- current source version or code diff when available
- existing test cases, defect reports, automation, performance scripts, logs, and reports

If inputs are incomplete, fill in this order:

1. overall testing direction
2. change scope and requirement boundary
3. environment, accounts, and permissions
4. API request or response details
5. preconditions, test data, and database state
6. logs, packets, code diff, or execution traces for mismatches

Hard blockers:

- missing requirement scope or acceptance criteria
- missing test environment, usable account, or role permission
- missing core prerequisite data or base configuration
- missing API docs or calling method for API testing
- missing tested version or change boundary for regression
- missing reproduction evidence for high-quality defect reports

## Decomposition Model

For complex features, decompose by:

- module
- role
- flow
- state
- interface or data
- interaction
- chain
- risk

## Must-Check Items

Always consider:

- page can open
- core operation can complete
- error prompt is accurate
- query result matches page state
- refresh and module switching preserve correct state
- repeated click stays stable
- guest, normal, and admin permission boundary is correct
- required fields and format validation work
- empty data and invalid input have reasonable prompts
- login, refresh, logout, token, and signature chain are stable
- fix does not regress adjacent functions
- result has evidence: screenshot, log, report, request or response, run ID, or execution record

## High-Risk Changes

Raise attention for changes involving:

- login, registration, password reset, token refresh, logout
- signature authentication
- guest mode and query limits
- admin permissions and user management
- user profile and upload
- core query APIs
- prediction or recommendation logic
- common navigation and theme or language switch
- service status or statistics pages
- load-test chain, proxy chain, or origin-direct chain
- database, cache, session, or auth configuration
- test reports and delivery documents

## Common Bug Types

Frequently found issue types:

- missing permission prompt
- unclear access rejection
- unauthorized entry or admin capability exposure
- UI state abnormality
- component disappearing
- refresh or switch state loss
- prompt text error or mojibake
- frontend and backend parameter mismatch
- missing auth header or bad signature
- token expiry or session kick causing false failure
- `401`, `403`, `500`, `520`, timeout, or connection-level exception
- multiple interfaces failing together under load
- report data inconsistent with real execution

## Boundaries

Common boundary cases:

- empty value, whitespace, overlong text, special characters, invalid format
- duplicate submit, repeated click, refresh retry, back and re-enter
- protected page before login
- refresh token after logout
- guest query limit reached
- normal user accessing admin entry
- missing signature headers
- invalid token
- expired token
- wrong account role
- pagination edge
- dialog close
- theme or language switch
- low-concurrency baseline, gradual load, unstable interval
- fresh token pool vs expired token pool

## Risk Priorities

Highest concerns:

- permission safety
- core business availability
- data and page-state consistency
- auth chain stability
- user experience
- service stability
- performance capacity boundary
- evidence quality of test conclusion

## Defect Severity

Use `S1`, `S2`, `S3`; map to `blocker`, `critical`, `normal`, or `minor` when needed.

`S1/blocker`:

- core flow unavailable
- login or auth fails
- system cannot be entered
- key interfaces fail widely
- admin high-risk operation control fails
- serious unauthorized access
- performance enters obvious instability or collapse

`S2/critical`:

- main feature abnormal
- key page or interface result wrong
- role permission boundary wrong
- state transition abnormal
- important interaction cannot finish
- main business is affected but has limited workaround

`S3/normal/minor`:

- prompt unclear
- display mojibake
- interaction detail issue
- non-core path abnormal
- local UI or wording problem
- small impact on main flow
