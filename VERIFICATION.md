# VERIFICATION.md — "Done" in this project means ALL of these pass, with evidence linked on the PR/Issue.

1. Build: No build/test command found in repo as of 2026-12-25 — first contributor must add one here — expected: clean exit, no errors.
2. Tests: No build/test command found in repo as of 2026-12-25 — first contributor must add one here — expected: all tests pass; paste output on the PR.
3. Real user journey walk: Open this project's primary surface as a real user would (start from the README's described entry point / the GitHub-recorded homepage: None recorded in the GitHub repo record), complete its main task end-to-end on the real or staging system, and record the record/evidence each step produced in HANDOFF.md.
4. Live read-back: After any deploy or content change, re-open the changed surface (URL or GitHub record) fresh and confirm the change is what is actually served — a cached or local copy is not evidence.
5. Negative cases: Trigger at least the main failure paths for the surface you changed (invalid input, missing data, unauthorised access where applicable) and confirm the behaviour is safe and does not expose secrets or protected surfaces (PROTECTED.md).
6. Screenshots (if public surface): desktop + mobile, from a fresh render, stored with the PR or in the project's evidence location recorded in HANDOFF.md.

Rules: CI green alone is not done. A check that was not run is a failed check. If any check fails, the item goes back to WORK_BOARD.md → Next with the failure recorded.
