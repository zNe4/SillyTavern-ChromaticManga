# Research summary

**Scope:** preliminary manga analysis experiments from the separate MangaArchivist workspace. This is a historical summary of observed results, not a fresh provider capability claim. All accuracy tests used non-explicit reference pages. Raw images, responses and evidence remain private.

## Benchmark utility

B01-R5: standard-library Python CLI, ZIP/JPEG reading, numeric page selection, exact serialized request sizing, custom prompts and sanitized evidence. 80 offline tests reported passing; the final incremental changes were reviewed from implementation reports, not independently rerun. Interrupted requests may have been billed; no automatic retry. The utility is not a runtime dependency of ChromaticManga.

NanoGPT's documented endpoint used in successful later tests: `https://api.nano-gpt.com/api/v1`. The earlier `https://nano-gpt.com/api/v1` endpoint rejected seven- and eight-page requests with HTTP 413, while six pages (3,911,242 bytes) succeeded. The same eight-page request (5,297,522 bytes) succeeded at the newer endpoint. The precise limit is unknown; eight pages is a tested configuration, not a universal maximum. A 64 MiB benchmark-side guard was not a provider limit.

## Representative successful requests

| Test | Model | Pages | Visible output tokens | Seconds | Reported USD |
| --- | --- | ---: | ---: | ---: | ---: |
| T01 | Qwen | 1 | 493 | 32.23 | 0.001094 |
| T02 | Qwen | 4 | 1,311 | 53.50 | 0.003118 |
| T02-R1 | Qwen | 4 | 2,514 | 81.84 | 0.003347 |
| T03-A | Qwen | 6 | 2,896 | 130.22 | 0.007530 |
| T04 | Qwen | 1 | 548 | 26.58 | 0.001009 |
| T05 | Qwen | 8 | 3,761 | 151.63 | 0.006813 |
| T08 | Gemini | 8 | 2,400 | 24.52 | 0.015791 |
| T10 | Qwen | 8 | 3,293 | 177.77 | 0.009072 |

Qwen is `qwen/qwen3.8-flash`; Gemini is `google/gemini-3.8-flash`. IDs and rates are historical observations and may change. Qwen is the provisional model; Gemini was faster but less detailed, more expensive and not consistently more accurate in this comparison.

The preferred extraction baseline is the private workspace's `prompt-r1.txt`. R1 explicitly requests Japanese manga reading order, per-page dialogue and observations, uncertainties and consistent detail. R2 added stronger continuity and normalization instructions but regressed in the owner's assessment. Keep prompt versions separate and evaluate them in the intended chat workflow before selecting a final card.

## Accuracy findings

Persistent issues included speaker attribution (especially off-panel dialogue), reading order, object recognition and continuity, and unsupported emotional interpretations. Larger batches did not reliably resolve errors. The overall narrative was often useful despite local inaccuracies. Ambiguous visual details are not established errors. Accuracy judgments were primarily owner observations, not a comprehensive independently annotated reference dataset.

## Verification experiments

| Test | Completion allowance | Reasoning tokens | Visible tokens | Outcome | USD |
| --- | ---: | ---: | ---: | --- | ---: |
| T09 | 16,384 | 16,383 | 0 | Truncated | 0.011031 |
| T09-R1 | 16,384 | 16,168 | 213 | Truncated | 0.010992 |
| T09-R2 | 32,768 | 23,365 | 473 | Completed | 0.014497 |

The completed focused verification produced five proposed corrections, some useful but others unverified; it missed known errors. Repeated visual verification is not a default feature. Human-guided correction is the preferred workflow. Text-only reconciliation remains untested and is not required for the initial release.

Total reported benchmark charges: approximately $0.08429, excluding possible unreported charges from interrupted requests. These runs are not a controlled statistical estimate of future quality, speed or costs.

## Design implications

Preserve image detail; use adjustable batches; keep corrections in accepted narrative records; distinguish model reports from confirmed information; detect incomplete/empty responses; avoid automatic retry of ambiguous requests. Test the actual SillyTavern conversation and its context composition before assuming standalone benchmark behavior transfers.
