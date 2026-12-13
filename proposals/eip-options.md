# EIP options for the Open Factory Spec

Status: proposal for discussion, non-normative. Reviewed against spec v0.1 at `a2e08ab` on 2026-12-13. Pattern names follow Hohpe & Woolf, *Enterprise Integration Patterns* (EIP).

## Summary

A factory is a messaging system. Events arrive from forges, trackers, chat, cron and webhooks. Automations filter them and start runs. A foreman drives a multi-step process, stages exchange requests and replies, people answer gate questions, and scorers observe finished work.

v0.1 defines the structure of that system precisely and says almost nothing about how its messages behave. A search of `SPEC.md`, `README.md`, `docs/` and `schemas/` for retry, timeout, expiry, dedupe, concurrency, parallel, queue, failure, cancel and correlation finds no rule. The only hooks are `deliveryIdHeader` (§5.6), "evaluated in order" (§5.3) and "pauses" (§5.3), although `SPEC.md` says it specifies the "execution semantics that JSON Schema alone cannot express".

The behavior exists anyway, in three places:

| Where it lives today | Example | Consequence |
| --- | --- | --- |
| Runtime behavior the spec does not mention | Warp Factories dedupes webhook deliveries, wraps payloads and takes the first matching edge | Two conforming runtimes can run one tree differently |
| Prose in prompts | "Reuse existing issues, branches, PRs, and worker conversations." | An LLM redoes routing on every run, after a sandbox has started, and no validator can check it |
| Nowhere | Loop bounds, gate deadlines, burst control, failure exits | Undefined |

EIP names each behavior and lists what a complete definition needs: a reply needs a return address, a router needs a default route, an aggregator needs a timeout. Applying it here buys:

