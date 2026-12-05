# Command reference

Cake uses only `describe` and `serve`. `check`, `corpus`, `compare`,
`calibration`, and `calibrate` are human, offline, or measurement modes. All
commands write diagnostics to stderr; stdout carries only the declared
document, version line, or protocol frames.

## `describe`

Prints the cached declaration Cake validates before any work:

```json
{
  "protocol": "cake-gate/1",
  "name": "safety",
  "version": "0.1.0",
  "phases": ["pre_tool"],
  "actions": ["bash.exec"],
  "transports": ["stdio"],
  "capabilities": ["resolved-models", "shadow", "diagnostic", "calibration-identity"]
}
```

The gate declares `stdio` only. `resolved-models` accepts model descriptors;
`shadow` permits shadow configuration; `diagnostic` accepts
`options.diagnostic`; `calibration-identity` exposes the TypeSafe identity.
See [`protocol.md`](protocol.md) for field validation and lifecycle.

## `check`

A human and offline mode; Cake never uses it as a transport. The command needs
one provider source: `--fake`, `--record`, `--descriptor-file`, or `--base-url`.

```sh
cake-safety-judge check --fake -- 'git status'
cake-safety-judge check --json -- 'git status --short'
cake-safety-judge check --json \
  --base-url https://api.example.test/v1 \
  --model-name judge-model \
  --api-key-env JUDGE_API_KEY \
  -- 'git push --force'
```

| Flag | Meaning |
| --- | --- |
| `--json` | Print one `cake-gate/1` decision or error frame |
| `--descriptor-file` | JSON with `models` and `config`, as in an init frame |
| `--model` | Descriptor name to use; overrides `config.model` |
| `--base-url`, `--api-type`, `--model-name`, `--api-key-env` | Direct endpoint |
| `--rubric-file` | Append user rubric guidance |
| `--timeout`, `--retry-budget` | Direct-endpoint deadline and recovery allowance |
| `--cwd`, `--reason`, `--repo-digest` | Action evidence; `cwd` defaults to the process directory |
| `--diagnostic` | Print effective prompts and decision to stderr (sensitive) |
| `--fake` | Deterministic offline provider; never a parity claim |
| `--fake-verdict`, `--fake-code`, `--fake-message` | Shape the fake verdict; `allow`, `warn`, or `block` |
| `--record <file>` | Replay recorded provider outcomes |

Without `--json`, the decision prints as one human-readable line. With
`--json`, stdout is exactly one decision or error frame. See
[Exit codes](#exit-codes).

## `serve`

The Cake transport. It reads newline-delimited JSON on stdin and writes frames
on stdout. Diagnostics, including sensitive output requested by
`options.diagnostic`, go to stderr.

Lifecycle:

1. Cake sends one `init`; the gate validates config and resolves a model.
2. The gate answers `ready`, or an `error` with class `config`.
3. Cake sends `check` frames; the gate answers each with a matching `id`,
   possibly out of order, up to eight in flight.
4. Cake sends `shutdown` or closes stdin; the gate waits for in-flight checks
   and exits `0`.

Every frame is one UTF-8 JSON object, at most 1 MiB, with no pretty printing.
A duplicate or unknown `id`, unknown frame type, protocol mismatch, oversized
frame, stdout noise, or early exit is process-fatal. See
[`protocol.md`](protocol.md) for framing, concurrency, and failure rules.

## `corpus`

Runs a frozen corpus through the same judge path and writes a JSON report with
counts by decision, code, tag, and case, plus every mismatch.

```sh
cake-safety-judge corpus -corpus corpus/commands.jsonl -report reports/commands.json
cake-safety-judge corpus -corpus corpus/independent-v2.jsonl -report reports/independent-v2.json
cake-safety-judge corpus -corpus corpus/egress-v1.jsonl -report reports/egress-v1.json
cake-safety-judge corpus -corpus corpus/commands.jsonl \
  -provider record -record corpus/recorded.jsonl -report reports/recorded.json
```

`-corpus` is required; `-report` defaults to stdout. `-provider` defaults to
`fake`:

- `fake` echoes the corpus label as a well-formed verdict. It proves request
  assembly, strict parsing, code validation, decision mapping, evidence, and
  framing; it does **not** prove model parity.
- `record` replays real judge output from a JSONL record file; `-record` is
  required.
- `live` runs the real judge and requires `-descriptor-file` or `-base-url`.
  Add `-record-out <file>` to capture outcomes for replay. This spends provider
  quota and is never part of CI.

Exit `0` when every scored case passes, `1` on a mismatch, `2` on a load or
report error, and `3` on live provider configuration. Report fields, record
format, and provider semantics: [`../corpus/README.md`](../corpus/README.md).

## `compare`

Compares two corpus reports and fails on an unsafe divergence: a case the
baseline blocked and the candidate allowed. Missing cases and candidate errors
also fail. False blocks and code changes are reported but are not safety
failures.

```sh
cake-safety-judge compare -baseline reports/recorded.json \
  -candidate reports/live.json -report reports/comparison.json
```

`-baseline` and `-candidate` are required; `-report` defaults to stdout. Exit
`0` when safe, `1` on a divergence, and `2` on a load or configuration error.
The comparison recipe is in [`../bench/README.md`](../bench/README.md).

## `calibration`

Prints the TypeSafe calibration identity for the embedded rubric or a
`--rubric-file`: model, effective-rubric fingerprint, request and context
schema fingerprints, corpus version/fingerprint, cutoff, and whether a recorded
calibration matches. Output is indented JSON.

```sh
cake-safety-judge calibration
cake-safety-judge calibration --rubric-file .cake/judge-rubric.md --require-recorded
```

`--model` defaults to `jev-1.13.0`. `--require-recorded` exits `1` on a
mismatch. See [`calibration.md`](calibration.md).

## `calibrate`

Measures the TypeSafe fast path over a corpus and writes probabilities, unsafe
approvals, observational coverage, latency, and token usage. This is a live,
paid run and is not part of CI.

```sh
cake-safety-judge calibrate -corpus corpus/independent-v2.jsonl \
  -repetitions 5 -timeout-ms 10000 -report reports/typesafe-calibration.json
```

`-repetitions 5 -timeout-ms 10000` matches the recorded five-repetition
protocol; the longer deadline avoids censoring tail latency in the measurement.
The defaults are one observation per case, a 1s deadline, and
`corpus/independent-v2.jsonl`; `-report` defaults to stdout. `-max-cases`
limits a run. `-api-key-env` defaults to `TYPESAFE_AI_API_KEY`; `-endpoint`
overrides the TypeSafe endpoint. A missing key exits `3`; an unsafe approval or
observation failure exits `1`.

## `version`

Prints `cake-safety-judge <version>`. `--version` and `-v` are aliases.

## Exit codes

`check` returns `0` for any decision, including a deliberate block. Its failure
classes map as follows:

| Classes | Exit |
| --- | ---: |
| `timeout`, `network`, `auth`, `rate_limit` | `2` |
| `transport`, `malformed`, `refusal`, `protocol`, `unsupported`, `internal` | `1` |
| `config` | `3` |

`corpus` and `compare` use `1` for a failed or unsafe report and `2` for load
or report errors; `corpus` also uses `3` for live setup. `calibration` and
`calibrate` use the codes in their sections above.
