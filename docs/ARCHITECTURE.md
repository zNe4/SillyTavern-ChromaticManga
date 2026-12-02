# Architecture

**Status:** working direction; implementation contracts pending integration research.

## Goal and workflow

ChromaticManga is a guided reading mode, not an autonomous cataloging pipeline. The ordinary SillyTavern chat is the workspace and the user controls the pace and acceptance of analysis.

1. Open a new chat using the dedicated character card. Start the mode from the extensions menu and select a ZIP/CBZ.
2. Activate a configured reading profile and select a preferred maximum pages per batch. Display archive identity, total pages, progress and the next proposed range.
3. Submit the next batch of original pages through native generation. Respect the configured request-byte and context budgets; allow smaller batches.
4. Review the response and exchange ordinary messages, corrections or questions. Optionally request a complete consolidated batch record.
5. Explicitly accept a complete text record. Preserve the original discussion and images, but exclude temporary turns and old image attachments from subsequent model context. Advance only after successful acceptance.
6. Repeat until finished. Generate a final report as an ordinary copyable assistant message, refine it if needed, and exit the mode with previous settings restored as far as the supported mechanism allows.

Mobile browsers are a first-class target. The usual workflow must require no terminal or copying of intermediate prompts between apps.

## Responsibilities

| Component | Responsibility |
| --- | --- |
| Character card | Stable analysis instructions, evidence vs inference, uncertainty, response format. |
| Native ST | Chat, provider configuration, model selection, generation, normal message editing and copy UI. |
| Extension | Archive import, page ordering, batching, progress, session control, acceptance and finalization. |
| Saved ST profiles/presets | Model and sampling settings, where supported. |

Prefer native capabilities. A client-only extension is the initial hypothesis, not a constraint that overrides cross-device persistence or correctness. Add a server plugin only if a verified limitation justifies it.

## Session model

One manga per chat. Proposed state is small and chat-scoped: archive fingerprint and ordered page manifest (or references), total pages, next page, active batch, accepted record references, session phase and profile-restoration information. Global defaults belong in extension settings. Store accepted records as text in chat. Persist only metadata necessary to resume; never store credentials in session metadata.

Conceptual phases: inactive → ready → reviewing → ready (next batch) → finalizing → finished. Failed/interrupted requests do not advance progress; the user decides whether to retry. An accepted record must cover the selected batch and incorporate relevant corrections. A mere acknowledgement is not a complete record. No implicit acceptance or automatic retry. Preserve previously accepted ranges when an attempt fails.

Acceptance must not permanently delete discussion. Retain source messages and isolate the accepted text-only record; verify that subsequent requests exclude discarded context and old images. A correction to an accepted record must be deliberate and traceable; the precise editing/reopening mechanism is pending research.

## Context and batching

Include the dedicated instructions, accepted narrative records, active pages and active discussion. Previous records are useful context, not infallible facts. The user may correct them. Preserve distinctions between reported observations, inferred conclusions and unresolved uncertainties. Never treat model-generated claims as independently verified.

Default maximum batch size: eight pages, adjustable. Use numeric page ordering with explicit validation of unsupported, ambiguous or duplicate entries. Preserve original images where the native media path permits it. Compute page selection from actual sizes and a configured budget; account for Base64, serialization, text context and native media processing. A guessed average size is not an exact request-body limit. Reject a single page that cannot fit rather than silently omit it. If exact accounting is unavailable, document and test a conservative estimate and fail safely.

Initially retain all accepted textual records in model context, subject to context capacity. Warn before context overflow or omission; do not silently drop accepted records. Defer optional consolidation of older records until needed.

## Persistence and settings

Verify archive/media storage across reloads and desktop/mobile access. Browser-local storage alone does not meet the desired cross-device workflow. A reselect-and-verify archive flow is a possible fallback, not an approved substitute for persistence.

Investigate native profile activation and restoration, including unsaved preset changes, manual changes during a session and interrupted exits. Never silently overwrite unrelated settings. State exactly what can be restored before switching. Bind all reading actions to the active chat; switching chats must not apply one book's progress or context to another.

## Non-goals for the first release

Autonomous analysis, automatic visual verification, custom chat UI, vector databases, lorebook generation, multi-agent orchestration, a Python backend, and arbitrary new provider integrations. Targeted verification and older-context consolidation may be added later if usage warrants them.

## Integration questions (open)

- Exact 1.19.0 APIs for multi-image messages, list vs gallery behavior, media storage and outgoing image inclusion.
- ZIP library availability, safe archive parsing, resource bounds, and server-backed media persistence across devices.
- Generation request construction, byte/context accounting, completion/error reporting and cancellation.
- Message hiding and accepted-record persistence; edits, swipes, reloads and chat switches.
- Profile switching and supported restoration semantics.
- Mobile UI placement and native final-message copy behavior.

Resolve these against the installed source and native experiments before writing production code. No specific internal ST API is guaranteed by this document.
