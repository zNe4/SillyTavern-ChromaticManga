# Roadmap

Keep milestones small and deliver a usable mobile workflow before adding optional features. This document is the local handoff and progress record; update it when decisions or acceptance results change.

| Milestone | State | Deliverable and exit condition |
| --- | --- | --- |
| CM-M0 | Complete for initial scope | Separate benchmark research summarized in RESEARCH.md. |
| CM-M1 | Proposed foundation | Owner installs/reviews this documentation and agrees on scope. |
| CM-M2 | Next | Character card and saved completion/connection profile. Manually analyze two sequential batches of non-explicit reference pages, give corrections, accept a complete record and obtain a final summary in ST. |
| CM-M3 | Pending | Source/native integration research answers the open questions in ARCHITECTURE.md; record version, source locations, observed behavior and limitations. Define the minimal implementation contract. |
| CM-M4 | Pending | Client extension for import, bounded batching, normal generation, progress and explicit acceptance. Offline tests plus native smoke test. |
| CM-M5 | Pending | Final report, interruption/resumption and settings restoration. Verify failures never silently advance or discard records. |
| CM-M6 | Pending | Owner completes a full non-explicit test book from a phone, including reload/resume, correction, final copy/export and exit. Verify desktop/mobile continuity and no unexpected old-image resubmission. |

M2 and M3 may overlap when a native experiment answers a source question. Do not implement speculative adapters before verifying the relevant ST behavior.

## Working agreements

- ChatGPT owns architecture, research, prompts, documentation, task decomposition and independent review. Claude is the bounded implementation/testing agent for this mission. Owner runs native/live tests and controls Git publication.
- Local repository: `/home/zzzne4/Desktop/Utils/chromatic-manga`; remote: `https://github.com/zNe4/SillyTavern-ChromaticManga`; target branch `main`. Owner environment: Arch Linux, zsh.
- Coding assignments must identify local files, scope, expected behavior and tests. Do not assume chat history is available to the coding agent. Keep the relevant decisions in local documentation.
- No live paid API calls by implementation agents unless explicitly authorized. Do not automatically retry requests with ambiguous outcomes. Use synthetic or non-explicit fixtures; never publish private manga, raw model responses or credentials.
- Review the actual diff and focused tests before accepting production changes. Distinguish reported tests, independent checks and owner native acceptance. Prefer compact handoffs and avoid elaborate ceremony.
- Preserve user work; no destructive chat cleanup or unrelated settings changes. No silent omissions, false completion or unverified claims of compatibility.

## Immediate next task

After foundation review, prepare the provisional character card and configuration instructions. Run the native two-batch workflow before handing extension implementation to Claude. No code scaffold is needed yet.
