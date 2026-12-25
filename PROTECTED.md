# PROTECTED.md — Do NOT modify these without a DECISIONS.md entry lifting the protection (reason + who lifted it)

| Path / surface | Why it's protected | What to do instead |
|---|---|---|
| `.env` and any `.env.*` file, credential files, private keys | Secrets — values must never be read into chat, printed, or committed | Use the project's documented credential process; record env var NAMES only in ARCHITECTURE.md |
| Production payment configuration (Stripe or any payment provider config/webhooks) | Live money surface — an error charges or strands real customers | Change only under an explicit WORK_BOARD item naming that exact change, with VERIFICATION.md re-run |
| DNS records and live deployment bindings/settings | Live production surface for this project | Change only under an explicit WORK_BOARD item naming that exact change |
| `.github/workflows/` (if present) | CI/deploy automation | Change only with verification in VERIFICATION.md re-run in full |
Always protected in every project:
- Secret values, `.env` files, credential files, private keys — never read into chat, never commit, never edit except through the project's documented credential process.
- Production payment settings (Stripe etc.), DNS records, and live deployment bindings — unless the current WORK_BOARD item explicitly authorises that exact change.
- Anything marked "verified / PASSED" with evidence — changing it voids the verification; re-run VERIFICATION.md in full if it must change.
Generated files (edit the source, then regenerate — never hand-edit): none identifiable from the root record as of 2026-12-25
