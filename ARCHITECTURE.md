# ARCHITECTURE.md
Stack: Not specified in repo record; No package/pyproject manifest found at repo root as of 2026-12-25
Repo structure: Top-level entries recorded 2026-12-25: .github, AGENTS.md, CLAUDE.md, README.md, downloads
Build: No build/test command found in repo as of 2026-12-25 — first contributor must add one here
Run locally: No run/start command found in repo as of 2026-12-25 — first contributor must add one here from the code
Test: No build/test command found in repo as of 2026-12-25 — first contributor must add one here
Deploy: Deployment method was not stated in the repo's root manifests as of 2026-12-25. Do not deploy from this repo until the deploying contributor records the exact method, target, and post-deploy verification step here.
Environment variables (NAMES only, never values): No env var names were extracted from repo manifests as of 2026-12-25. Before adding code that needs one, record its NAME here and in the deployment config — never its value.
External services: Only services evidenced in the repo record: GitHub (source, issues, PRs). Any other service in use must be recorded here by the contributor who confirms it at the record, with how to check its live state.
Data: Data/storage layer was not identifiable from the root manifests as of 2026-12-25. Record the database/storage, schema location, and backup/rollback note here before changing data code.
Conventions: Match the existing code in this repo — same language, framework, naming, and file layout. No lint/format command was recorded in the root manifests as of 2026-12-25; if one exists deeper in the tree, record it here when found.
Known fragilities: Production payment, DNS, and deployment configuration are protected (see PROTECTED.md). Anything marked verified/PASSED with evidence elsewhere in this repo loses that status if changed — re-run VERIFICATION.md in full.
