# Shift Handoff Guard — Fly.io Hack-mas 2026

**Fix the gap. Keep the evidence.**

- [Recorded, read-only demo](https://maivinh2507.github.io/shift-handoff-guard-hackmas/) — no public model or write endpoints.
- [Complete verified source bundle](Shift_Handoff_Guard_Hackmas_Public_Candidate.zip) — extract this ZIP to access all Python source, fixtures, tests, docs and evidence. It contains the exact source tested in the private Fly Sprite; the demo link contains scrubbed static proof.

Built 27 December 2026. 21/21 integration and mock adapter tests passed on the Sprite; one real native Gemini connector generation returned `gemini-3.5-flash-lite`, 461 total tokens. All records are synthetic.

## Run in two commands

Python 3.10+; tested with Python 3.12.16. No pip install, account, credit card, API key or network dependency.

```sh
cd shift-handoff-guard
python3 -m handoff_guard --db data/demo.sqlite3 serve
```

Open `http://127.0.0.1:8765`. Click **01 → 02 → 03 → replay**.

1. An 08:00 fictional critical handoff produces two gaps: owner and deadline.
2. A 16:00 correction supplies Alex Demo and an 18:00 deadline. Current gap count becomes zero; the earlier two findings remain.
3. A separate complete critical handoff is the negative control: it produces no false gap.
4. Replaying the exact correction produces no new event.

The UI displays source times in ICT (UTC+7). The ledger preserves normalized UTC timestamps and actual receipt times separately. **Fixture source times are fictional scenario times, not evidence that a real handoff occurred.**

## CLI demo and restart proof

```sh
python3 -m handoff_guard --db data/demo.sqlite3 ingest fixtures/01-gap.json
python3 -m handoff_guard --db data/demo.sqlite3 status
python3 -m handoff_guard --db data/demo.sqlite3 ingest fixtures/02-correction.json
python3 -m handoff_guard --db data/demo.sqlite3 ingest fixtures/03-valid-control.json
python3 -m handoff_guard --db data/demo.sqlite3 ingest fixtures/02-correction.json
python3 -m handoff_guard --db data/demo.sqlite3 verify
python3 -m handoff_guard --db data/demo.sqlite3 status
```

Every command is a new process. The last state must contain **3 events, 2 current cases, 0 current gaps, 1 recorded gap event**. For the browser, stop the server with Ctrl-C and restart the exact command with the **same database path**. A browser refresh alone is not the restart proof.

To start a fresh demo, choose a new database filename. There is deliberately no history-delete/reset button. SQLite updates/deletes are blocked by triggers, and the app verifies a SHA-256 chain on reads and before append. This detects ordinary local alterations; it is **not external attestation or resistance to a privileged attacker rewriting the whole database/code**.

## Shareable read-only demo

```sh
python3 -m handoff_guard --db data/demo.sqlite3 export --output artifacts/public-demo/index.html
```

The output is one self-contained HTML file: no JavaScript, forms, buttons, model triggers, network requests, trackers, external assets, DB paths or secrets. It is a **frozen local-proof snapshot**, not a live deployed agent.

Public export is permitted only when **every stored payload exactly matches one of the three built-in fictional fixtures** (after timestamp normalization). Any custom or unverified record blocks the export entirely; a separate demo database is required. There is no “trust me” flag that silently labels arbitrary private input as synthetic.

The [public read-only demo](https://maivinh2507.github.io/shift-handoff-guard-hackmas/) is the recorded evidence from the private Fly Sprite run on 27 December 2026. It is static and does not trigger model calls. Publish only the scrubbed demo HTML; never publish a database, credentials or private records.

## Tests

```sh
python3 -m unittest discover -s tests -v
```

The 14 integration tests use the actual CLI and HTTP process entry points, isolated temporary databases, and no external network:

- original gaps → later correction → original evidence retained;
- exact replay is idempotent; changed content with same ID is rejected;
- equal case/source timestamp under another ID is rejected as ambiguous;
- late-arriving older evidence is retained without regressing current state;
- valid critical negative control;
- routine records are **not assessed**, never falsely labeled complete;
- invalid schema/timezones/dates and placeholder owners;
- deadline at/before source handoff time;
- append-only triggers and hash-chain tamper detection;
- strict synthetic export boundary and no file written on rejection;
- HTTP Host, Origin, token and file-serving restrictions;
- a genuine HTTP server process termination/restart with the same SQLite file.

## Input contract

One JSON object, exactly these fields:

| Field | Meaning |
|---|---|
| `request_id` | Unique append/replay key. New correction = new ID. |
| `case_id` | Stable fictional follow-up identifier. |
| `observed_at` | Handoff source time, ISO-8601 with explicit timezone. |
| `severity` | `critical` or `routine`. Only critical is assessed. |
| `asset` | Nonempty label, at most 2,000 characters. |
| `follow_up` | Nonempty handoff text, at most 2,000 characters. |
| `owner` | Named accountable owner, or `null`. Common placeholders trigger a gap. |
| `due_at` | Explicit timezone timestamp, or `null`. Must be after source time to pass. |

No automatic identity, feasibility or operational verification. A plausible-looking name may be fictitious; the tool cannot prove accountability. No overdue clock runs after ingestion: this is a source-handoff-time check, not a reminder service.

## Architecture

```text
CLI JSON / localhost dashboard
          ↓ strict schema + canonical UTC
deterministic critical-field validator
          ↓ transaction + idempotency + timestamp conflict gate
SQLite append-only events + receipt timestamp + local hash chain
          ↓ latest source time per case
current handoff  +  permanent original findings
          ↓ allowlisted fictional records only
read-only single-file HTML export
```

`handoff_guard/core.py`: schema, rules, evidence ledger. `web.py`: loopback server. `static/`: UI. `export.py`: strict fictional export. `tests/test_entrypoints.py`: subprocess/HTTP integration tests. `docs/`: demo and deployment/connector gates.

## Safety, privacy and cost boundaries

- **Not an industrial safety system.** “Fields complete” does not mean safe, resolved, inspected, authorized or executed. No machine controls, shutdown instructions, dispatch, email, maintenance action or public comments are performed.
- Built-in demo is fictional. Do not import company logs, names, mail, production records or secrets. Custom local input is explicitly `user_supplied_unverified` and cannot be publicly exported.
- Local server is loopback-only with Host/Origin/token checks and a 64 KiB request body limit. It is not hardened for hostile production use. Do not bypass the bind or expose it using a public reverse proxy.
- SQLite is not encrypted; use a protected local directory/volume, appropriate file permissions and backups. No remote synchronization or retention enforcement is implemented.
- Local replay requires no model dependency, API request or cloud resource. The completed private Sprite test used one real native Gemini connector call on synthetic data; no paid subscription or payment was required.
- Any future Sprite run still requires private access, verified free entitlement and an explicit cost stop. See `docs/CONNECTOR_GATE.md` for the pre-run safeguards.

## Verified Hack-mas run and limitations

On 27 December 2026, Shift Handoff Guard ran on a private Fly Sprite and made one real native Gemini Sprites connector call using synthetic input (`gemini-3.5-flash-lite`, 266 input + 195 output = 461 tokens). The integration and mock adapter tests passed 21/21, and restart persistence was verified on the Sprite. The model explained the deterministic findings; it did not change the ledger or invent an owner.

The public demo is a read-only recording, not a continuously running public agent or inference endpoint. Local replay requires no credentials. No organizer acceptance or prize outcome is claimed.
