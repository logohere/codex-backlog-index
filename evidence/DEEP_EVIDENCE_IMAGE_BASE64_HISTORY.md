# Deep evidence — image/base64/history families

Status: evidence pass updated 2026-08-09 UTC against the frozen 11,813-issue corpus plus current `openai/codex` issue/PR/source state.

## Executive decision

The frozen corpus contains **76** open issue rows whose serialized title/body contains `base64`. They are not one family.

The root-cause-bearing subset resolves into at least these independent engineering boundaries:

1. empty image payload admission and replay poisoning;
2. malformed base64 caused by Codex output/framing corruption;
3. valid historical images replayed into later model requests;
4. valid image bytes re-persisted in every compaction checkpoint;
5. post-compaction context floors caused by retained images being effectively free in a text-only retention budget;
6. full-history subagent fork amplification;
7. SSH/app-server message-size transport limits;
8. native image-generation/tool-event payload persistence;
9. thread-load / eager-deserialization memory amplification.

Do not merge empty, malformed, valid-but-oversized, compaction-retained, fork-copied, or transport-size failures solely because all contain base64 image data.

## Family A — empty base64 image admitted, persisted, and replayed

Canonical: **#16605**.

Why canonical:
- the persisted bad shape is explicit: `data:image/png;base64,` with zero payload bytes;
- controlled reports include clipboard image input, iPhone/HEIC, and spreadsheet-row paste being interpreted as an image-like attachment;
- after the empty image is admitted, later text-only turns replay the historical invalid image and the thread remains poisoned;
- this separates the upstream producer/attachment bug from the downstream persistence/replay failure.

High-confidence duplicate candidates:
- **#22886 -> #16605**: same empty `data:image/...;base64,` failure, no evidence of a different producer or fix.
- **#23558 -> #16605**: unsupported file upload is serialized as the same empty PNG data URL; subsequent text-only turns remain unusable. The product surface adds an attachment-validation trigger, but the poison/recovery fix is the same.

Broader related thread:
- **#18629** contains a Box/plugin example where a tool returned `{type:"image", data:""}` and Codex serialized an empty data URL. That comment belongs to Family A, but #18629 as a whole is broader and must not be closed into #16605.

Fix status: **OPEN / no verified merged fix**.

Evidence:
- PR #23494 (`Prevent invalid images from poisoning resumed threads`) was closed unmerged.
- PR #24169 (`reject empty base64 image inputs`) was closed unmerged.
- PR #24376 (`reject empty base64 image inputs`) was also closed unmerged; it explicitly listed #22886/#23558 and proposed rejection, tool-output normalization, and backend error recovery.
- PR #24471 (`Harden rollout JSONL writes`) was closed unmerged.
- current `main` contains generic `InvalidImageRequest` handling for the server phrase `The image data you provided does not represent a valid image`, but searches did not find the closed PR's explicit empty-base64 admission guards or its `IMAGE_INVALID_BASE64` mapping.

Acceptance:
1. Reject unsupported/empty user attachment image payloads before thread history insertion.
2. Convert empty MCP/dynamic-tool image outputs to bounded text/error items before serialization.
3. On resume/replay, sanitize historical empty image data URLs without losing the rest of the thread.
4. Error identifies the actual historical attachment/tool result rather than blaming a later text-only message.
5. Clipboard/file-type detection does not silently manufacture an empty PNG payload.

## Family B — Codex framing text corrupts otherwise image-like base64

Canonical: **#24582**.

Evidence:
- rollout evidence found Codex formatter/truncation text such as `Total output lines: 1` and token-truncation markers inside the base64 field;
- once persisted, the malformed payload is replayed and poisons later calls;
- this is not the empty-payload root and not valid-image size amplification.

Fix status: **unverified**.

The reporter did not have a deterministic minimal producer reproduction and later observed no recurrence for a short period on a newer build. Adjacent formatter/history PRs changed code-mode output shape, but no merged PR was found that proves the base64-framing corruption itself was fixed. Keep open or current-repro; do not close from absence of recurrence.

Acceptance:
- image bytes/data URLs must never pass through line-count/token-output framing;
- framing/truncation metadata must be represented outside the media payload;
- resumed history validates/canonicalizes an image before sending it and replaces a corrupt historical item with a recoverable marker.

## Family C — valid historical images replayed in later model requests

Canonical: **#28316**.

