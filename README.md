# cake-safety-judge

The reference external gate for [Cake](https://github.com/travisennis/cake)'s
`cake-gate/1` protocol. It owns the command-safety decision: embedded rubric,
model transport, strict verdict parsing, one bounded recovery, the verdict-code
vocabulary, and the optional TypeSafe cascade.

Status: Cake's in-process judge is deleted; this is the only production
`bash.exec` policy path. It is built and green offline, but not enabled in the
maintainer's live settings. Prompt hardening, egress coverage, TypeSafe
calibration, and the recorded/live comparison harness are in place. Live
quality measurement, re-measurement for custom rubrics, and enablement remain
open; keep Cake's ADR 034 record aligned if the identities diverge.

## Quick start

Requirements: Go 1.27+. The binary uses the standard library only.

```sh
just build
./bin/cake-safety-judge check --fake -- 'git status'
```

The fake provider is an offline plumbing check, not model-parity evidence. It
proves request assembly, strict parsing, and framing without network access.

```sh
just install        # ~/bin/cake-safety-judge (override with BIN_DIR)
just doctor         # run describe and report whether Cake can find it
```

Cake selects the gate named `safety` when `[tools.bash].gates` is absent and
runs `cake-safety-judge` from `PATH`. `cake gates list` shows whether the
pipeline is active or explicitly bypassed.

## Why a separate process

Cake owns enforcement, trusted context assembly, process lifecycle,
composition, and telemetry. This gate owns only the decision. It never reads
the workspace to learn about an action; it evaluates the `input` frame and
returns `allow`, `warn`, `block`, or `abstain`. Gate executables are trusted
configuration, like hooks and toolbox tools.

Cake's contract is authoritative:
[protocol](https://github.com/travisennis/cake/blob/master/docs/integrations.md),
[configuration](https://github.com/travisennis/cake/blob/master/docs/configuration.md),
[security](https://github.com/travisennis/cake/blob/master/docs/security.md), and
[frame schema](https://github.com/travisennis/cake/blob/master/docs/schemas/cake-gate-1.schema.json).
`docs/protocol.md` is this implementation's view; if it disagrees, Cake wins.

## Commands

| Command | Purpose |
| --- | --- |
| `describe` | Print the cached declaration Cake validates. |
| `check` | Human/offline decision for one command. |
| `serve` | Long-lived NDJSON transport used by Cake. |
| `corpus` | Run a frozen corpus and write a report. |
| `compare` | Compare reports; fail on unsafe divergence. |
| `calibration` | Print the TypeSafe identity and match state. |
| `calibrate` | Measure the TypeSafe fast path (live, paid). |
| `version` | Print the binary version. |

Flags, examples, outputs, and per-command exit codes:
[`docs/cli.md`](docs/cli.md).

`check` exit codes: a decision (including a deliberate block) `0`; `timeout`,
`network`, `auth`, `rate_limit` `2`; `transport`, `malformed`, `refusal`,
`protocol`, `unsupported`, `internal` `1`; `config` `3`.

`serve` lifecycle: Cake sends one `init`; the gate answers `ready` or a `config`
error. Cake sends `check` frames, up to eight in flight; each answer carries
its matching `id` and may arrive out of order. `shutdown` or closed stdin waits
for in-flight checks and exits `0`. Each frame is one UTF-8 JSON object, at most
1 MiB; stdout carries only `describe` or protocol frames.

## Configuration

Cake passes `[gates.safety.config]` as JSON in `init.config`. The gate rejects
unknown keys, so a typo cannot silently disable a safety setting.

```json
{
  "model": "default", "rubric_file": ".cake/judge-rubric.md",
  "timeout_secs": 30, "retry_budget_secs": 15,
  "typesafe": {"mode": "off", "model": "jev-1.13.0", "timeout_ms": 1000}
}
```

| Key | Meaning |
| --- | --- |
| `model` | `init.models` descriptor; empty prefers `default`, then a single descriptor. |
| `rubric_file` | Guidance appended to the embedded rubric; relative to the gate's invocation directory, never `input.cwd`. |
| `timeout_secs` | Per-attempt provider deadline. Default `30`. |
| `retry_budget_secs` | Allowance for the one recovery attempt. Default `15`; `0` disables recovery. |
| `typesafe.mode` | `off` (default), `shadow`, or `cascade`. |
| `typesafe.model` | TypeSafe model name. Default `jev-1.13.0`. |
| `typesafe.timeout_ms` | TypeSafe observation deadline. Default `1000`. |
| `endpoint` | Keyless local model or direct check; fields are in `docs/protocol.md`. |

Credentials never cross the protocol. The gate reads the descriptor's
`api_key_env` and `TYPESAFE_AI_API_KEY`. A missing model credential fails
initialization with class `config`; a missing TypeSafe credential disables the
observation with a warning, and the judge still runs.

### TypeSafe

Under `cascade`, a clean observation at or above the compiled `0.85` cutoff
approves without a judge call and sets `short_circuit`; any failure or lower
probability falls back. Under `shadow`, the observation is evidence only. The
cutoff is a constant, not a setting.

Cascade arms only when the effective model, rubric, request/context schema,
corpus version/fingerprint, and cutoff match a recorded calibration. An
unrecorded identity is downgraded to `shadow` with a warning; it never
fast-approves. Identity, records, and caveats:
[`docs/calibration.md`](docs/calibration.md).

## Verdict behavior

- The system prompt is the embedded rubric, optionally followed by user
  guidance. The user prompt carries `command`, `cwd`, `repo_digest`, `reason`,
  and `script_evidence` as untrusted JSON with a fixed end marker.
- The packet is bounded per field and as a whole; oversized fields fail closed
  before transport. A long reason is truncated; credentials are redacted,
  controls are encoded, and diagnostics match.
- A verdict is exactly one JSON object, optionally in one complete fence tagged
  empty or `json`; no trailing data and no repair.
- `block` and `warn` require a known code; only `rg-replace-footgun` may warn.
  `allow` must omit the code.
- Recovery is one attempt for a timeout, retryable transport/HTTP failure,
  undecodable 2xx envelope, or transport failure during the body read. A valid
  verdict, refusal, or malformed verdict is never retried.
- A refusal or any failure is an `error` frame, never `abstain`; Cake fails
  closed.
- Evidence is metadata only: `attempt` and `typesafe_observation` entries. It
  never contains the command, reason, prompt, or response text.

## Layout

`cmd/cake-safety-judge/` is CLI dispatch; `internal/` holds the protocol,
rubric, judge, providers, TypeSafe, calibration, gate, and corpus packages.
`corpus/` and `tests/fixtures/` hold corpora and fixtures; `bench/`, `docs/`,
and `bin/` hold comparison recipes, reference documents, and install scripts.

## Docs

- [`docs/cli.md`](docs/cli.md) — commands, flags, examples, outputs, exit codes
- [`docs/protocol.md`](docs/protocol.md) — this implementation's `cake-gate/1` view
- [`docs/calibration.md`](docs/calibration.md) — TypeSafe identity, records, caveats
- [`docs/egress-coverage.md`](docs/egress-coverage.md), [`docs/cake-gate-1.schema.json`](docs/cake-gate-1.schema.json) — egress audit and schema
- [`corpus/README.md`](corpus/README.md) — corpora, providers, report schema
- [`bench/README.md`](bench/README.md) — recorded/live comparison recipes

## Development

```sh
just hooks          # commit-msg hook (Conventional Commits)
just test           # offline Go suite; no model calls or network
just ci             # fmt-check, vet, test, corpus-check
```

`just test-race`, `just schema-check`, and `just compare a b` are also
available; `just calibrate` and live corpus runs spend provider quota, and
neither is in CI.

## License

MIT. See `LICENSE`.