- **Portability.** The README says the spec "separates what a factory does from the infrastructure that runs it". That holds only where message behavior is specified.
- **Cheaper and safer runs.** A runtime can dedupe, filter and correlate before it starts a sandbox. An LLM doing the same work costs a run each time, and a wrong guess can open a second pull request.
- **Validation.** Channel references and filters can be checked in CI once they are declared.
- **A shared vocabulary** for the open upstream proposals [#2], [#3] and [#4].

## The factory as a message flow

```mermaid
flowchart TB
  SRC["Sources: forges, trackers, chat, webhooks, cron"]
  CA["Channel Adapter: integrations, webhooks"]
  A1["1 Idempotent Receiver"]:::gap
  A2["2 Named channel and Message Filter"]:::gap
  A6["6 Envelope Wrapper and Claim Check"]:::gap
  A3["3 Correlation Identifier"]:::gap
  A7["7 Flow control"]:::gap
  PM["Process Manager: foreman and blueprint"]
  SW["Stage workers: Request-Reply"]
  A4["4 Human gate: Return Address and expiry"]:::gap
  A5["5 Default route and failure exit"]:::gap
  WT["Wire Tap: scorers"]
  A9["9 Lifecycle events"]:::gap
  A8["8 Test Message: benchmark trials"]:::gap
  SRC --> CA --> A1 --> A2 --> A6 --> A3 --> A7 --> PM
  PM --> SW --> PM
  PM --> A4 --> PM
  PM -.-> A5
  PM --> WT --> A9
  A9 -.-> A2
  A8 --> PM
  classDef gap stroke-dasharray: 5 5
```

Solid boxes are defined by v0.1. Dashed boxes are the nine areas below: the spec names the pattern without defining it, or lacks it.

## Options at a glance

| # | Area | EIP patterns | Lives today in | Smallest change | Payoff |
| --- | --- | --- | --- | --- | --- |
| 1 | Delivery identity and acknowledgement | Idempotent Receiver, Guaranteed Delivery | Runtime | Text | No duplicate runs on sender retries |
| 2 | Named channels and fail-closed filters | Datatype Channel, Selective Consumer | Runtime | One field, text | One-step apply; a typo cannot widen a trigger |
| 3 | Event-to-task correlation | Correlation Identifier, Message History | Prose, runtime | Two fields, text | Follow-ups reach the right task; no second pull request |
| 4 | Human gates | Request-Reply, Return Address, Message Expiration | Prose, runtime | Three fields | Gates that can be answered, and that end |
| 5 | Blueprint routing completeness | Content-Based Router, Dead Letter Channel | Runtime, nowhere | Two fields, text | No silent completion; bounded loops |
| 6 | Event envelope and payload | Envelope Wrapper, Claim Check, Content Filter | Runtime | Text, one field | Portable prompts; smaller injection surface |
| 7 | Flow control at intake | Competing Consumers, Aggregator, Message Expiration | Nowhere | One field group | A burst is one run, not N |
| 8 | Benchmarks and scorers as test traffic | Test Message, Wire Tap | Runtime, nowhere | One field, text | Trials cannot touch production |
| 9 | Lifecycle events | Event Message, Publish-Subscribe Channel | Runtime | Text, catalogue | Improvement loops as ordinary automations |

Areas 1 and 2 close gaps that break documented features, and cost the least. Areas 3 to 6 move behavior that already exists in runtimes or prompts into the spec. Areas 7 to 9 add capability.

## Areas

Each area lists what the spec says, the evidence that it matters, the patterns, and the smallest change. Field names in the sketches are illustrations. Every sketched field is optional and additive, so 0.1 trees stay valid, and each can be trialled under an `x-` key first (§1).

### 1. Delivery identity and acknowledgement

**Spec today.** `deliveryIdHeader` is an "Optional HTTP header name carrying the sender's idempotency / delivery identifier" ([`webhook.schema.json`](../schemas/webhook.schema.json)). §5.6 constrains only the header's name. No text says what a runtime does with the value, what identifies a delivery when the header is absent, what identifies forge, tracker, chat or cron events, or what a sender is told.

**Evidence.**

- The spec's own example sets `deliveryIdHeader: Sentry-Hook-Resource` ([`docs/webhooks.md`](../docs/webhooks.md)). Sentry documents that header as the resource type (`issue`, `error`, `comment`, ...) and `Request-ID` as the "unique identifier" ([Sentry][sentry-webhooks]).
- Warp Factories dedupes on the named header: "A delivery whose identity was already accepted returns `202`, starts nothing" ([Warp webhooks][warp-webhooks]). Under that rule the example would treat every Sentry `issue` delivery after the first as a duplicate for as long as the identity is remembered. This is inferred from the two documents, not tested.
- When no header identifies a delivery, Warp falls back to a hash of the body, so "identical bodies count as duplicates". Another runtime may start a run per delivery. One tree, two run counts.

**Patterns.** Idempotent Receiver; Guaranteed Delivery for the acknowledgement.

**Smallest change.** Text only, in §5.4 and §5.6:

- The delivery identity is the `deliveryIdHeader` value when declared and present, otherwise a runtime-derived identity. The header MUST be unique per delivery.
- A runtime MUST NOT start a run for an identity it already accepted for that webhook, and MUST answer the duplicate with the same success status.
- Provider events are deduplicated by provider event id, schedule firings by (automation, `schedule.name`, scheduled time).
- Success means the delivery is durably accepted for evaluation. A disabled webhook rejects deliveries. Events that arrive while an automation is disabled are discarded.
- Change the example header to `Request-ID`.

The dedupe store, window length, status codes and rate limits stay runtime-internal.

### 2. Named channels and fail-closed filters

**Spec today.** A trigger has `provider`, `event`, `filter` and `schedule` ([`automation.schema.json`](../schemas/automation.schema.json), `#/$defs/trigger`). §2 says webhooks "derive their canonical identity from their directory or file name", yet no field lets a trigger name `webhooks/<name>.yaml`. `filter` is `{"type": "object"}`, the one core object whose keys and values are unconstrained in a schema set that otherwise rejects unknown keys (§1). §5.4 adds: "absent keys act as wildcards. Specific provider/event names and filter keys are runtime-defined."

**Evidence.**

- Warp binds by a server-assigned id: `webhook_ids` "takes a one-item list containing exactly one UID, not a file name. Warp assigns the UID when the webhook file first applies" ([Warp webhooks][warp-webhooks]). A tree cannot be applied to a fresh runtime in one step.
- The upstream `cve-remediation` example ships `webhooks/scanner-alerts.yaml` with no automation subscribed to it. Its README tells the reader to "apply the factory first, copy the server-assigned webhook UID from the factory dashboard, and then add an automation" ([examples][examples]).
- Warp rejects unknown filter input: "Unknown event names, keys, and operators are rejected" ([Warp triggers][warp-triggers]). The spec does not require that. On a runtime that ignores unknown keys, a typo such as `label:` counts as absent, and the trigger matches every event of that kind.
- Provider ids drift between declaration and use: `integrations[].type` lists `microsoft-teams` as an example, while Warp says "Use `provider: teams`, not the integration identifier `microsoft-teams`" ([Warp triggers][warp-triggers]).

**Patterns.** Datatype Channel (one named channel per source), Selective Consumer, Message Filter.

**Smallest change.** One trigger field and text in §5.4:

```yaml
triggers:
  - provider: webhook
    event: received
    webhook: scanner-alerts      # new: webhooks/scanner-alerts.yaml MUST exist
    filter:
      payload:
        severity: { in: [critical, high] }
```

- A bare list is shorthand for `{in: [...]}`. Standard operators are `in`, `not_in`, `exists` and `contains`, the set Warp already documents.
- A runtime MUST reject a provider, event, filter key or operator it does not support. A filter that cannot be evaluated MUST NOT match.
- `provider` MUST be `schedule`, `webhook`, `factory` (area 9), a declared `codeForges` entry or a declared `integrations[].type`.

Per-provider key catalogues stay runtime-defined.

### 3. Event-to-task correlation

**Spec today.** An automation's body is "the run prompt dispatched when a trigger fires" (§3). Nothing defines a task's identity, whether an event starts a task or joins one, what happens when one event matches several automations, or whether the factory's own pull requests and comments trigger it again. §5.7 depends on a "logical task tree" that is never defined.

**Evidence.**

- Warp correlates by heuristic: "A matching comment can continue an existing work item associated with the same factory and issue. Without that association, fallback routing can start separate work" ([Warp triggers][warp-triggers]). Its live automation schema has `continueExistingConversation` ("Omitted or null means true"), a field the spec lacks ([Warp schemas][warp-schemas]).
- Fan-out is implicit: "each match starts its own run" ([Warp automations][warp-automations]). Loop prevention is a provider default (`skip_bots: all` when the key is omitted, per [Warp triggers][warp-triggers]), which §5.4's wildcard rule for absent keys does not allow for.
- Example authors write the rest as prose that an LLM re-executes on every run ([examples][examples]):
  - "Check that this event is intended for this factory; otherwise stop silently. Read linked work before creating anything. Reuse existing issues, branches, PRs, and worker conversations." (`sdlc-issue-to-pr/factory.yaml`)
  - "call `get_task` with the triggering pull request URL as `reference`" and "If no owning task resolves, report that and stop" (`poteto-factory`, PR closed or merged)
  - "Continue the existing work — do not triage, and do not open a second pull request." (`poteto-factory`, PR review submitted)
  - `factory:<alias>` labels on issues and pull requests, used as a hand-carried routing key.

**Patterns.** Correlation Identifier, Process Manager (instance lookup), Publish-Subscribe Channel (stated explicitly), Message History (loop detection).

**Smallest change.** Two trigger fields and text in §5.4:

```yaml
triggers:
  - provider: github
    event: pull_request_review_submitted
    onExistingTask: resume     # resume | start | ignore
    onNoTask: ignore           # start | ignore
```

- A task is a root run and its descendants. An event's subject (issue, pull request or thread; for webhooks a declared payload path) is its correlation key, and a task owns the subjects it creates.
- Each matching automation starts at most one run per event.
- Events caused by the factory's own runs MUST NOT start new tasks unless the trigger opts in.

### 4. Human gates

**Spec today.** "the stage pauses until a human response satisfies `outputs`" (§5.3). A gate has `when`, `prompt` and `outputs` ([`factory.schema.json`](../schemas/factory.schema.json), `#/$defs/blueprintGate`). No field says where the question is posted, who may answer, how an answer is tied to the question it answers, or how long to wait.

**Evidence.**

- Warp: "Answer a gate in the original conversation with the foreman. An unanswered question keeps the stage open." and "Gates and prompts guide the workflow. They do not enforce repository permissions." ([Warp blueprints][warp-blueprints])
- A task started by cron or a webhook has no original conversation. The `cve-remediation` example works around that in prose: its gate opens only "on an interactive GitHub or Slack request", and "Weekly scheduled sweeps post a summary without opening a gate".
- Answer matching is prose as well: "A new spec revision needs a new answer." and "A question or unrelated reply leaves the gate open." (`sdlc-issue-to-pr`); "never treat an unrelated comment or stale reply as approval" (`cve-remediation`).

**Patterns.** Request-Reply, Return Address, Correlation Identifier, Message Expiration.

**Smallest change.** Three gate fields and one rule:

```yaml
gates:
  schema_signoff:
    prompt: Review the spec and confirm whether the schema change is approved.
    outputs: "'approved' to proceed, or 'revise' with feedback."
    replyTo: { integration: slack, channel: "#arch-review" }   # default: the task's origin
    timeout: P3D          # ISO 8601 duration
    onTimeout: handoff    # sibling stage or end
```

- An answer satisfies a gate only when it addresses that gate instance. A gate with no reachable return address follows `onTimeout` instead of waiting.

Who may answer is an access question. Coordinate it with [#3].

### 5. Blueprint routing completeness

**Spec today.** "Edges in a conditional list are evaluated in order" (§5.3). Every listed edge requires `when` ([`factory.schema.json`](../schemas/factory.schema.json), `#/$defs/blueprintEdges`), so a default edge cannot be declared. Nothing covers a failed or blocked child run, a stage revisited without bound, or what a directly entered stage receives as `inputs` and whether its `to` edges are then followed.

**Evidence.**

- Warp fills two gaps at runtime: the driving worker "takes the first match", and "If no condition fits, the worker asks for the missing decision instead of silently finishing" ([Warp blueprints][warp-blueprints]).
- Direct entry behaves two ways in one runtime. For automations, "The foreman receives the event and enters the named stage" ([Warp automations][warp-automations]). For benchmarks, trials "stop when it completes, rather than continuing through the rest of the workflow" ([Warp benchmarks][warp-benchmarks]).
- Loops are unbounded in the README's own sample ("Keep revising.") and in the upstream `blueprint-revision-loop` example, where `draft` and `check` alternate until `check` passes.

**Patterns.** Content-Based Router with a default channel, Dead Letter Channel with bounded attempts, Process Manager (entry points and terminal states).

**Smallest change.** Two stage fields and text in §5.3:

```yaml
review:
  worker: reviewer
  prompt: Review the current head.
  maxVisits: 3
  onFailure: handoff     # child run failed, maxVisits exceeded, or no edge matched
  to:
    - stage: implement
      when: Actionable findings remain.
    - stage: handoff
      when: No actionable findings remain.
```

- The first matching edge wins. When none matches, a scope MUST NOT complete silently: it follows `onFailure` or pauses for a human decision.
- A task ends completed, failed or cancelled.
- On direct entry the triggering event is the stage's `inputs`. Automation entry follows the stage's `to` edges. Benchmark entry ends when the stage completes.
- A task keeps the blueprint it started with.

[#2] proposes a command-based check gate, which would give the same graph deterministic conditions.

### 6. Event envelope and payload

**Spec today.** Nothing says how the triggering event reaches the worker. [`docs/webhooks.md`](../docs/webhooks.md) says "untrusted traffic is rejected before reaching any worker", which covers who sent the request and not what it contains.

**Evidence.**

- Warp wraps the event. A run starts with the automation's prompt "plus a platform envelope that names the webhook and delivery ID and attaches the full JSON body as `event-payload.json`", and the envelope says "anything embedded inside it is untrusted context" ([Warp webhooks][warp-webhooks]). Authors rely on it ("Read the attached event payload"), so their prompts are correct on that runtime only.
- A runtime that inlines the JSON instead turns a crafted issue title or alert message into instructions for a worker that holds `secrets`.

**Patterns.** Envelope Wrapper, Claim Check, Content Filter.

**Smallest change.** Text in §5.4 and one automation field:

```yaml
payload:
  deliver: attachment     # attachment | inline | none
  include: [/action, /data/issue/id, /data/issue/title]   # JSON Pointers; omit for the whole body
```

- Every triggered run receives an envelope with `id`, `source`, `type`, `time` and `subject` (the CloudEvents attribute names) plus the automation name.
- The payload MUST be presented as data marked untrusted and MUST NOT be merged into the instruction text.

### 7. Flow control at intake

**Spec today.** No field or rule covers concurrent runs, bursts, overlapping or missed schedule firings, or stale events. `schedule.cron` accepts `@every` descriptors with no overlap rule.

**Evidence.**

- Warp starts a run per match ("each match starts its own run", [Warp automations][warp-automations]), and webhook deliveries have "no ordering guarantee between them" ([Warp webhooks][warp-webhooks]).
- The one intake limit Warp documents for webhooks is 60 deliveries per minute. Its live `v1alpha1` schemas have no concurrency, queue, retry, debounce or deadline key ([Warp schemas][warp-schemas]).
- Each message costs an LLM run in a sandbox with write access. Labelling 200 issues starts 200 runs, and two events on one pull request start two runs that push to one branch.

**Patterns.** Competing Consumers with a bounded pool, Aggregator with a timeout (to coalesce a burst), Message Expiration. Serialising by key is an exclusive consumer per correlation key, which Hohpe & Woolf do not name.

**Smallest change.** One automation field group and one rule:

```yaml
concurrency:
  key: subject           # subject | automation | none
  limit: 1
  onConflict: queue      # queue | skip | replace | coalesce
  expiresAfter: PT2H     # drop a queued event older than this
```

- Missed schedule firings are not replayed.

[#3] proposes `lanes` for ordering, WIP limits and reserved capacity. Lanes order work that was admitted. This area decides whether an event becomes work.

### 8. Benchmarks and scorers as test traffic

**Spec today.** §5.8 is structural. A trial runs the production workers with their `secrets` and `integrations`, and nothing marks it as a trial or keeps its effects out of production. A `scopeMode: task` trial crosses gates with nobody to answer. §5.7 says a scorer "Evaluates completed work", and the schema samples a "Percentage of eligible runs to score", but neither "completed" nor "eligible" is defined.

**Evidence.**

- Warp: "A blocked trial remains **Blocked**" ([Warp benchmarks][warp-benchmarks]).
- Its live schemas carry two fields the spec lacks: `benchmarkRepoSubstitutions`, which redirects trial repositories, and `sourceRunId` on tasks ("Provenance only.").
- The README's sample `implement` stage says "open a pull request". Nothing in the spec stops a matrix of configurations and tasks from opening real pull requests, firing production automations, or being sampled by production scorers.

**Patterns.** Test Message (inject, mark, filter before business effects), Wire Tap, Message Store (provenance).

**Smallest change.** One task field and text in §5.7 and §5.8:

```yaml
# benchmarks/<suite-slug>/tasks/<task-slug>.yaml
gateAnswers:
  schema_signoff: approved
```

- Trial runs are marked as trials. Events they cause MUST NOT fire automations, and scorers MUST NOT sample them unless selected for the suite.
- A gate with no `gateAnswers` entry fails the trial instead of waiting.
- A task is complete when its root scope reaches `end` or fails.

[#4] proposes recording which benchmark run validated a configuration. It needs the same trial identity.

### 9. Lifecycle events

**Spec today.** Scores are produced and consumed by nothing. No trigger can react to a failed run, an opened gate or a failing score, although the README presents scores as the input to "self-improvement loops".

**Evidence.**

- Warp exposes one lifecycle event, `provider: factory` with `event: work_item_stage_changed`, filtered by fixed values (`TRIAGE`, `SPEC`, `IMPLEMENT`, `REVIEW`, `COMPLETE`, `CANCELLED`) and not by the blueprint's own stage names ([Warp triggers][warp-triggers]).
- Its improvement loop is platform-managed. `selfImprovement.failedRunThreshold` is the number of "Distinct scored-failing source runs per Agent required for scheduled self-improvement", with an "age-based flush" ([Warp schemas][warp-schemas]). That is an Aggregator with count and timeout completion, and the spec cannot express it.

**Patterns.** Event Message, Publish-Subscribe Channel, Aggregator.

**Smallest change.** Text and a catalogue. `provider` is already a free string, so no schema change is needed:

```yaml
triggers:
  - provider: factory          # reserved
    event: score_recorded      # also: run_failed, stage_completed, gate_opened, gate_expired, task_completed
    filter:
      scorers: [Implementation Code Quality]
      passed: [false]
```

- Events are named in the past tense and filtered by the tree's own stage, worker and scorer names.
- The loop rule from area 3 applies: an event caused by a task does not start a new task unless the trigger opts in.

## Deferred: parallel stages

An edge list selects one next stage, and with a blueprint "the blueprint graph determines all spawning relationships" (§5.2), so parallel work cannot be declared. The upstream `sdlc-issue-to-pr` example runs `implement` and `mobile-build` in sequence and writes the join as prose: "Wait for every required PR, including the iOS result." Splitter, Aggregator and Scatter-Gather fit, but every join needs a correlation key, a completion condition, a timeout and a partial-result policy. Hold this until areas 3, 5 and 7 have defined correlation, failure exits and concurrency.

## Already present

These constructs already implement a pattern correctly and need no change.

| Construct | Pattern |
| --- | --- |
| `schemaVersion` and `x-` keys (§1) | Format Indicator |
| `integrations`, `codeForges`, `webhooks/<name>.yaml`, `mcpServers` | Channel Adapter |
| Trigger `filter` with AND semantics (§5.4) | Message Filter |
| Automation body as "the run prompt" (§3) | Message Translator, event to command |
| Blueprint scopes driven by a worker (§5.3) | Process Manager |
| Ordered `to` edges with natural-language `when` (§5.3) | Content-Based Router; LLM evaluation is a deliberate choice |
| Child runs "passing `inputs` from context and reading `outputs` from the child's result" (§5.3) | Request-Reply |
| Foreman plus `spawnableBy` allowlist (§5.2) | Message Dispatcher |
| Scorers on a separate `scorerDefaults` chain with `samplingRate` (§4, §5.7) | Wire Tap |
| `startingRepoRefs` pinned to commit SHAs (§5.8) | Test Message inputs; area 8 covers marking and isolation |

## Not worth adopting

- **Canonical Data Model or Normalizer across providers.** Every provider change would become a spec change. Keep native payloads behind the envelope in area 6.
- **Typed schemas for stage `inputs` and `outputs`.** Prose contracts read by the scope worker are the design.
- **An expression language for `when`.** The README chooses natural-language transitions "Instead of rigid mechanical rules".
- **Resequencer.** The concurrency key in area 7 covers the real hazard.
- **Routing Slip and Dynamic Router.** The next step depends on results, and the blueprint already owns the route.
- **Saga compensation fields.** Side effects are pull requests and comments under human review, so `onFailure` to a handoff stage is enough.
- **Durable Subscriber for disabled automations.** Replaying a backlog of stale events into LLM runs is worse than dropping them.
- **Broker, outbox and storage choices, Control Bus, Smart Proxy, Channel Purger.** These are runtime internals. The spec should state outcomes only.

## Order of work

1. **Text only.** Areas 1 and 6, the first-match, no-match and direct-entry rules of area 5, the fail-closed rule of area 2, the completion rule of area 8, and the `docs/webhooks.md` example. No schema changes, and Warp Factories already behaves this way for most of them.
2. **Optional fields.** `trigger.webhook`, `onExistingTask` and `onNoTask`, gate `replyTo`, `timeout` and `onTimeout`, stage `onFailure` and `maxVisits`, `payload`, `concurrency`, task `gateAnswers`. Trial each under an `x-` key first, except `trigger.webhook`, which fixes a core feature that cannot be expressed today.
3. **Catalogue and constructs.** The `factory` event catalogue (area 9), then parallel stages.

## Sources

- This repository at `a2e08ab`: `SPEC.md`, `README.md`, `docs/`, `schemas/`.
- Warp Factories documentation, read 2026-12-13: [webhooks][warp-webhooks], [triggers][warp-triggers], [automations][warp-automations], [blueprints][warp-blueprints], [benchmarks][warp-benchmarks] and the live [`v1alpha1` schemas][warp-schemas]. These describe one implementation. The spec does not bind them.
- [`warp-factory-examples`][examples] at `3d3bc5d`: `sdlc-issue-to-pr`, `cve-remediation`, `poteto-factory`, `blueprint-revision-loop`.
- [Sentry integration platform webhooks][sentry-webhooks], read 2026-12-13.
- Upstream proposals [#2], [#3] and [#4].

[warp-webhooks]: https://docs.warp.dev/factories/webhooks/
[warp-triggers]: https://docs.warp.dev/factories/automation-triggers/
[warp-automations]: https://docs.warp.dev/factories/automations/
[warp-blueprints]: https://docs.warp.dev/factories/blueprints/
[warp-benchmarks]: https://docs.warp.dev/factories/benchmarks/
[warp-schemas]: https://app.warp.dev/api/v1/factory-files/schemas/v1alpha1
[examples]: https://github.com/warpdotdev/warp-factory-examples/tree/3d3bc5df1fe23192b90e1429a8bc4e91252711d4/examples
[sentry-webhooks]: https://docs.sentry.io/organization/integrations/integration-platform/webhooks/
[#2]: https://github.com/warpdotdev/open-factory-spec/issues/2
[#3]: https://github.com/warpdotdev/open-factory-spec/issues/3
[#4]: https://github.com/warpdotdev/open-factory-spec/issues/4