Why canonical:
- demonstrates historical `input_image`/tool image data URLs being sent again in later `/v1/responses` requests;
- measured request can reach multi-megabyte size / millions of prompt tokens;
- later comments reproduce provider context/authorization failures on resumed image history;
- source analysis shows image-bearing response items can persist into request history while generic tool-output text truncation does not remove `InputImage` content.

High-confidence duplicate-review candidate:
- **#35732 -> #28316**: explicitly reports the same later-turn re-upload behavior across Desktop and VS Code, with no distinct lower-level root.

Same family / preserve independent acceptance evidence:
- **#30441**: unbounded historical image replay eventually hits HTTP 413. Likely same retention root, but its acceptance criteria need a cumulative retained-image byte budget rather than only a per-image cap.
- **#18629**: broad valid-inline-image history report plus embedded empty-payload and compaction subcases. Treat as umbrella/SAME_EPIC, not simple duplicate.

Important anti-duplicate:
- **#32287** proves the persisted image it inspected is valid PNG/base64, yet a post-compaction request is rejected as invalid base64 after cumulative retained image bytes grow. All individual images are below 1 MiB. This points to a cumulative request/validator/history-budget boundary and should not be closed as malformed base64.

Fix shape:
- historical media should be referenced/externalized or dropped/summarized when no longer needed;
- request construction must enforce a cumulative media byte/token budget;
- oversized historical media must degrade before the request is sent, not poison the thread after a server 400/413.

## Family D — compaction checkpoints repeatedly persist full image payloads

Canonical: **#23257**.

Why canonical:
- cross-platform, multi-version evidence;
- one 11.36 GiB rollout had 287 `compacted` records totaling ~10.68 GiB;
- 43 unique image payloads totaling ~51.3 MiB were copied 9,173 times across compaction snapshots, approximately 213x amplification;
- a validated local proof-of-fix removes raw media from the replacement history after successful compaction while preserving usable resumed history;
- newer July reports reproduce the same structure, so this is not historical-only.

High-confidence duplicate candidates to #23257:
- **#29812**: WSL/VS Code OOM report whose measured dominant mechanism is repeated `compacted.replacement_history` snapshots embedding inline images. Preserve OOM acceptance, but root/fix are the same.
- **#33735**: measured Windows session growth dominated by inline images repeated inside compaction replacement histories; same root and durable fix.
- **#37346**: current 0.146.1 report of huge dormant rollouts with hundreds of compactions and tens of thousands of repeated image occurrences; same persistence root.

Same root plus a second independent failure — do not close wholesale:
- **#31040** explicitly identifies #23257's compaction-image snowball, but also proves eager rollout/state-DB ingestion can multiply a large file into 10–20 GB RSS. Split persistence fix from loader-memory fix.
- **#34863** proves the same image-compaction persistence at 10+ GiB and 27 GB app-server footprint, but also contains non-image replacement-chain and eager-load evidence. SAME_EPIC/multi-root, not a simple duplicate.
- **#35458** combines compaction image persistence with full-history subagent fork multiplication and separate image-generation event persistence. Split.
- **#35470** combines repeated compaction copies with subagent duplication. Split or keep as umbrella evidence; do not close until fork behavior is independently covered.
- **#24948** is a broad rollout-growth umbrella that includes raw tool outputs and non-image compaction snapshots. Its current comments corroborate #23257 but it cannot serve as an exact image-only duplicate canonical.

Historical closure warning:
- **#24388** was closed 2026-06-29 after a maintainer explained that compaction orchestration had moved to the normal Responses path.
- That closure is **not fix evidence for retained images**: an August 3 current-`main` reproduction in the closed thread reports Remote Compaction V2 still retaining `InputImage` across repeated compactions, with a focused local regression patch.
- Do not cite #24388's closed state to close #23257-family issues.

