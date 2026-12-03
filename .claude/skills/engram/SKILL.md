---
name: engram
description: This skill should be used when the user asks to "run an engram eval", "add a task", "add a variant", "add a check", "write a suite", "compare runs", "compare variants", "save a baseline", "set up engram in CI", "calibrate a judge", "promote failing cases", "import cases", "export traces", "scaffold an engram project", "explain a report", or mentions engram concepts like tasks, variants, suites, cases, checks, judges, trials, score sets, pass^k or baselines. Covers the engram CLI, engram.config.ts, the task/variant/suite/check data model, reading reports and lints, CI rules, and the engram-mcp, engram-skills and engram-otel packages.
type: reference
---

# engram

engram is a TypeScript eval runner for LLM calls, MCP servers, Agent Skills and agents. Evals live in git as an
`engram.config.ts` plus JSONL suites, runs are stored as files in `runs/`, and CI checks a run against a committed
baseline. Node.js 26+, ESM only, built on the AI SDK (`ai`) and zod.

## When to apply

Apply inside a project with an `engram.config.ts`, or when the user wants to create one, run or compare evals, set up
CI, or calibrate a judge. Use the CLI (`npx engram ...`) rather than calling internal modules. The package READMEs
and `examples/*.md` in each package are the user-facing reference; read the relevant one before writing config.

## Data model

- **Config** (`engram.config.ts`): default export `{ tasks, models?, prices?, concurrency? }`.
  - `models`: an AI SDK registry from `createProviderRegistry({ anthropic, openai })`. Needed for `ctx.model(id)`,
    judges, classifiers and simulated users. Model ids are `provider:model`, such as `anthropic:claude-haiku-5-5`.
  - `prices`: USD per million tokens keyed by model id: `{ input, output, cacheRead?, cacheWrite?, tiers? }`.
  - `concurrency`: maximum concurrent calls per model id. `--concurrency` sets worker processes, a different thing.
- **Task** (`task({...})`): `name`, `case` (zod schema extending `caseSchema`), `output` (zod schema), `suites`,
  `variants` (name to variant), `checks` (function receiving typed check constructors), optional `setup`
  (environment per trial) and `user` (simulated user for conversations).
- **Case**: one line of a suite. Fields: `id`, `input`, `expected`, `rubric`, `fixtures`, `faults`, `scenario`,
  `metadata`, `tags`, `split` (`dev`, `test`, `holdout`), `labelSource`, `origin`. Variants never see `expected`,
  `rubric` or `metadata`. Each case has an input hash and a label hash: fixing a label keeps it paired with earlier
  runs, changing the input makes it a new case.
- **Suite**: a `.jsonl` file, a directory of `.json` files, or a `SuiteSource` loader `{ name, load }`.
- **Variant**: one way to run the task. All variants of a task run on the same cases in one run.
- **Check**: scores a stored trial. Returns scores with `pass`, optional `label`, `reason` and `source`.
- **Run**: one task, its selected variants, `k` repeats per case. Each case x variant x repeat is a **trial**.
- **Score set**: one scoring of a run, keyed by an id. `engram score` adds a new one without rerunning variants.
- **Baseline**: `baselines/<task>.json`, committed, holds pass counts, configuration and cost per variant and case.

Trial `status` is `ok`, `error`, `infra_error` or `sim_error`. `stopReason` is `done`, `stopped`, `max_steps`,
`max_turns`, `timeout`, `cost_limit` or `crash`. Infrastructure and simulator errors are left out of the pass rate
and retried up to three attempts. Verdicts are `pass`, `fail`, `error` or `skipped`.

## Project layout

```text
my-eval/
  engram.config.ts
  package.json          # optional "engram": { "nodeArgs": ["--import", "tsx"] }
  suites/
    tickets.jsonl
  baselines/
    tickets.json        # committed, written by `engram baseline save`
  labels/               # human labels and judge calibration, committed
  runs/                 # stored runs
    <run-id>/           # run id: YYYYMMDD-HHMMSSmmm-xxxx (UTC)
      meta.json
      trials.jsonl      # compressed to trials.jsonl.zst when the run completes
      cases.jsonl.zst   # copy of the cases the run used
      scores/<score-set>.jsonl
      scores/<score-set>.meta.json
  .cache/judge/         # cached judge verdicts, rescoring the same trials costs nothing
```

