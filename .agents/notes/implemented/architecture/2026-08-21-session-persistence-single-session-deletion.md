# Agent Note: SessionPersistence single-session deletion

Status: implemented

English | [中文](2026-08-21-session-persistence-single-session-deletion.zh.md)

## Problem

The persistence seam is append-only with no deletion primitive: pruning stored sessions is out-of-band backend maintenance, and nothing notifies derived data (projection caches, full-text indexes) when a stored id becomes unusable. Session management has no way to permanently remove one session's durable log or cancel an unused create intent.

## Decision

[`SessionPersistence`](../../../../packages/session/session-persistence/README.md) gains `abstract delete(id): Promise<void>`. [`PersistenceCoordinator.delete`](../../../../packages/session/session-persistence/src/coordinator.ts) waits for any pending retirement, then runs `deleteCore` on the per-id write chain, so deletion is serialized with in-flight appends and repairs. `deleteCore`:

- re-checks live ownership inside the serialized op and rejects when the id is bound to a live `Session` (`ctx.sessions`) or to a reserved preparation (`committing`/`reserved` phases), because `onCreated` claims ownership through the same chain and has already run ahead of the delete;
- reads `readStoredRevision` and rejects a fully unknown id (`session "…" not found`);
- cancels a created-but-never-appended intent (state present, no stored artifact) and resolves;
- invokes the backend hook only when an artifact exists;
- clears coordinator state and invalidates any preparation, then emits `session-persistence/deleted` after cleanup so listeners observe the id already gone.

After deletion the id behaves as unknown for every subsequent operation, and `create` may reuse it. A prepared-but-unpublished view does not block deletion; publishing such a view after deletion creates a fresh session on the reused id.

`PersistenceBackend` gains `deleteStored(id): Promise<void>`. An already-absent artifact resolves as a no-op (idempotent resumption): the coordinator validates existence and create-intent before this hook runs, so absence here means an external concurrent removal. The backend emits nothing; the coordinator is the single emission point.

The JSONL backend unlinks the artifact file and, on POSIX, fsyncs the parent directory (Windows skips this because unlink is write-through). Session and project directories stay in place; the listing and find paths skip artifact-less directories, so deletion does not race a concurrent traversal. The SQLite backend runs `DELETE FROM sessions WHERE id = ?` in one `BEGIN IMMEDIATE` transaction after revalidating schema ownership; `events` rows cascade through `ON DELETE CASCADE`, and an absent id commits as a no-op.

## Alternatives considered

- **`Promise<boolean>` delete** — a return value would invite callers to branch on whether a physical artifact was found. The coordinator already distinguishes unknown-id rejection from an idempotent no-op, so void plus reject keeps the contract precise.
- **Backend-owned emission** — emitting from `deleteStored` would couple every backend to the coordinator event vocabulary and fire on no-op resumption. The coordinator owns `session-persistence/deleted`; backend hook docs state the backend emits nothing.
- **Rejecting every prepared view, `ready` included** — a stale `inspect` or `prepare` that was never released would then hold an id indefinitely and turn deletion into a soft lock. Only live and reserved holders threaten durability or an in-flight publish, so the reject scope is limited to them.

## Consequences

- Callers can permanently remove one stored session and cancel an unused create intent, and derived data can react to `session-persistence/deleted`.
- Deletion is refused only while the id is live or its preparation is reserved; callers cancel a live session before deleting it.
- The primitive is single-session only: no recursive subtree deletion by `parentSessionId`, no automatic retention policy, and no running-check coupling (README Known Limitations).
- `list()` remains unpaginated and unfiltered.

## Testing

The backend contract covers a materialized delete (load rejects, list and snapshots exclude it), intent cancellation plus id reuse, unknown-id rejection and deleted-id-unknown behavior, and repeated-delete rejection. The coordinator contract covers a live-session reject that leaves the session intact, a persisted delete that emits the event and frees the id for a fresh live session, serialization behind an in-flight append, and a reserved-preparation reject. Backend-specific tests cover the JSONL file unlink, SQLite row removal with idempotent resumption, and the SQLite rollback that leaves the session intact when schema ownership changed before the mutation.