Current-source status:
- the August 5+ reproduction remains current; no image-retention change has touched `codex-rs/core/src/compact_remote_v2.rs` since then. The only later commit observed on that path is unrelated response-stream network retry work (#37485).
- keep #23257 family OPEN.

Acceptance:
1. A successfully compacted replacement history does not carry historical raw image/audio/binary data indefinitely.
2. N repeated compactions over unchanged media do not create O(N) copies of the same binary payload in JSONL.
3. Current-window media remains available long enough for the compactor/model to use it, then transitions to bounded reference/marker form.
4. Existing oversized rollouts have a supported repair/vacuum/migration path.
5. Regression measures unique-media bytes versus persisted-media bytes across repeated compaction.

## Family E — retained images create a high post-compaction context floor

Canonical: **#33493**.

Root:
- retained `InputImage` content survives compaction while text-only retention accounting can effectively charge it zero/near-zero budget;
- post-compaction context therefore remains near the automatic-compaction threshold;
- the thread repeatedly recompacts with very little usable headroom and image/media history grows across cycles.

High-confidence duplicate candidate:
- **#36446 -> #33493**: same zero-cost retained-image / high context-floor mechanism on 0.146, with 242 compactions and ~50 MB retained image data in the latest history.

Do not merge this automatically with #23257:
- #23257's primary invariant is append-only **disk persistence** of repeated snapshots;
- #33493's primary invariant is **active model-context floor / repeated auto-compaction** after each replacement.
- a shared media-dehydration primitive can fix both, but acceptance and failure boundaries differ.

## Family F — full-history subagent forks multiply already-heavy parent history

Canonical: **#34268**.

Why canonical:
- source and rollout evidence isolate Multi-Agent V2 full-history child creation;
- omitted `fork_turns` defaults to full-history behavior in the affected path;
- legacy parent rollouts can be loaded with stored history and physically reserialized into each child;
- child files can approach the parent size before doing meaningful child work;
- August 1 Windows reproduction on 0.146 alpha reports ~893 GiB sessions, with ~823 GiB in child rollouts under one parent.

Distinct related subcase: **#33235**.
- current-source analysis in that issue shows V2 FullHistory specifically retains user/system/developer `Message` items including `InputImage`, while tool-output images and `ImageGenerationCall` can be filtered out.
- its cleanest product/code fix is safer fork defaults / bounded `fork_turns` plus stripping media from the Message keep path.
- #34268 additionally addresses persisted legacy compaction snapshots/history materialization. SAME_EPIC, not guaranteed exact duplicate.

Mixed reports:
- #35458/#35470 combine Family D compaction growth with Family F fork multiplication.

Acceptance:
1. Default subagent creation does not serialize an unbounded copy of the parent's append-only rollout.
2. Child history inherits a bounded semantic projection/checkpoint, not superseded compaction snapshots.
3. Raw historical media is not inherited by default unless explicitly required.
4. Parent/child persistence uses immutable/shared prefix references or another bounded representation rather than N physical copies.
5. Pre-spawn telemetry/guard reports inherited item/media bytes.

## Family G — SSH/app-server WebSocket message-size boundary

Canonical: **#36518**.

Root:
- Desktop has already transferred images to the SSH host but still serializes inline base64 into `turn/start`;
- combined request exceeds the app-server WebSocket acceptor's 16 MiB message limit;
- transport closes with code 1006/broken pipe and the UI reports generic app-server unavailability;
- controlled stock-app-server test reproduces `Message too long: ... > 16777216`.

Related **#36851** is a strong duplicate-review candidate but not yet exact:
- same SSH image-first-turn 1006/broken-pipe signature;
- text-only works and parity testing rules out simple version skew;
- the production failed frame size was not captured, so the exact 16 MiB boundary remains inferred rather than measured.

Do not merge Family G with history/compaction base64 issues. The fix is remote attachment transport/reference/chunking and size-limit UX, not historical media retention.

## Family H — other image-bearing rollout records remain independently large

Do not assume fixing `compacted.replacement_history` eliminates all image storage growth.

Evidence in #33735/#35458 and related reports shows large bytes can also live in:
- `event_msg/image_generation_end.payload.result`;
- custom/dynamic tool output image URLs;
- function-call output image content;
- generated-image result records copied into descendants.

This is a storage-format/artifact-reference SAME_EPIC. Any structural blob/reference design must cover all image-bearing record shapes, not only `Compacted`.

## Family I — large rollout ingestion / rendering memory amplification

Keep loader-memory failures separate from persistence growth even when the giant rollout was created by Family D.

Examples:
- #31040: root-cause work identifies eager rollout loading/backfill and shows a source-built streaming/backfill patch reducing peak memory independently of image checkpoint redaction.
- #34863: 10.2 GiB rollout with ~27 GB process footprint; later reports show 20+ GB allocation merely opening huge rollouts and non-image replacement-chain cases.
- #22004: V8/JS giant-string limit is a separate consumer failure.
- #24676/#22603-class reports: opening/rendering image-heavy history can hang even after the file already exists.
- Post-snapshot **#37694** adds a current image-generation-heavy restore case: about 4.74 GiB across four transcripts, about 2,797 `image_generation_end` records, `codex.exe` above 16 GB private memory during restoration, and a later code-mode-host crash. Treat it as loader-memory/storage evidence, not proof that the downstream crash shares one root with renderer OOM.

Fix both producer and consumer: bounded persistence prevents new giant files; loaders must still reject/quarantine/stream legacy oversized rollouts safely.

## Family J — oversized rollout migration silently drops valid records

Canonical: **#37673** (post-snapshot).

Root: the current `migrate-rollouts --apply` reader enforces a 16 MiB per-record bound by consuming an oversized valid record through its newline and returning no record to canonicalization. Migration can continue and report `migrated` without a skipped-record warning. Real audited examples include inline-image tool outputs and `compacted.replacement_history`.

Current-main source verification: `MAX_ROLLOUT_LINE_BYTES = 16 * 1024 * 1024`; oversized records are drained through newline and returned as `RolloutRecord { line: None, ... }`; canonicalization skips `None`; dry-run returns `Eligible` without scanning all records; and successful apply maps to `Migrated` with no message. PR #37191 and PR #37348 are merged history for this code path, not fix proof.

This is a migration-integrity failure, not an image-retention or loader-memory duplicate. It matters because #23257 acceptance requires a supported repair/migration path for existing giant rollouts; #37673 shows the current migration path cannot yet be assumed lossless.

Acceptance:

1. Dry-run scans the same record stream as apply and reports every record that cannot be preserved.
2. Apply never replaces the source with a partial rollout under an unqualified success status.
3. Oversized valid records are preserved, externalized, or cause an explicit fail-closed outcome.
4. Skipped/rewritten records expose count, byte size, and position plus a recoverable source backup.
5. Resume/readback fidelity is tested for oversized image tool outputs and compacted replacement histories.

## Special case — #22442 historical valid temp-path image later becomes unusable

#22442 is not proven empty-base64 or malformed-base64. The referenced local PNG validates, the thread works for several later turns, then a historical image causes later text-only turns to fail.

Keep it under historical-image replay/recovery until the persisted failing wire item is identified. Do not close it into #16605 merely because #24376 mentioned it as a broader replay variant.

## Maintainer action summary

1. Use **#16605** for empty-base64 poisoning; #22886/#23558 are strong duplicate candidates. No merged empty-base64 guard was verified.
2. Keep **#24582** separate for formatter-corrupted base64.
3. Use **#28316** for valid historical-image replay; #35732 is a strong duplicate-review candidate, while #30441 preserves cumulative-size acceptance and #32287 is evidence against treating all later invalid-base64 failures as malformed payloads.
4. Keep **#23257** open for image payloads copied through compaction replacement history; #29812/#33735/#37346 are strong same-root duplicate candidates. Split loader-memory/fork/storage subroots from mixed #31040/#34863/#35458/#35470/#24948 rather than closing them wholesale.
5. Use **#33493** for the high post-compaction context floor caused by retained images; #36446 is a strong duplicate candidate. Keep this active-context invariant separate from #23257's append-only disk amplification.
6. Use **#34268** for full-history subagent fork multiplication; keep #33235 at SAME_EPIC until the exact inheritance/default-fork fix boundary matches, and split mixed #35458/#35470.
7. Use **#36518** for the SSH/app-server 16 MiB WebSocket message-size boundary; #36851 is a duplicate-review candidate pending a captured failed-frame size. Do not merge this transport failure into history retention.
8. Treat image-bearing event/tool records outside `compacted.replacement_history` as a broader storage-format/artifact-reference workstream, and keep giant-rollout loader/render memory as a separate consumer boundary even when #23257 created the file.
9. Keep **#22442** under historical-image replay/recovery until the persisted failing wire item is identified; do not infer empty or malformed base64 from the later thread failure.
10. Never dedupe on the presence of base64 alone; distinguish empty, malformed, valid-but-retained, compaction-copied, fork-copied, transport-oversized, and loader-memory roots.
11. Treat **#37673** as a separate migration-integrity canonical and a blocker on bulk repair recommendations for oversized legacy rollouts.
12. Use **#37694** as current evidence that image-generation event records and restore-time materialization remain active producer/consumer risks; keep its app-server/code-mode-host signature separate from renderer-OOM reports.
