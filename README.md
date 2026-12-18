# ShieldGate

A security skill for Claude, plus the tools behind it. ShieldGate helps you review, harden and build secure software and AI-agent systems.

It has two jobs:

1. **Secure a real project.** Scan a codebase, list every API route with its auth status, and drop in a tested guard (login, token checks, roles, owner checks, rate limits, audit log) for FastAPI or Flask.
2. **Build ShieldGate AI.** Engineering guidance, the full SG-001 specification and a reference scanner adapter for building the ShieldGate AI security gateway.

> ShieldGate is advisory tooling. A clean scan does not mean a system is secure. Use it only on code and systems you own or are authorized to test.

## What's inside

```
shieldgate/
├── SKILL.md                      Skill entry point: modes, workflows, safe-by-default code rules
├── references/
│   ├── checklist.md              100-point attack-surface checklist (sections A-J)
│   ├── architecture.md           Gateway architecture, API contract, build phases, release checks
│   ├── spec-sg001.md             SG-001 engineering spec: schema, REST API, rules, milestones
│   ├── builder.md                Build guide: workflow, security requirements, response style
│   └── rule-map.md               SG rule IDs mapped to checklist items and current detection
├── scripts/
│   ├── init.py                   One-command setup for a FastAPI or Flask project
│   ├── scan.py                   Code-pattern scanner and CI gate
│   └── routes.py                 Route auditor (guard and owner-check detection)
└── assets/
    ├── fastapi/                  Guard module + 14 tests
    ├── flask/                    Guard module + 14 tests
    ├── ci/security.yml           GitHub Actions workflow
    └── typescript/               SG-001 scanner adapter around scan.py + 4 tests
```

## Install the skill

- **Claude Code:** copy the `shieldgate/` folder into your skills directory (for example `~/.claude/skills/`).
- **Claude app:** zip the `shieldgate/` folder (or use a packaged `shieldgate.skill`) and add it through your skill settings.

Then ask Claude things like:

- "Security-review my backend before release."
- "Secure this FastAPI project." (attach the code)
- "Which ShieldGate rule covers missing ownership checks?"
- "Build the ShieldGate scanner orchestrator from the SG-001 spec."

## Use the tools without Claude

Requires Python 3.10+. No third-party packages are needed for the scanner.

### 1. Set up a project (FastAPI or Flask)

```bash
python shieldgate/scripts/init.py /path/to/your/project
```

This adds, without overwriting anything that exists:

- `shieldgate_guard.py` (placed in `app/` if that package exists)
- a random `SHIELDGATE_JWT_SECRET` in `.env`, and `.env` in `.gitignore`
- `tests/test_shieldgate_guard.py`
- `tools/scan.py` and `tools/routes.py`
- `.github/workflows/security.yml`

Use `--framework fastapi|flask` if detection is ambiguous, or `--dry-run` to preview. Re-running is safe.

### 2. Scan

```bash
python shieldgate/scripts/scan.py /path/to/project --routes
```

Example output:

```
METHOD  PATH                  GUARD        OWNER  WHERE
GET     /records/{record_id}  NONE         NO     api.py:10
GET     /mine/{record_id}     Depends      NO     api.py:12
GET     /ok/{record_id}       Depends      yes    api.py:15

HIGH   #11  SG-AUTH-001 api.py:10  Route GET /records/{record_id} has no auth guard
```

| Option | Purpose |
|---|---|
| `--routes` | Print the route table |
| `--external` | Also run gitleaks, semgrep and pip-audit if installed (reports "NOT RUN" otherwise) |
| `--json` | Machine-readable output |
| `--fail-on high\|medium\|never` | CI exit code threshold (default `high`) |
| `--write-baseline FILE` / `--baseline FILE` | Fail only on new findings in older codebases |

Exit codes: `0` ok, `1` findings at or above the threshold, `2` could not scan.

Configuration files in the scanned project:

- `.shieldgate-public`: routes that are intentionally open (`/path` or `GET /path`)
- `.shieldgate-ignore`: path globs to skip
- A `shieldgate:ignore` comment silences one line (on a route, put it on the decorator or `def` line). Always give a reason.

### 3. Wire in the guard

Each guard file starts with a three-step usage header. For FastAPI:

```python
from app.shieldgate_guard import install, make_login_router, require, ensure_owner

install(app)                                   # body-size limit + security headers
app.include_router(make_login_router(load_user))

@app.get("/records/{rid}")
def read(rid: int, user=Depends(require("record.read"))):
    row = db.get(rid)
    ensure_owner(user, row.owner_id)           # 404 for other users' records
    return row
```

Edit `POLICY` in the guard file to list the roles allowed per action. Anything not listed is denied.

The guard provides: scrypt password hashing, JWT issue and validation (fixed algorithm, issuer, audience, expiry, required claims), deny-by-default role policy, owner checks, per-user and login rate limits (in-memory, or Redis via `SHIELDGATE_REDIS_URL`), fail-closed behavior when the secret or rate-limit backend is unavailable, and structured audit events.

## ShieldGate AI (build mode)

`references/spec-sg001.md` is the approved SG-001 baseline: 18 modules, the scanner contract, a 27-rule catalogue (`SG-AUTH-001`, `SG-INJ-001`, ...), risk formula, PostgreSQL schema with RLS, `/v1` REST API, MCP tools, SDK and CLI, GitHub App and CI, runtime protection, deployment, milestones (phases 0-6) and definition of done.

`assets/typescript/pattern-scanner.ts` is a tested reference adapter. It wraps `scan.py` behind the spec's `SecurityScanner` interface:

- findings use SG rule IDs where one is registered
- a scan that fails or times out throws an error and is never reported as a clean result
- the scanned code is only parsed, never executed

`references/rule-map.md` shows which spec rules the scanner detects today and which need other tools such as Semgrep, Gitleaks, OSV-Scanner or Trivy.

## Tests

```bash
# FastAPI guard (pip install fastapi pyjwt httpx pytest)
cd shieldgate/assets/fastapi && python -m pytest

# Flask guard (pip install flask pyjwt pytest)
cd shieldgate/assets/flask && python -m pytest

# TypeScript scanner adapter (Node 20+)
cd shieldgate/assets/typescript && npm install && npm test
```

## Limitations

- The scanner uses patterns and name checks. It can miss issues and can flag harmless code. It cannot judge whether a guard enforces the right permission or whether business rules are correct, so route handlers still need review.
- The guard issues tokens for a single service. It has no registration, password reset or MFA.
- Rate limits are per process unless Redis is configured. Behind a proxy, configure trusted forwarded IPs so client addresses are correct.
- Only FastAPI and Flask are auto-configured by `init.py`. Express routes are audited by a line heuristic. Other stacks need the guard's behavior ported by hand.
- Most SG-001 rules need external scanners, runtime checks or manual review. See `references/rule-map.md`.
- The checklist and SG-001 spec are project documents. Check current official sources before adopting a standard as a compliance requirement.

## Contributing

Issues and pull requests are welcome. For scanner or guard changes, include a test, run the three test suites above, and run `python shieldgate/scripts/scan.py shieldgate` to keep the package clean.