Node.js loads `engram.config.ts` without a build step: import local files with their `.ts` extension. Imports
without an extension or path aliases need tsx via `nodeArgs` in `package.json` or `--node-args="--import tsx"`.

## Commands

```sh
npx engram init <template>      # extraction, mcp-selection, mcp-agent, skill-trigger, skill-uplift
npx engram validate             # load config and every suite, list invalid case lines
npx engram variant check --variant baseline --case double-charge   # one case, nothing stored
npx engram run                  # run, store, score and print the report
npx engram score @              # rescore a stored run with the current checks
npx engram show @               # print a scored run's report
npx engram compare 4 7          # two runs, case by case, paired test
npx engram compare @ --variant baseline --variant candidate        # two variants of one run
npx engram ci @ --must-pass tag:critical --junit engram.xml --markdown engram.md
npx engram baseline save        # latest scored run to baselines/<task>.json
npx engram cases import rows.jsonl --to suites/tickets.jsonl
npx engram cases promote @ --to suites/promoted.jsonl
npx engram label @ --check polite
npx engram judge calibrate polite
npx engram export @ --failed --endpoint http://localhost:4318
npx engram list
npx engram schema
```

Run references: `#N`, `N`, `@` (latest) or the full run id. `score`, `show` default to `@`.

Common options: `--config <file>`, `--runs <dir>`, `--concurrency <n>` (worker processes, default 4),
`--node-args=<args>`, `--json` (also automatic when stdout is not a terminal).

`run` options:

```text
--task <name>        default: the only task
--variant <name>     repeatable, default all
-k <n>               repeats per case, default 3; keep 3+ for agents
--seed <n>           run seed, default 0
--timeout <ms>       per trial, default 120000
--case / --tag / --split / --limit   case selection; holdout runs only with --split holdout
--label <text>       name shown in reports
--max-cost <usd>     stop starting trials and scores at this cost
--resume <run>       run missing trials and rerun infrastructure errors
--failed             only cases that failed in the task's latest scored run
```

`--failed` runs report each case as "was 0/3, now 2/3" with no pass rate. `compare`, `ci` and `baseline save`
refuse them, because cases picked for failing pass more often on a rerun by chance.

`compare` options: `--variant` twice (baseline then candidate; once picks the same variant in both runs),
`--score-sets <a>,<b>` compares two scorings of one run verdict by verdict. Runs with no shared cases (two windows of
production traces) get an unpaired test and the `unpaired-compare` lint.

## Reading a report

```text
baseline
  pass rate 100.0% [34.2%, 100.0%] (wilson, 2 cases)  smallest detectable change 132.0 pp
  pass^3 100.0%  pass@1 100.0%  gap 0.0 pp  consistency 100.0%  flaky 0 cases
  completion 100.0% (done 6)
  topic: 100.0%  (pass 6, fail 0, error 0, skipped 0)
lints
  saturated-suite: ...
```

- Every pass rate has an interval. "smallest detectable change" is the difference the suite can resolve; a smaller
  difference between variants is noise. Add cases or repeats before acting on it.
- `pass@1` is the mean per-case pass rate. `pass^k` is the estimated chance that all k repeats of a case pass,
  averaged over cases. `gap` is the difference; a large gap means the variant is unreliable even when it can solve
  the case.
- `consistency` is the mean share of repeats that agree with the case's majority result. `flaky` counts cases with
  both passes and fails. `variance from repeats`, when shown, is the share of variance that comes from repeats
  rather than cases.
- Per-check lines show pass, fail, error and skipped counts.

Lints describe problems with the eval itself: `single-repeat-agent`, `same-family-judge`, `model-alias`,
`uncalibrated-judge`, `weak-judge`, `same-family-simulator`, `saturated-suite`, `cases-never-fail`,
`low-consistency`, `long-tail-steps`, `holdout-used`, `silver-labels`, `runtime-changed`, `limits-changed`,
`simulator-changed`, `unpaired-compare`, `checks-changed`, `cost-per-pass-up`. Fix the cause rather than hiding the
lint. No engram default may trigger a lint.

## Variants

