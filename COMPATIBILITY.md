# Compatibility evidence

Status: experimental 0.9 release; certified for Codex 0.160.1, 0.167.0, 0.171.0, 0.174.0, 0.177.1, 0.179.0 and 0.180.0.

| Boundary | Evidence |
| --- | --- |
| Codex | npm `@openai/codex@0.160.1`, `@openai/codex@0.167.0`, `@openai/codex@0.171.0`, `@openai/codex@0.174.0`, `@openai/codex@0.177.1`, `@openai/codex@0.179.0` and `@openai/codex@0.180.0`; generated schemas and SHA-256 provenance under `test/fixtures/<version>` |
| Transport | newline JSON over stdio; 1 MiB frame cap, bounded FIFO, separate host RPC IDs |
| Thread policy | real initialize/start response; user reviewer and read-only sandbox |
| Command | real `exec_command` request, accept/deny, absent side effect before approval, file written only after accept |
| File | real patch interception through `exec_command`, full cached patch approval, accept/deny filesystem evidence |
| Questions | real built-in tool adds `isOther:true`; native fallback interrupts the turn. Restricted `isOther:false` subset tested with synthetic protocol messages only |
| Partner | production Partner service and an enrolled physical iPhone; command approve/deny/expiry, full patch approval, privacy refusal and customer-bound recipient enforcement |
| Runtime | Node 22 on macOS and Debian Linux verified from standalone installs; Node 24 on macOS and Ubuntu also verified |
| Packaging | ESM/CJS packed-consumer smoke with published SDK 2.3.0; standalone lock includes registry URL and integrity |

Regenerate the schemas with `npm run capture:protocol`. They include experimental fields because the supported live messages advertise `availableDecisions`; omitting `--experimental` hides that field from generated schema output. The adapter still refuses unrecognized permission-bearing fields.

A local command uses `environmentId:"local"` and may offer an exec-policy amendment. These are validated; the adapter can answer only the request itself. It never returns `acceptForSession` or any amendment. If the menu omits `decline`, a negative phone answer uses `cancel`.

The mock Responses service scripts the model's tool call but does not replace Codex: Codex validates the tool, requests approval, waits, executes/refuses the action, and emits the turn outcome. This proves the local protocol/execution seam, not mobile delivery or provider behavior. Linux sandbox behavior is checked by the monorepo release-candidate job and must be green before release.

Registry installation is a post-publication check. Local packed-consumer tests do not prove that the npm upload succeeded.

## Local verification, 2026-10-07

On Node 24.3.0/macOS: 106 adapter unit/race tests, 8 real-binary scenarios, 7 host lifecycle tests,
105 SDK tests, 33 Claude adapter regressions, and 20 OpenAI Agents adapter/hosted
regressions passed. The monorepo typecheck passed all 21 tasks. The mandatory
commit gate passed all checks. Packed ESM/CJS imports and the standalone mirror
build/tests/simulated example passed using the locally packed SDK candidate.

The initial sandboxed gate could not bind its localhost fixture; the full gate
was rerun with localhost access and passed. No test used personal Codex config,
a production Partner credential, or a real model endpoint.

## Standalone verification, 2026-10-08

The standalone lock now resolves published SDK 2.3.0 with its npm registry URL
and integrity. A clean install on Node 22.23.3/macOS passed typecheck, all 106
unit/race tests and all 15 pinned-binary/host lifecycle checks. The packed
adapter passed ESM/CJS consumer smoke with the registry SDK on Node 22.

A fresh standalone install in the official `node:22-bookworm` Linux container
also passed typecheck, all 106 unit/race tests and all 15 pinned-binary/host
checks with the registry SDK. Its temporary workspace was isolated from host
configuration and the container was removed after completion.

