# Changelog

## 0.9.1

TypeScript projects that compile to CommonJS now get this package's CommonJS types. Before, `tsc` with `moduleResolution` `node16` or `nodenext` stopped with error TS1479. Use it with `@pushary/server` 2.30.2 or later. No code changes.

## 0.9.0

Certified for Codex 0.180.0 as well as 0.160.1, 0.167.0, 0.171.0, 0.174.0, 0.177.1 and
0.179.0; `codexVersion` accepts any of the seven. Codex 0.180.0 changes one of the
eleven certified schemas, the thread start response, and only in fields the adapter
does not read. The 8 real-binary scenarios and 7 host lifecycle checks pass against the
0.180.0 binary.

## 0.8.0

Certified for Codex 0.179.0 as well as 0.160.1, 0.167.0, 0.171.0, 0.174.0 and 0.177.1;
`codexVersion` accepts any of the six. Codex 0.179.0 changes two of the eleven
certified schemas. A command approval that Codex retries outside the sandbox keeps
its `itemId` and gets its own `approvalId`; the adapter already asks it as a new
question, and a test now proves it. The thread start response gains an optional
`isolatedDynamicTools` and a new spend limit error value, which the adapter does not
read. The 8 real-binary scenarios and 7 host lifecycle checks pass against the 0.179.0
binary.

## 0.7.1

README: if your customer misses the push, Pushary can call them and take a spoken yes or no, with the call minutes each Partner tier includes. The package description says so too. No code changes.

## 0.7.0

Certified for Codex 0.177.1 as well as 0.160.1, 0.167.0, 0.171.0 and 0.174.0;
`codexVersion` accepts any of the five. Codex 0.177.1 changes one of the eleven
certified schemas, and no change reaches what the adapter reads or sends. Turns gain
an optional `clientTurnId`, an image generation input path becomes a plain string that
may not be absolute, and the reviewer description says eligible sessions default to
`auto_review`. The adapter reads no image paths, and it already claims only threads
whose start response reports the `user` reviewer. The 8 real-binary scenarios and 7
host lifecycle checks pass against the 0.177.1 binary.

## 0.6.0

`fallback` option: also ask a backup person (one end user or a team role or member) if the end user has not answered after `afterSeconds`. Whoever answers first decides. Off unless set; a rule's fallback still applies without it. Requires @pushary/server 2.19.0.

## 0.5.0

Certified for Codex 0.174.0 as well as 0.160.1, 0.167.0 and 0.171.0; `codexVersion`
accepts any of the four. Codex 0.174.0 changes two of the eleven certified schemas,
and neither change reaches what the adapter reads or sends. Threads gain an optional
`daybreakProgramPropagationEnrolled`, moderated answers gain optional
`promptWellbeingResults`, image items gain optional `imageMetadata`, error info gains
three spend limit values, and a dynamic tool reply may now also carry structured
content or an error message. The adapter never sends a dynamic tool reply. The 8
real-binary scenarios and 7 host lifecycle checks pass against the 0.174.0 binary.

## 0.4.0

An agent stopped in Pushary is told it was stopped. Nothing is approved. `stopped` is a new status: an exhaustive switch on it needs one more case.

## 0.3.0

Certified for Codex 0.171.0 as well as 0.160.1 and 0.167.0; `codexVersion` accepts any
of the three. Codex 0.171.0 changes only the thread start response: threads gain an
optional `attachedToThreadId`, and the final answer item gains an optional
`moderation`. The adapter keys approvals on each request's own thread and claims only
threads the host registered, so a request from an attached thread goes to Codex's own
review; a blocked answer still ends its turn, which abandons any approval left in it.
The 8 real-binary scenarios and 7 host lifecycle checks pass against the 0.171.0
binary.

## 0.2.1

README: what you get after you sign in, plans, and links to the integration's pages. No code changes.

## 0.2.0

Certified for Codex 0.167.0 as well as 0.160.1; `codexVersion` accepts either, and
`CERTIFIED_CODEX_VERSIONS` lists them. Codex 0.167.0 adds a `humanCommand` approval
kind for managed checkpoints, which Codex sends only to hosts that declare the
`requiredHumanApproval` capability; the adapter leaves it to Codex's own review, as it
does any kind it doesn't know. The thread start response changed only in turn and item
definitions the adapter doesn't read. The 8 real-binary scenarios and 7 host lifecycle
checks pass against the 0.167.0 binary.

## 0.1.0

Experimental Partner approval adapter for live Codex app-server 0.160.1 sessions.
Supports single-request command and complete file-patch approvals, with bounded
deadlines, cancellation, privacy filtering, and native fallback for unsupported
requests. Includes a stdio host, isolated real-binary conformance tests, generated
protocol fixtures, and standalone mirror CI. Certified against the production Partner service with an enrolled physical phone
for command approval, denial and expiry, full patch approval and recipient-bound
key enforcement. Patch line breaks remain visibly escaped in this release.
