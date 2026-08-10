# Deep evidence — Desktop history hydration and viewport restoration

Status: evidence pass 2026-08-09 against the frozen corpus plus current issue state.

## Executive decision

Long-thread viewport failures split into several boundaries: reopening at an obsolete message, successful pagination that is not rendered, live scrolling that jumps position, Remote Control gap recovery, and stale completed-vs-streaming state.

Do not merge all of them under “scroll position”.

## Family A — reopen restores an old message / wrong viewport anchor

Canonical candidate: **#35431**.

Evidence in #35431:

- Windows Desktop 26.721.4979.0;
- long local thread, roughly 175 turns;
- reopening directly from the sidebar consistently restores the same old message instead of latest content;
- `thread/read` and `thread/resume` succeed;
- latest backend turn is completed while renderer state says `markedStreaming=true`;
- many `thread/turns/list` calls follow resume;
- manually jumping to bottom or sending newer messages does not update the persisted reopening position.

This is a concrete renderer resume/viewport-anchor boundary rather than storage loss.

### #36828 — same root family, stronger pagination detail

#36828 reproduces on macOS with a roughly 55 MB / 27,101-record thread:

- `thread/read` succeeds;
- `thread/resume` succeeds;
- all 14/14 requested `thread/turns/list` pages succeed;
- latest turn is completed while renderer state says `markedStreaming=true`;
- renderer logs dense `ResizeObserver` errors;
- the UI intermittently exposes only an early section, while reopening again can restore the latest content without changing storage.

Decision: **DUPLICATE_REVIEW -> #35431**, not automatic closure. The viewport/hydration boundary is extremely similar across platforms, but the exact renderer state fix has not been proven identical.

## Same-author duplicate submission burst — #37286 through #37292

One author (`CaliCatSvc`) submitted seven byte-for-byte identical title/body reports between 15:09:32Z and 15:11:45Z on 2026-08-06.

Historical copies **#37286 #37287 #37288 #37289** were already closed with `state_reason=duplicate`; the first duplicate bot response on #37286 suggested #36828.

The frozen-open copies are:

`#37290 #37291 #37292`

Decision:

- **#37290 — DUPLICATE_REVIEW -> #35431** for the engineering root. Its generic body matches the reopen-at-wrong-position symptom but lacks #35431/#36828 diagnostics.
- **#37291/#37292 — STRONG_DUPLICATE_CANDIDATE -> #37290** because author, title and body are identical and creation times differ by only seconds.

This separates submission-level duplication from root-cause duplication.

## Family B — older paginated history exists but is unreachable

**#31995** reports the opposite history direction: only recent turns remain visible after update, while all rollout files exist and many `thread/turns/list` responses succeed. It also records repeated renderer `ResizeObserver` failures.

This is clearly the same broad hydration/virtualization epic, but not the same viewport-anchor invariant as #35431.

Decision: **SAME_EPIC**, no duplicate closure.

## Family C — live scrolling jumps to top

**#17193** predates the later resume/hydration reports and reproduces while actively scrolling downward toward latest output. The viewport can jump back to the top.

Decision: **SAME_EPIC / KEEP SEPARATE**. The trigger is live virtualized scrolling, not reopen/resume restoration.

## Family D — Remote Control sequence-gap recovery

**#35727** shows canonical host history completing successfully while a remote viewer remains permanently partial after sequence gaps/pong timeouts. Later output deltas reference missing turn/item state and are dropped.

Decision: **KEEP_SEPARATE**. This is remote stream reconciliation after a sequence gap, not local sidebar reopen anchoring.

## Family E — stale streaming marker on completed task

**#35605** shows `latestTurnStatus=completed` with `markedStreaming=true` and a persistent Stop button after restart, but does not require missing transcript pages or a wrong scroll anchor.

This state mismatch is useful cross-evidence for #35431/#36828, but its fix boundary is active-turn UI state.

Decision: **KEEP_SEPARATE / SAME_EPIC**.

## Acceptance

For the reopen/viewport family:

1. `thread/read`/`thread/resume` plus paginated history merge into one canonical ordered transcript.
2. Reopening a completed thread lands at latest content or a deliberately persisted last-viewed anchor.
3. A completed latest turn cannot restore `markedStreaming=true`.
4. Loading older pages does not replace or hide the current tail.
5. Virtualized-list measurements/ResizeObserver activity cannot permanently strand the viewport.
6. A visible “jump to latest” remains functional after pagination.
7. Tests cover long legacy and paginated threads on Windows/macOS.

For adjacent families, test live-scroll prepend anchoring and Remote Control sequence-gap reconciliation separately.

## Maintainer action summary

1. Use **#35431** as the reopen/wrong-anchor canonical candidate.
2. Review **#36828 -> #35431** as duplicate-review after confirming the renderer state/fix boundary.
3. Review **#37290 -> #35431** at root level; close **#37291/#37292 -> #37290** as submission duplicates after maintainer review.
4. Keep **#31995/#17193** at SAME_EPIC rather than duplicate-closing different hydration/scroll invariants.
5. Keep **#35727** in Remote Control reconciliation and **#35605** in stale active-turn state.