The [Ubuntu/Node 24 release-candidate job](https://github.com/aadilghani1/pushary/actions/runs/37647923638/job/112883426512)
passed the same 106 unit/race tests and 15 pinned-binary/host checks on October 7.
Its adapter source, tests, examples and package manifest match this revision.
The job built and packed the candidate without publishing it.

The mirror repository and npm package still returned 404 during this check.
No public repository, npm package, or trusted publisher was created, and the
release and provisioning remain blocked pending certification.


## Physical-phone certification, 2026-10-08

A dedicated Partner test customer was enrolled on a physical iPhone. The real
Codex 0.160.1 binary ran with isolated temporary configuration and workspace,
a scripted loopback Responses service and the production Partner API.

- Phone approval resumed the waiting command and wrote exactly the expected file.
- Phone denial interrupted the turn and wrote no file.
- An unanswered decision expired, interrupted the turn and wrote no file.
- A complete file patch reached the phone and approval applied its exact Unicode
  contents. The customer confirmed all beginning/end markers and lines were visible.
- Privacy refusal created no Partner decision and executed nothing.
- A customer-bound key overrode a different requested external ID; the resulting
  decision belonged to the enrolled customer. Enrollment, key issuance and submitting
  a customer answer with that key each returned HTTP 403.

No command or patch executed before an answer. A mistakenly approved denial test
executed as approved; it was repeated with a denial and passed. This verifies the
answer received, not an inferred user intention. One initial unanswered approval
attempt expired without execution and was then repeated successfully.

Known presentation limitation: patch newlines display as literal `\u{a}` text.
All contents are present, but multiline review is less readable. The display fix
is deferred; this release preserves the certified presentation. Native Codex
questions, restart recovery and exactly-once execution remain unsupported as
specified above. No real model-provider behavior was certified by this fixture.


## Codex 0.167.0 certification, 2026-11-07

The weekly protocol check found Codex 0.167.0 differs from 0.160.1 in two of the
eleven certified schemas:

- `CommandExecutionRequestApprovalParams`: the approval kind adds `humanCommand`, a
  managed checkpoint that Codex sends only to a host declaring the
  `requiredHumanApproval` initialize capability. The example host doesn't declare it,
  and the adapter refuses any kind other than `command`, so such a request goes to
  native review. A unit test covers it.
- `ThreadStartResponse`: new optional fields and changed unions inside turn, item, user
  input, error and message-phase definitions. `certifiedThread` reads none of them; the
  thread ID, status, approval policy, reviewer and sandbox it reads are unchanged.

The other nine schemas are byte-identical.

On Node 24.3.0/macOS, with `@openai/codex@0.167.0` installed and verified through
`codex --version`:
- 112 unit and race tests passed;
- the 8 real-binary scenarios passed, with requests validated against the 0.167.0 schemas: command approve, deny, privacy refusal and disconnect; file approve, deny and disconnect; and the native question fallback;
- the 7 host lifecycle checks passed.

The physical-phone certification above was not repeated. Partner delivery, answers,
expiry and recipient enforcement run through code this release does not change; the
Codex side of those paths is what the real-binary scenarios re-verify.

## Codex 0.171.0 certification, 2026-11-23

The weekly protocol check found Codex 0.171.0 differs from 0.167.0 in one of the
eleven certified schemas, `ThreadStartResponse`:

- `Thread` gains an optional, nullable `attachedToThreadId`: the parent that owns a
  persisted attached thread. `thread/start` takes no attachment parameter, so a thread
  the host starts is its own. The adapter keys every approval on the request's own
  `threadId` and claims only registered threads; a request from an attached thread the
  host never registered goes to native review. A unit test registers a thread start
  response carrying the field and checks the unregistered path; it is the same path
  0.167.0 had, since the adapter never reads the field.
- The `agentMessage` item gains an optional `moderation` (`AgentMessageModeration`,
  `AgentMessageDisplay`, `AnswerAnnotation`, `AnswerReplacement`, `BlockReason`,
  `HelplineSubject`, `TrustedContacts`): how ChatGPT should present a moderated final
  answer. It is attached to the completed answer item, not to approvals; a blocked
  turn still ends with `turn/completed`, which abandons any approval left in it. A unit
  test sends a blocked answer and then the turn's end; it passes because the adapter
  ignores the field, which is the point.
- `mcpToolCall` gains `environmentId`, `CodexErrorInfo` adds `bioPolicy` and
  `inferenceHookDenied`, and an audio content item may carry a `file_id` instead of
  `audio_url`. The adapter reads none of them.

`certifiedThread` still reads only the thread ID, status, approval policy, reviewer and
sandbox, and those definitions are unchanged. The other ten schemas are
byte-identical.

On Node 24.3.0/macOS, with `@openai/codex@0.171.0` installed and verified through
`codex --version`:
- 117 unit and race tests passed;
- the 8 real-binary scenarios passed, with requests validated against the 0.171.0 schemas: command approve, deny, privacy refusal and disconnect; file approve, deny and disconnect; and the native question fallback;
- the 7 host lifecycle checks passed.

The physical-phone certification above was not repeated, for the reason given for
0.167.0.

## Codex 0.174.0 certification, 2026-12-07

The daily protocol check found Codex 0.174.0 differs from 0.171.0 in two of the
eleven certified schemas.

`ThreadStartResponse`:
- `Thread` gains an optional, nullable `daybreakProgramPropagationEnrolled`, an
  experiment flag. `certifiedThread` reads only the thread ID, status, approval policy,
  reviewer and sandbox, so a thread carrying it registers as before. A unit test
  registers a 0.174.0 thread start response carrying the field and claims its request.
- `AgentMessageModeration` gains an optional `promptWellbeingResults` (`PromptWellbeingResult`),
  on the completed answer item, not on approvals.
- One `ThreadItem` variant gains an optional `imageMetadata`, and `CodexErrorInfo` adds
  `apiKeySpendLimitExceeded`, `projectSpendLimitExceeded` and
  `organizationSpendLimitExceeded`. The adapter reads none of them.

`DynamicToolCallResponse` becomes `DynamicToolCallResult`: the 0.171.0 shape
(`contentItems` and `success`) is still accepted, and a reply may now carry
`structuredContent` or, with `success: false`, an `errorMessage`. This is a reply the
host sends to Codex; the adapter never sends one.

The other nine schemas are byte-identical.

On Node 24/macOS, with `@openai/codex@0.174.0` installed and verified through
`codex --version`:
- 125 unit and race tests passed;
- the 8 real-binary scenarios passed, with requests validated against the 0.174.0 schemas;
- the 7 host lifecycle checks passed;
- the CLI's setup test against the real Codex binary passed.

The physical-phone certification above was not repeated, for the reason given for
0.167.0.

## Codex 0.177.1 certification, 2026-12-14

The daily protocol check found Codex 0.177.1 differs from 0.174.0 in one of the eleven
certified schemas, `ThreadStartResponse`. 0.177.1 is the newest 0.177 release older
than the repository's minimum release age; 0.177.3 and 0.177.4 were still inside it.

- `Turn` gains an optional, nullable `clientTurnId`, an identifier the caller may
  supply when starting a turn. The adapter reads only a turn's `id`, from the
  `turn/started` and `turn/completed` notifications. A unit test registers a 0.177.1
  thread whose turns carry it, claims a request in such a turn and abandons it when
  that turn completes.
- `ImageGenerationInputImage.path` changes from `AbsolutePathBuf` to
  `LegacyAppPathString`, a plain string described as the path on the source computer,
  so it may no longer be absolute. It sits on a completed image generation item. The
  adapter never reads image generation items or their paths: the only paths it reads
  are those of file changes, whose schemas are unchanged.
- The `ApprovalsReviewer` description now says eligible OpenAI sessions default to
  `auto_review`. The values are unchanged. The adapter already claims a thread only
  when the start response reports `approvalsReviewer: 'user'`, and the example host
  asks for `user` explicitly, so a thread Codex reviews itself stays with Codex.
- The descriptions of the thread's `environments` and of image generation inputs are
  reworded.

The other ten schemas are byte-identical.

On Node 24/macOS, with `@openai/codex@0.177.1` installed and verified through
`codex --version`:
- 131 unit and race tests passed;
- the 8 real-binary scenarios passed, with requests validated against the 0.177.1 schemas;
- the 7 host lifecycle checks passed;
- the CLI's conformance tests against the real Codex binary passed.

The physical-phone certification above was not repeated, for the reason given for
0.167.0.

## Codex 0.179.0 certification, 2026-12-21

The daily protocol check found Codex 0.179.0 differs from 0.177.1 in two of the eleven
certified schemas. 0.179.0 is the newest release older than the repository's minimum
release age.

- `CommandExecutionRequestApprovalParams`: the `approvalId` description now says a
  sandbox retry keeps the same `itemId` and gets its own `approvalId`. The field and its
  type are unchanged. Codex sends the retry as a new request with its own RPC id, and the
  adapter keys each request and its decision's idempotency key by RPC id and
  `approvalId`, so a retry is a new question and an answer to the first approval never
  answers it. A closed RPC id is never reused. A unit test answers a 0.179.0
  command approval, then sends a retry with the same `itemId` and a new `approvalId`,
  and checks that it creates a second decision with a different idempotency key.
- `ThreadStartResponse`: error info gains the value `gatewaySpendLimitExceeded`, and the
  response gains an optional `isolatedDynamicTools` boolean. The adapter reads neither.

The other nine schemas are byte-identical.

On Node 24/macOS, with `@openai/codex@0.179.0` installed and verified through
`codex --version`:
- 134 unit and race tests passed;
- the 8 real-binary scenarios passed, with requests validated against the 0.179.0 schemas;
- the 7 host lifecycle checks passed;
- the CLI's conformance tests against the real Codex binary passed;
- a fresh capture shows no difference from the certified fixtures.

The built-in question tool in 0.179.0 still sets `isOther:true` on every question
(`codex-rs/core/src/tools/handlers/request_user_input_spec.rs`), so its questions still
need native UI.

The physical-phone certification above was not repeated, for the reason given for
0.167.0.

## Codex 0.180.0 certification, 2026-12-28

The weekly protocol check found Codex 0.180.0 differs from 0.179.0 in one of the eleven
certified schemas, `ThreadStartResponse`. 0.180.0 is the newest release older than the
repository's minimum release age.

- The `agentMessage` item gains an optional `fileEnvironment` (`MessageFileEnvironment`):
  where file links in a message point.
- The `functionCallOutput` item gains an optional `isSteer` and `kind`
  (`FunctionCallOutputKind`). Its description says the kind is for display and grants no
  authority.
- The description of `daybreakProgramPropagationEnrolled` is reworded.

`certifiedThread` reads only the thread ID, status, approval policy, reviewer and sandbox,
and those definitions are unchanged. The other ten schemas are byte-identical.

On Node 24/macOS, with `@openai/codex@0.180.0` installed:
- 136 unit and race tests passed;
- the 8 real-binary scenarios passed, with requests validated against the 0.180.0 schemas;
- the 7 host lifecycle checks passed;
- a fresh capture shows no difference from the certified fixtures.

The built-in question tool in 0.180.0 still sets `isOther:true` on every question, so its
questions still need native UI.

The physical-phone certification above was not repeated, for the reason given for
0.167.0.