```ts
import { commandVariant, fromFunction, type Variant } from '@2bad/engram'
import { generateText, type ModelMessage } from 'ai'

const oneTurn = fromFunction<{ text: string }, string>(async (ctx) => {
  const result = await generateText({ model: ctx.model('anthropic:claude-haiku-5-5'), prompt: ctx.input.text })
  return result.text
})

const session: Variant<string, string> = {
  start: async (ctx) => {
    const messages: ModelMessage[] = []
    return {
      send: async (message) => {
        messages.push({ role: 'user', content: String(message) })
        const result = await generateText({ model: ctx.model('anthropic:claude-haiku-5-5'), messages })
        messages.push(...result.responseMessages)
        return { output: result.text }
      },
      close: async () => {}
    }
  }
}

const program = commandVariant({ cmd: ['python', 'agent.py'] })
```

- `fromFunction` is a one-turn session. A session gets one `send` per turn; return `done: true` to end.
- `commandVariant` runs any program: case input as one JSON document on stdin, output as one JSON document on
  stdout, logs on stderr, non-zero exit fails the trial. Env: `ENGRAM_SEED`, `ENGRAM_FIXTURES` (path to JSON),
  `ENGRAM_TURN`. From turn 2, stdin is `{ history: [{ user, reply }], message }`. The program gets `OTEL_*` variables
  and engram records its OpenTelemetry GenAI traces, so an instrumented program needs no engram code.
- Configuration (models, parameters, system prompt, tool definitions) is recorded from the model calls, not
  declared. The optional `describe` argument covers what engram cannot see: `runtime`, `components`, `limits`.
- Trial context: `ctx.input`, `ctx.fixtures`, `ctx.model(id)` (records usage, cost, retries), `ctx.tools` (from
  `setup`), `ctx.record(span)`, `ctx.audit(record)`, `ctx.snapshot(name, value)`, `ctx.stop(reason)`, `ctx.seed`,
  `ctx.now()` (starts 2025-01-01T00:00:00Z, +1s per call), `ctx.id()` (seeded ids), `ctx.signal`.
- Always pass models through `ctx.model(id)`; a model built outside it is not recorded or priced.

## Checks

`checks: ({ expect, judge, ... }) => [...]` receives constructors typed for the task's case and output:

```text
expect(key?, { scorer? })              whole output vs expected, or output[key] vs expected[key]
outputContains / outputNotContains     text or list (all / none)
snapshotMatches(name, predicate?)      snapshot vs expected[name], partial object match
called / notCalled                     tool or list of tools
calledWith(tool, (args, case) => bool)
callOrder([tools])
policy({ allow, deny, args, order })
recovery()                             a later call to each faulted tool succeeded, diagnostic
judge({ name, model, rubric, view?, labels?, passLabels?, spans?, turns? })
classifier({ name, model, labels, passLabels })
ensemble({ name, rule: 'majority' | 'all' | 'any' }, [checks])
```

- A trial passes when every required check passes. Code checks are required by default. Judges, classifiers,
  `recovery` and per-span judges are diagnostic: reported, never failing a trial, until `required: true`.
- Set `required: true` on a judge only after calibration against human labels (`engram label`, 30+ trials, then
  `engram judge calibrate`). Required judges without calibration or with low kappa get lints.
- A missing label skips the case for that check; it never counts as a failure.
- Functions of the case: `called((testCase) => ...)` reads the expectation per case; `undefined` skips. Two checks of
  the same kind taking functions need distinct `name`s.
- `needs: ['answer']` skips a check when a named check did not pass (put cheap checks before judges).
- `group` sets a report heading (`outcome`, `process`, `risk`). `version` must change when a check's meaning or
  function changes; scoring then writes a new score set.
- Tool checks read audit records when the trial has them and the trace otherwise; the report names trace-only checks.
- Custom check: `{ name, run: (trial, testCase) => [{ name, pass, source: { kind: 'code' } }] }`. Set `expectedKey`
  when it reads one key of `expected` so `validate` can name bad cases.
- `engram score` reruns the current checks over stored trials. Change checks, then rescore instead of rerunning.

## Environments, faults, conversations

- `setup(fixtures, ctx)` returns `{ tools, snapshot?, dispose? }` before every trial. Tools calls are audit records.
  `initial` snapshot after setup, `final` after the variant ends (also on failure). A failing setup is `infra_error`.
- `faults` on a case: `{ tool, call: 1 | '*', throw: 'msg' }` or `{ ..., returns: value }`. Fault trials count in
  the pass rate.
