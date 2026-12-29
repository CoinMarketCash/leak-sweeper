# Defensive containment review

Reviewed commit: `b70926d7b3bc3b064d3df67ff567740c41e6c0db` (`main`, 2026-12-29). `dev` was absent when the review began; findings apply to that reviewed commit, not to uninspected deployment settings.

Scope is limited to secret redaction, access restrictions, controls preventing automatic transfers, and test isolation with synthetic keys and mocked chains. No source changes are proposed in this PR. Discovery/extraction effectiveness, real-wallet access, signing/broadcast reliability, and transaction execution correctness are excluded. No production credentials, state, RPC endpoints, or live accounts were accessed. The two state-repository SSH lines in `cloud-runner.yml` are untouched.

Baseline: dependencies from `deploy/requirements.txt` installed successfully in an isolated CPython 3.9.25 environment and verified with `python -m pip install -r deploy/requirements.txt`. After inspecting `selftest.py`, the CLI dispatch, and local import-time statements, `python3 -m sweeper selftest` completed with **61 passed, 0 failed; exit 0**. The run used a network namespace with networking disabled, an empty HOME, a scrubbed environment, restrictive umask, and disposable test files. No agent loop, deployment script, or workflow was executed. Python 3.9 is the requirements file's stated verified runtime (`deploy/requirements.txt:1-3`); this baseline does not establish compatibility with every other runtime, including the workflow's Python 3.12 (`.github/workflows/cloud-runner.yml:28-30`). Dependency installation used network access before the offline test.

Eight findings, grouped into the four authorized sections. Global priority is shown by rank; within each section, higher severity comes first. **CONFIRMED** means the behavior is established by inspected code, not that a deployed system was exploited. **SUSPECTED** identifies an exposure whose sensitive input or deployment condition was not observed. No critical finding was established.

## 1. Secret redaction

### Rank 1 — Setup writes newly generated secret material into Actions logs
- **Severity:** high
- **Status:** CONFIRMED
- **Location:** `.github/workflows/setup.yml:11-17`
- **Conditions and impact:** A manual setup run prints a newly generated master key and the full newly generated SSH private key to job output. Base64 is not redaction. Anyone able to read those logs receives those values; exposure becomes operational if the operator subsequently adopts them as deployment secrets. The workflow was not run and historical logs were not inspected.
- **Defensive fix sketch:** Generate and provision credentials through a protected secret-management channel; never print private values, and rotate any values previously adopted from these logs.

### Rank 5 — Source errors cross log, audit, and notification boundaries without redaction
- **Severity:** medium
- **Status:** SUSPECTED
- **Location:** `sweeper/agent.py:108-119`; `sweeper/notify.py:314-338`; `deploy/actions/orchestrator.py:74-89`
- **Conditions and impact:** If a source exception contains a credential-bearing URL, token, or sensitive response text, `_source_failure` logs it with its traceback and includes its text in an outbound alert. The notifier clips but does not redact the supplied message before storing and sending it. The checkpoint code also copies agent/process logs into the state repository. The unredacted path is confirmed; an actual credential-bearing exception is not established.
- **Defensive fix sketch:** Replace raw exceptions with allowlisted error codes at the boundary, apply centralized credential/URL redaction before persistence or delivery, and test with synthetic sentinel secrets.

## 2. Access restrictions

### Rank 2 — Configurable dashboard listener has no caller authentication
- **Severity:** high
- **Status:** CONFIRMED
- **Location:** `sweeper/dashboard.py:1125-1144,1154-1176,1190-1199`
- **Conditions and impact:** The default listener is loopback, but a configured non-loopback host or a forwarding proxy can expose it to other callers. GET status and POST pause/resume have no identity check. The constant custom header is a browser cross-origin guard, not authentication; `read_only` defaults to false. An exposed writable dashboard therefore permits unauthorized changes to the agent's pause state, including re-enabling activity. No remotely exposed deployment was observed.
- **Defensive fix sketch:** Enforce loopback-only binding by default and require authenticated, authorized callers plus strict origin/host checks for any control endpoint; keep remote views read-only.

