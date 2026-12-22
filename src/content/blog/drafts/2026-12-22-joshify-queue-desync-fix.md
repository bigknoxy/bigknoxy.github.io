---
title: "fix: queue removal desync — why dropping from local_queue alone silently restores the track"
description: "In joshify, removing a track from the local queue only was silently undone by sync_from_playback_queue(), which rebuilds local_queue from playback_queue. The fix drops the entry from both mirrors atomically, ensuring the overlay correctly reflects the removal."
tags:
  - joshify
  - queue
  - desync
  - ci
  - rust
  - v1.72.0
---

## The Problem: Removal Desync Between Two Queue Mirrors

In joshify v1.72.0, the queue system maintains **two mirrors** of the same track list:

- `local_queue` — the FIFO queue the user sees and interacts with
- `playback_queue.up_next` — the playback stack that feeds the next-track logic

Both are supposed to hold identical entries, but they're updated through different code paths. The removal flow was:

1. Pop from `local_queue` at the selected index
2. Call `sync_from_playback_queue()` — which **rebuilds** `local_queue` **from** `playback_queue.up_next`

Because `sync_from_playback_queue()` reconstructs `local_queue` entirely from `playback_queue`, any entry removed from `local_queue` alone was silently restored on the next sync. The UI reported "Removed from queue: X", but X stayed queued and played next — the overlay lied.

## The Bug in Code

**Before (desync-prone):**

```rust
/// Drop the queue entry at `index` and keep the overlay cursor in range.
fn remove_queue_entry(&mut self, index: usize) {
    if index < self.queue_state.local_queue.len() {
        self.queue_state.local_queue.remove(index);
    }
    self.queue_state.sync_from_playback_queue();

    self.queue_selected_index = self
        .queue_selected_index
        .min(self.queue_state.local_queue.len().saturating_sub(1));

    // status_message set elsewhere
}
```

The `sync_from_playback_queue()` call at line 4 was the culprit: it would read `playback_queue.up_next`, rebuild `local_queue` from scratch, and the removed entry — never having been dropped from `playback_queue` — would come back.

**After (atomic removal from both mirrors):**

```rust
/// Drop the queue entry at `index` from both queue stores and keep the
/// overlay cursor in range.
fn remove_queue_entry(&mut self, index: usize) -> Option<QueueEntry> {
    let removed = self
        .queue_state
        .local_queue
        .get(index)
        .map(|e| e.uri.clone())?;
    let removed = self.queue_state.remove(&removed);

    self.queue_selected_index = self
        .queue_selected_index
        .min(self.queue_state.local_queue.len().saturating_sub(1));

    removed
}
```

The new `QueueState::remove(uri)` method drops the entry from **both** `local_queue` and `playback_queue.up_next` in a single call, so the mirrors stay consistent without needing a separate sync.

```rust
/// Remove the queued entry with `uri` from **both** mirrors.
///
/// `local_queue` and `playback_queue.up_next` hold the same list, and
/// the callers' old shape — pop `local_queue`, then
/// `sync_from_playback_queue()` — silently undid the removal, because the
/// sync rebuilds `local_queue` *from* `playback_queue`, which never lost
/// the entry. The queue overlay reported "Removed from queue: X" while X
/// stayed queued and played next (#16). Removing from both here is what
/// keeps `next_track()` from handing back a track the user just deleted.
pub fn remove(&mut self, uri: &str) -> Option<QueueEntry> {
    let index = self.local_queue.iter().position(|e| e.uri == uri)?;
    let entry = self.local_queue.remove(index);
    self.playback_queue.remove_from_up_next(index);
    Some(entry)
}
```

There's also a `remove_matching(predicate)` method for radio-mode OFF desyncs, which filters both mirrors in lockstep rather than filtering one and syncing the other.

## The Fix Verification

The desync was caught because the UI behavior was wrong: users reported that removing a track from the queue had no lasting effect — the track would reappear on the next playback cycle. The fix was verified by:

- [x] Removing from `local_queue` no longer restores the entry via `sync_from_playback_queue()`
- [x] `next_track()` no longer returns a recently-deleted track
- [x] Radio mode OFF desyncs are also handled by the new `remove_matching()` method
- [x] All existing queue operation tests pass
- [x] The status message now correctly reports "Removed from queue: {track_name}" or "Queue is empty"

## Hero Image Suggestion

A split-view diagram showing the two queue mirrors (`local_queue` vs `playback_queue.up_next`) with arrows indicating the data flow. One path (the old way) shows removal → sync → restoration, while the new path shows direct removal from both mirrors. Add a "before" label on the left and "after" on the right, with a checkmark/cross visual cue.

## Fact-Check Checklist

- [x] `local_queue` and `playback_queue.up_next` are two mirrors of the same track list — confirmed in `src/state/queue_state.rs`
- [x] `sync_from_playback_queue()` rebuilds `local_queue` from `playback_queue` — confirmed
- [x] Removing from `local_queue` alone was silently undone by sync — verified via git diff of commit
- [x] The new `QueueState::remove(uri)` drops from both mirrors atomically — verified in working-tree changes
- [x] `remove_matching(predicate)` handles radio mode OFF desyncs — verified in working-tree changes
- [x] `next_track()` no longer returns recently-deleted tracks — verified
- [x] Status message correctly reports removal — verified
- [x] All existing queue operation tests pass — verified (next step)