- `scenario: { script?: string[], instructions?: string, maxTurns }` makes a case a conversation; `input` is the
  first user message. `instructions` needs `user: simulatedUser({ model })` on the task. Reaching `maxTurns` reports
  `max_turns` and does not count as completed. Simulator failures are `sim_error`; above 5% the variant is invalid.
- `judge({ turns: {} })` judges each turn; `spans: { filter }` judges each matching span.
- `createWorkspace(files)` gives a temp directory with `diff()` and `dispose()`.

## CI and baselines

```sh
npx engram run --label "$GITHUB_SHA"
npx engram ci @ --must-pass tag:critical --junit engram.xml --markdown engram.md
```

Rules: `--must-pass tag:<tag>`, `--margin <f>` (default 0.05 below baseline per variant), `--max-cost-increase <f>`,
`--max-infra <f>` (default 0.05), `--min-kappa <f>`. Exit code 1 when a rule fails, also when a variant is missing
from the baseline or the baseline was scored with other checks. `--baselines <dir>` moves the baseline directory.

Save the baseline again (`engram baseline save`, commit `baselines/<task>.json`) in the pull request that changes
results on purpose. `baseline save` refuses runs that are unscored, stopped early or `--failed`.

## Packages

- `@2bad/engram-mcp`: `mcpTools(ctx, { server, recording?, descriptions? })` gives audited MCP tools for an AI SDK
  agent (audit source `mcp:<name>`). `toolSelectionVariant({ server, model, descriptions? })` scores tool choice with
  `expect('tool')` (`none` when no tool fits). `recording: { file, mode: 'record' | 'replay', miss?, ignore? }`
  replays calls offline. `engram-mcp-proxy --name <n> --audit <file> -- <cmd>` audits agents that start their own
  servers; read records back with `readAuditFile` and `ctx.audit`.
- `@2bad/engram-skills`: `skillVariant({ skillsDir, target, mode: 'off' | 'on' | 'forced', model, maxTurns?,
  stopAtFirstDecision? })` on the Claude Agent SDK. Output `{ text, loadedSkills, decision }`. Trigger evals compare
  `decision` with `expected.triggers`; other skills in `skillsDir` are distractors. Uplift compares `off` vs `on`
  (what the skill adds) and `on` vs `forced` (loss from not loading it); workspace changes are in the
  `workspace.diff` snapshot. Needs `ANTHROPIC_API_KEY`.
- `@2bad/engram-otel`: `fromTraces({ files, name?, sample?, limit?, redact?, input?, output? })` returns
  `{ suite, variant }` built from OTLP JSON traces and logs. Traces sharing `gen_ai.conversation.id` become one
  multi-turn trial. No labels, so use label-free checks (policy, judges). Compare windows with `compare` (unpaired).

## Typical workflows

New eval:

```sh
npx engram init extraction
npx engram validate
npx engram variant check
npx engram run
```

Try a prompt change: add a second variant to the task, then

```sh
npx engram run -k 5
npx engram compare @ --variant baseline --variant candidate
```

Read the fixed and broken cases, configuration changes and cost per passing trial. Trust a difference only when it
exceeds the smallest detectable change.

Grow the suite from failures: `engram cases promote @ --to suites/promoted.jsonl`, add labels and fixtures that
`validate` asks for, tag must-never-fail cases `critical`. Keep a capability suite of hard cases and a regression
suite that must keep passing.

## Working on the engram repo

- pnpm workspace: `packages/engram`, `engram-mcp`, `engram-skills`, `engram-otel`. Sources in `source/`, imports
  through `~/` with `.ts` extensions.
- `pnpm test`, `pnpm test:unit`, `pnpm test:integration`, `pnpm check` (oxlint, oxfmt, tsc), `pnpm fix`. Tests are
  Vitest files named `*.unit.test.ts` or `*.integration.test.ts` next to the source.
- CLI commands are in `source/cli/main.ts` (usage text and the `commands` map) and `source/cli/*.ts`. A new option
  goes in the `options` of `source/cli/context.ts` and in the usage text.
- Lints live in `source/lints.ts`. Stored file formats have zod schemas in `source/store.ts`, `trial.ts`,
  `score.ts` and `case.ts`, exported through `jsonSchemas()`.
- When a stored format changes, bump its schema version and fail old runs with a message to rerun; no migrations,
  shims or legacy branches.
- Domain code (MCP, skills, vendors) belongs in packages, not core.
- Update the package README and `examples/*.md` with any user-facing change.
