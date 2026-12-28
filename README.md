# @pushary/codex-app-server

Route live Codex app-server command and file approvals to an enrolled Pushary Partner customer. The host keeps control of Codex authentication, process lifetime, native UI, and response delivery. This MIT package uses only the public `@pushary/server` SDK.

Experimental release: certified for **Codex 0.160.1, 0.167.0, 0.171.0, 0.174.0, 0.177.1, 0.179.0 and 0.180.0**, Node 22/24, and **@pushary/server >=2.19.0**. See [compatibility and verification](COMPATIBILITY.md).

[Connect a test customer](https://pushary.com/sign-up?from=agent&plan=partner&utm_source=github&utm_medium=oss-adapter&utm_campaign=pushary-codex-app-server&utm_content=partner-start) · [Partner setup guide](https://pushary.com/docs/agents/build/quickstart?utm_source=github&utm_medium=oss-adapter&utm_campaign=pushary-codex-app-server&utm_content=guide)

Live delivery requires a Pushary Partner workspace, from $99 a month, and an enrolled customer. The compatibility limits above still apply.

## What your customer sees

Your customer opens your enrollment link once and connects the free Pushary app ([iPhone](https://apps.apple.com/us/app/pushary/id6785677563), [Android](https://play.google.com/store/apps/details?id=com.pushary.app)). They need no Pushary account or plan. When Codex asks to run a command, their phone shows the full command, working directory and reason. For a file change it shows every path and diff. They approve or deny that one request. A denial, an error or no answer by the deadline never grants permission.

**Miss the push and Pushary calls them.** With a full-access key, turn on calls and confirm your brand name in your Pushary dashboard under **Calls**. A yes-or-no approval your customer leaves unanswered then rings their phone: "Hi Sam, this is Pushary calling for Acme." They answer out loud, and your code gets the answer as if they had tapped it. They opt in first: they turn calls on in the Pushary app and confirm their number on a free test call. A key bound to one customer never places a call. The call rings 2 minutes after the decision opens unless you set another delay. Outside the customer's calling hours (8 to 21 by default) it waits for the next window if the decision is still open then, and past their daily call limit it does not ring. With about 20 seconds of ringing and up to 3 minutes of talk, the decision must stay open, and your code must still take the answer, for at least 6 minutes after it opens. The default 300-second decision deadline leaves room only for a short call, so raise it toward 600 seconds (`timeoutMs: 600_000`) when you want calls. Partner Launch, Growth and Scale include 30, 300 and 1,000 call minutes a month, metered past that up to a monthly spend cap you set. Calls start once your Partner plan is paid. [How calls work](https://github.com/Pushary/pushary-server#ring-the-end-user-when-nobody-answers)

Pushary hosts the phone delivery and the decision record. Your host keeps Codex, its authentication, the process, the native UI and every reply to Codex.

Approving your own Codex sessions from your phone needs no code: `npx -y pushary@latest setup` connects Codex on the Agent, Agent Pro or Team plan. See [Codex setup](https://pushary.com/docs/agents/guides/codex?utm_source=github&utm_medium=oss-adapter&utm_campaign=pushary-codex-app-server&utm_content=readme).

## Install and enroll

```sh
npm install @pushary/codex-app-server
```

Install Codex separately if your host launches it. The adapter never installs or starts a Codex process automatically.

```ts
import { connect, createPusharyCodexHandler } from '@pushary/codex-app-server'

const enrollment = await connect({
  apiKey: partnerBackendKey,
}, authenticatedCustomerId)
```

Use a full-access Partner backend key for enrollment and issuing customer-bound keys. Agent and customer-bound keys cannot enroll users.

Show the returned enrollment link inside your authenticated customer flow. The customer must enroll before receiving decisions. `externalId` comes from your authenticated tenant/customer mapping, never from model output. Keep the Partner key on your host; do not put it into the agent's environment or workspace. Each handler belongs to one tenant, customer and live connection. A full-access key requires your host to enforce tenant isolation; a customer-bound key also enforces the recipient at the API boundary, but it never places a phone call. Use a full-access key when a missed push should ring the customer.

## Attach to your transport

```ts
const approvals = createPusharyCodexHandler({
  apiKey: partnerApiKey,
  tenantId: authenticatedTenantId,
  externalId: authenticatedCustomerId,
  codexVersion: '0.180.0',
  agentName: 'My coding assistant',
  maySendSubject: subject => customerPrivacyPolicy.allows(subject),
  sendResponse: reply => connection.enqueue(reply),
  requestTurnInterrupt: (threadId, turnId) => {
    connection.enqueueRequest('turn/interrupt', { threadId, turnId })
  },
  onEvent: event => audit.write(event),
})

approvals.registerThread(threadStartOrResumeResult)

function onServerMessage(message: unknown) {
  const dispatch = approvals.handle(message)
  if (dispatch.kind === 'unhandled') nativeReviewOrRefuse(message)
  if (dispatch.kind === 'invalid') closeConnection()
}

const { cleanupFailures } = await approvals.dispose()
```

`handle` returns synchronously. Keep reading server messages while a person answers. `claimed` means this handler owns the reply; never open another answer surface for it. `unhandled` delegates the first delivery to native review; later copies of that RPC are suppressed as `claimed` so the host opens only one answer surface. `observed` is a notification. Route host RPC responses separately. `sendResponse` must synchronously accept a frame into a bounded FIFO without calling back into the handler; enqueue failure must throw. An asynchronous writer failure must close the connection and dispose the handler. An interrupt must enter the same queue before the question error response. Close on `reply_failed` or `capacity_exceeded` events.

Register the effective **result**, not the parameters you requested. Only `on-request`/`untrusted`, reviewer `user`, and `readOnly`/`workspaceWrite` sandboxes qualify. Do not change permissions in `turn/start`. Settings updates unregister the thread; obtain a fresh idle start/resume result before re-registering. Call `invalidateTurn` before stopping or replacing work; invalidation after acceptance enqueue requests interruption and reports an unknown execution outcome.

## Supported subjects

- If the agent is stopped in Pushary, before or while the question is open, an approval gets `cancel` and a question gets an error that says so.
- Full command, working directory and reason. Only one-request `accept`, `decline` or `cancel` is emitted. Known optional exec-policy suggestions do not grant a standing rule. Network, remote environments, stdin, additional permissions and unknown decision options require native handling.
- Complete file patches cached from `item/started` and `item/fileChange/patchUpdated`. A changed patch invalidates an outstanding approval. Missing or ambiguous patches and `grantRoot` are refused. Every path, operation, rename and diff is presented; nothing is truncated.
- Optional `experimentalQuestions: true` accepts a bounded protocol subset: 1 to 3 blocking, nonsecret questions with `isOther:false`. **The built-in question tool in Codex 0.160.1, 0.167.0, 0.171.0, 0.174.0, 0.177.1, 0.179.0 and 0.180.0 always sets `isOther:true`, so its questions need native UI.** The included headless host interrupts them. Synthetic protocol tests cover the smaller subset; they are not evidence of native phone-question support.

MCP elicitation, permissions, dynamic tools, account/auth callbacks and legacy v1 approvals remain host responsibilities. The [example host](examples/stdio-host.mjs) has explicit fail-closed fallbacks.

## Lifecycle and privacy

The default decision deadline is 300 seconds, configurable from 60 to 600 seconds. It includes create, polling and every question in a batch. Creates use frozen idempotency keys, `wait:false`, and `requireReachable:true`. The key binds the tenant, customer, random connection generation, thread, turn, item, typed RPC ID, callback ID, exact subject and question ordinal. Pending polls are not denials. API errors and malformed answers never grant permission.

`maySendSubject` is mandatory and runs before transmission. It receives a copy of the full subject; false or a thrown error leaves the request for native review. Commands and patches can contain secrets. Invisible characters are escaped visibly. Presentations exceeding 8,000 UTF-16 question units or 2,000 context units require native review. Avoid storing raw subjects in your audit log; adapter events contain IDs, digests and reason codes, not command/diff text.

Limits per connection: 8 pending requests, 32 registered threads, 128 cached patches/4 MiB, 4,096 combined request, turn and completed-item records. Overflow disposes the connection instead of evicting approval identity. Notification callbacks must be fast; thrown callback errors are logged without exception content.

An owned request moves from pending to accepted or closed exactly once. The transition is committed before abort, interruption, or delivery callbacks. Item/turn completion is tracked separately from the reply outcome; cleanup never reopens a request. Deadline refusals use the same transition as other refusals and recheck the context after callbacks.

Disposal immediately fences replies, aborts requests and attempts withdrawal of known pending decision IDs for at most five seconds. It is idempotent. A late create is withdrawn only while the cleanup budget remains. An unobservable create outcome or abrupt termination can leave a prompt until its TTL; this is reported explicitly. A late answer can never be reused by a new handler generation.

This package supports live sessions only. It does not provide restart recovery, webhook-driven replay, durable ownership, or exactly-once execution. Enqueueing `accept` is not proof of execution: record the later Codex item outcome separately.

## Develop and mirror

In the monorepo:

```sh
bun install --frozen-lockfile
bun run --cwd packages/server build
bun run --cwd packages/codex-app-server typecheck
bun run --cwd packages/codex-app-server test
node scripts/ci/check-package-artifact.mjs codex-app-server
```

The conformance suite launches the pinned binary with isolated temporary HOME/CODEX_HOME and a loopback mock Responses/Partner service. It uses no personal login, real model credentials or physical phone. Tests verify actual filesystem effects before and after command/file decisions. They need permission to bind localhost and run the child process.

`packages/codex-app-server` is the source of truth. `scripts/lib/mirrors.mjs` maps it to `Pushary/pushary-codex-app-server`, with managed standalone CI/lockfile and release tags, like the other adapters. Never copy private monorepo dependencies into the mirror.

SDK 2.3.0 is published and the standalone lock resolves its registry artifact. Physical-phone certification and recipient-isolation checks are recorded in [COMPATIBILITY.md](COMPATIBILITY.md). The provisioned public mirror follows this package, and the shared npm release workflow publishes version bumps. Scheduled protocol drift compares latest generated schemas with the certified fixtures; it never widens the runtime version automatically.

## Links

- [Human in the loop for AI agents](https://pushary.com/human-in-the-loop?utm_source=github&utm_medium=oss-adapter&utm_campaign=pushary-codex-app-server&utm_content=readme), with one page per framework.
- [Partner plan](https://pushary.com/partners?utm_source=github&utm_medium=oss-adapter&utm_campaign=pushary-codex-app-server&utm_content=readme), from $99 a month. All plans are on the [pricing page](https://pushary.com/pricing?utm_source=github&utm_medium=oss-adapter&utm_campaign=pushary-codex-app-server&utm_content=readme).
- [Browser demo](https://pushary.com/try?utm_source=github&utm_medium=oss-adapter&utm_campaign=pushary-codex-app-server&utm_content=readme) of one approval.
- Other adapters: [Claude Agent SDK](https://github.com/Pushary/pushary-claude-agent-sdk), [OpenAI Agents SDK](https://github.com/Pushary/pushary-openai-agents), and the [server SDK](https://github.com/Pushary/pushary-server) this package is built on.