### Rank 4 — Telegram control authorizes a whole chat rather than the individual operator
- **Severity:** high
- **Status:** CONFIRMED
- **Location:** `sweeper/telegram_bot.py:61-70,88-105,122-127`
- **Conditions and impact:** If an allowed chat is a group, any member able to issue a message there can reach pause/resume. Authorization uses `message.chat.id` without checking the sender's user identity or restricting chat type. A group configured for notifications can consequently become an administrative control group. Group use was not verified in deployment.
- **Defensive fix sketch:** Require a separate allowlist of individual operator identities for state-changing commands, restrict control to private chats, and keep notification destinations separate from control authorization.

### Rank 6 — Existing master-key files are accepted without permission checks
- **Severity:** medium
- **Status:** CONFIRMED
- **Location:** `sweeper/db.py:187-203`
- **Conditions and impact:** Newly created master-key files receive mode 0600, but an existing 32-byte file is read without checking its owner or permissions. An imported/copied key with overly broad permissions can remain readable by other local principals wherever directory traversal permits. The VPS provisioning script applies separate restrictions, but this library path does not require that provisioning route.
- **Defensive fix sketch:** Before accepting an existing master key, validate ownership, regular-file status, and restrictive permissions, and fail closed or explicitly repair unsafe permissions.

## 3. Controls preventing automatic transfers

### Rank 3 — Unattended startup can inherit live mode without a separate authorization gate
- **Severity:** high
- **Status:** CONFIRMED
- **Location:** `sweeper/engine.py:57-62`; `.github/workflows/cloud-runner.yml:3-11,80-88,100-113`; `deploy/actions/orchestrator.py:126-132`; `deploy/provision-vps.sh:51-55`
- **Conditions and impact:** Dry-run defaults to true, which is a useful safeguard. Once configuration explicitly sets it false, however, the scheduled/successor cloud runs and service provisioning can start the agent without a separate operator authorization step or an expiring arming decision. A retained live configuration can therefore turn routine startup/redeployment into unattended transfer-capable activity. The reviewed workflow contains no protected-environment gate; repository-level policies and deployed configuration were not inspected.
- **Defensive fix sketch:** Keep automatic jobs permanently observation-only; require a separate authenticated, time-limited human authorization for any transfer-capable session and refuse unattended live startup.

## 4. Test isolation using synthetic keys and mocked chains

### Rank 7 — Offline test isolation is conventional rather than enforced by the test entry point
- **Severity:** medium
- **Status:** CONFIRMED
- **Location:** `sweeper/__main__.py:227-229`; `sweeper/selftest.py:12-18,171-179,245-263,309-318`
- **Conditions and impact:** The current self-test uses public/synthetic key fixtures, fake chain methods, a patched balance response, and a fake notification channel. The inspected baseline succeeded without network access. However, the entry point does not install a process-wide network-deny guard, and the tests import production modules and use selected overrides rather than an independently enforced offline transport. A future unmocked request could attempt egress when a developer runs the command normally. No current live request was established.
- **Defensive fix sketch:** Run the test command in a no-network sandbox in CI and locally, reject any socket/HTTP request in the test harness, and retain only synthetic fixtures and mocked chains.

### Rank 8 — Plaintext-at-rest assertion omits the active SQLite WAL
- **Severity:** low
- **Status:** CONFIRMED
- **Location:** `sweeper/db.py:171`; `sweeper/selftest.py:320-329`
- **Conditions and impact:** The database enables WAL mode, but the plaintext-absence assertion reads only `state.db` while the connection is open. That check does not inspect the WAL sidecar, where newly committed pages may reside, so it can give incomplete assurance about persistence of the synthetic test secret. This is a test-coverage limitation, not evidence that the current encryption leaks plaintext.
- **Defensive fix sketch:** Use a unique synthetic sentinel and assert its absence from the database and every generated sidecar/backup after controlled writes and checkpoints.
