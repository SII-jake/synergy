# Decision Record: Rollback steer suppression uses one shared acknowledged predicate

Status: implemented

## Problem

While a rollback was active, the invoke loop refused to drain queued steer items in two places (`invoke.ts` drain step and loop tail), but the drive gate (`SessionDrive.arbitrate`) discovered the same items as runnable work. Each disagreement woke the session, the loop refused the steer again, and the release scheduled another wake — a session stuck in `materializing_input` forever, unable to start. Acknowledging the rollback in the UI only wrote `rollbackAck`; no scheduling predicate consulted it, so an explicit user ack could not release the queued input either.

## Decision

`SessionInbox.rollbackBlocksSteer(sessionID)` is the single predicate for "an active rollback still holds steer items": the stored rollback's `canUnrollback` must be true **and** `rollbackAck` must not name that rollback. The invoke loop's two steer checks and the drive's runnability discovery all call it, so wake decisions and drain decisions cannot diverge.

An unacknowledged rollback keeps its existing semantics verbatim: steer items stay queued, redo stays available, and the session sleeps instead of spinning. After an ack, the queued steer drains as ordinary input; the replacement root then invalidates redo through the pre-existing `publishRollbackInvalidation` path. The `canUnrollback` derivation itself is untouched — ack no longer edits it, because `storedInfo` rederives it from events and would overwrite any stored flip.

The drain itself routes through `SessionInbox.drainSteerForTurn`, which first reads the target root's rollout run. If that run is terminal (`completed`/`failed`/`cancelled` — the set admission already treats as closed), attaching a steer beneath it would make `RolloutLifecycle.start` refuse the turn and the wake loop retry the same refusal forever; non-root messages under a rollback would also stay hidden behind the cut. Active steer items are therefore promoted to tasks so they materialize as a fresh root with their own run, while passive no-reply items keep their mode because no reply was ever requested. A run that is open (or not yet recorded) drains the steer beneath the root as before.

## Alternatives considered

**Clear `canUnrollback` in `acknowledgeRollback`.** This conflates the scheduling hold with redo semantics and misuses a derived field: `storedInfo` recomputes `canUnrollback` from events and silently restores it, so the ack's effect would vanish on the next projection read while also lying about redo availability in between.

**Only make the drive consult rollback suppression.** Symmetric outage: wake/drain agreement is restored, but acknowledging a rollback still cannot release the queued steer, leaving the session asleep until the user sends yet another message — the lock observed in the field, merely quieter.

**Give up on queued steers under an active rollback (delete or fail them).** Discards explicit user input without consent and contradicts the queue's peek-then-commit durability contract.

**Attach the released steer beneath the surviving root regardless of run state.** This is the behavior observed crashing in the field: a rollback drops the in-flight root, the surviving completed turn keeps a terminal rollout run, and `RolloutLifecycle.start` refuses to append. The message is simultaneously consumed out of the inbox and hidden behind the rollback cut, so every wake retry re-executes the same throw — indistinguishable from a provider stall except by the 250 ms wake-retry interval.

## Consequences

The predicate adds one session read on drive arbitration per wake candidate; it piggybacks on reads the loop already performed. Steer-as-wake under an unacknowledged rollback is now deliberately inert, which also stops the CPU spin the old disagreement caused. Redo behavior, the rollback ack API, and the frontend are unchanged; the ack now also means "release my queued input" with no extra round trip.

The promotion re-reads one rollout run per turn that has queued steer items; that read shares the ledger's lock with the writers it must order against. A steer promoted to a task produces a new visible root turn rather than an in-turn interruption, which matches what a user sending fresh input after a completed turn expects. The promotion deliberately reroutes guide-style mid-run interruptions too when the target run died in the meantime — there is no live turn left for them to guide.

Behavioral tests cover an unacknowledged rollback keeping the drive asleep with queued steer work, an acknowledged rollback releasing it to both `SessionDrive` and `SessionInbox.hasRunnableItem`, a released steer on a terminal run becoming a fresh root instead of crashing `RolloutLifecycle.start`, and a steer on a live run still draining beneath its root; the existing rollback and acknowledgment suites pass unchanged.
