| Author | Title | Category | Status | Dependency SIP | Date |
| ------ | ----- | -------- | ------ | -------------- | ---- |
| Gal Rogozinski ([@GalRogozinski](https://github.com/GalRogozinski)) | Non-Proposer QBFT Round Timers for Glamsterdam | Core | draft | [SIP-6](./constant_qbft_timeout.md), ePBS Support ([#94](https://github.com/ssvlabs/SIPs/pull/94)) | 2026-10-25 |

**Summary**

Every QBFT role except the proposer runs a slot-anchored round timer: round `r` expires at `slot_start + head_start(role) + quickTimeout × r`. The head start is one or two thirds of the slot, which were the attestation and aggregate deadlines before Glamsterdam. Glamsterdam (ePBS, [EIP-7732](https://eips.ethereum.org/EIPS/eip-7732)) moves those deadlines to 25% and 50% of the slot. If the head starts stay where they are, a committee whose round-1 leader is faulty starts round 2 at 6s, which is the new aggregate deadline, instead of 2s ahead of it.

This SIP pins each slot-anchored role's head start to that role's beacon deadline for the slot's fork. From the Gloas fork on, the committee head start is 3s and the aggregator, sync-committee-contribution and aggregator-committee head starts are 6s. The quick timeout (2s), the quick-timeout threshold, the slow timeout and the per-role round caps are unchanged. The proposer timer is covered by SIP-102 ([#102](https://github.com/ssvlabs/SIPs/pull/102)) and is out of scope.

Tracking issue: [#104](https://github.com/ssvlabs/SIPs/issues/104).

**Rational & Design Goals**

*Slot timing under Glamsterdam.* From the `gloas` consensus specs ([`specs/gloas/validator.md`](https://github.com/ethereum/consensus-specs/blob/dev/specs/gloas/validator.md)), with a 12s slot:

| Deadline | Pre-Gloas | Gloas | Spec constant | Roles that wait for it |
| -------- | --------: | ----: | ------------- | ---------------------- |
| Attestation due | 4s | **3s** | `ATTESTATION_DUE_BPS_GLOAS = 2500` | committee |
| Sync committee message due | 4s | **3s** | `SYNC_MESSAGE_DUE_BPS_GLOAS = 2500` | committee |
| Aggregate due | 8s | **6s** | `AGGREGATE_DUE_BPS_GLOAS = 5000` | aggregator, aggregator-committee |
| Sync contribution due | 8s | **6s** | `CONTRIBUTION_DUE_BPS_GLOAS = 5000` | sync-committee contribution, aggregator-committee |

*What the head start is for.* A slot-anchored instance does not start at a fixed time. A committee instance starts when the slot's block arrives (plus a short propagation delay), or at the attestation deadline if no block has arrived by then. An aggregator-type instance fetches its value at the aggregate deadline. So the role's deadline is the latest time its instance normally starts, and the head start guarantees that round 1 always gets one full `quickTimeout` after that point. That property is the one this SIP keeps.

*Why the old head starts break under Gloas.* The table shows the time-into-slot at which each round ends.

| Role | Round 1 ends | Round 2 ends | Next deadline the duty feeds |
| ---- | -----------: | -----------: | ---------------------------- |
| Committee, pre-Gloas | 6s | 8s | aggregation at 8s |
| Committee, Gloas, old head start (4s) | 6s | 8s | aggregation at **6s** |
| **Committee, Gloas, this SIP (3s)** | **5s** | **7s** | aggregation at 6s |
| Aggregator-type, pre-Gloas | 10s | 12s | next slot's proposal at 12s |
| Aggregator-type, Gloas, old head start (8s) | 10s | 12s | next slot's proposal at 12s |
| **Aggregator-type, Gloas, this SIP (6s)** | **8s** | **10s** | next slot's proposal at 12s |

Committee: today a round change hands round 2 to a new leader at 6s, 2s before aggregators collect. Under Gloas with the old head start, round 2 begins exactly when aggregators collect, so a single faulty leader pushes every attestation in the committee past the aggregation window. With a 3s head start, round 2 begins at 5s, 1s before aggregation. The attestation still lands late for the head vote if round 2 is needed, but it reaches aggregators in the same slot instead of the next one.

Aggregator-type roles: the old head start stays correct in shape, but it waits 2s after the value is already available. The instance cannot start before the aggregate deadline, so those 2s are pure delay. Re-pinning restores the 4s of round-2 slack before the next slot's proposal that these roles have today.

*Design goals, in priority order:*

1. Round 1 MUST get at least one full `quickTimeout` after the role's latest normal instance start. A shorter window would force a round change on every duty whose instance starts at the deadline fallback.
2. Round 2 MUST start no later than the next downstream deadline: before aggregation for the committee, and with the same slack before the next slot's proposal for aggregator-type roles as before Gloas.
3. The timer MUST stay a pure function of `(role, slot, round)` and the beacon config, so that message validation can keep estimating a peer's round from the clock.
4. No change to message formats, signing, domains, round caps or the quick, slow or threshold constants.

**Specification**

*Definitions*

- `slot_start(slot)`: wall-clock time, beacon genesis plus `slot × SECONDS_PER_SLOT`. `slot` is the QBFT message's `Height`.
- `is_gloas(slot)`: `compute_epoch_at_slot(slot) >= GLOAS_FORK_EPOCH`. The selection below MUST use the duty's slot, never the current wall-clock slot, so a late instance for a pre-fork slot keeps pre-fork timing.
- `interval(slot)`: `SECONDS_PER_SLOT / 4` if `is_gloas(slot)`, otherwise `SECONDS_PER_SLOT / 3`. On mainnet this is 3s or 4s. It equals the attestation and sync-message deadline of the slot's fork, and `2 × interval(slot)` equals the aggregate and contribution deadline.

*Head start*

```go
// headStart returns the time into the slot after which round 1 runs one quickTimeout.
// It equals the beacon deadline the role waits for, in the slot's own fork.
func headStart(role RunnerRole, slot Slot) time.Duration {
    switch role {
    case RoleCommittee:
        return interval(slot) // attestation and sync-message due
    case RoleAggregator, RoleSyncCommitteeContribution, RoleAggregatorCommittee:
        return 2 * interval(slot) // aggregate and contribution due
    default:
        return 0 // round-relative roles (proposer); see SIP-102
    }
}
```

*Round expiry* (unchanged formula, new head start)

```go
var (
    quickTimeoutThreshold = Round(8)        // unchanged (SIP-6)
    quickTimeout          = 2 * time.Second // unchanged (SIP-6) for every slot-anchored role
    slowTimeout           = 2 * time.Minute // unchanged (SIP-6)
)

// roundExpiry returns the time into the slot at which round r ends for a slot-anchored role.
func roundExpiry(role RunnerRole, slot Slot, r Round) time.Duration {
    if r <= quickTimeoutThreshold {
        return headStart(role, slot) + time.Duration(r)*quickTimeout
    }
    return headStart(role, slot) +
        time.Duration(quickTimeoutThreshold)*quickTimeout +
        time.Duration(r-quickTimeoutThreshold)*slowTimeout
}
```

```go
// estimatedRound returns the round an operator following this SIP is in
// at elapsedInSlot (time since slot_start(slot)). It is the inverse of roundExpiry.
func estimatedRound(role RunnerRole, slot Slot, elapsedInSlot time.Duration) Round {
    sinceHeadStart := elapsedInSlot - headStart(role, slot)
    if sinceHeadStart < 0 {
        return 1 // before the head start every instance is still in round 1
    }
    quickPhase := time.Duration(quickTimeoutThreshold) * quickTimeout
    if sinceHeadStart < quickPhase {
        return 1 + Round(sinceHeadStart/quickTimeout)
    }
    return 1 + quickTimeoutThreshold + Round((sinceHeadStart-quickPhase)/slowTimeout)
}
```

- An operator running a slot-anchored instance MUST, on entering round `r`, arm a timer that fires at `slot_start(slot) + roundExpiry(role, slot, r)`. If that instant has already passed, the timer fires immediately. The existing `UponRoundTimeout` behaviour on expiry is unchanged.
- Round limits are unchanged. Two separate limits apply per role:
  - *Validation cap* `maxRound(role)`, the highest round a message may carry: 12 for committee, aggregator and aggregator-committee; 6 for sync-committee contribution.
  - *Cutoff* `cutoffRound(role) = min(maxRound(role) + 1, CutoffRound)`, with ssv-spec `CutoffRound = 12`. An instance that reaches its cutoff stops without broadcasting a round change, so the last round it runs is `cutoffRound(role) − 1`: round 11, or round 6 for sync-committee contribution.
- Message validation MUST check the round of every non-decided consensus message (exactly one signer) for a slot-anchored role. Let `estimated = estimatedRound(role, msg.Height, receivedAt − slot_start(msg.Height))`. The message is accepted only if `max(1, estimated − allowedRoundsInPast) ≤ msg.Round ≤ estimated + allowedRoundsInFuture`, with `allowedRoundsInPast = 2` and `allowedRoundsInFuture = 1` (unchanged). Otherwise it is IGNOREd.

*Expected values (mainnet, 12s slot)*

| Role | `headStart`, pre-Gloas slot | `headStart`, Gloas slot | Round 1 ends (Gloas) | Last round ends (Gloas) |
| ---- | --------------------------: | ----------------------: | -------------------: | ----------------------: |
| Committee | 4s | 3s | 5s | round 11: 3s + 16s + 3 × 120s = 379s |
| Aggregator | 8s | 6s | 8s | round 11: 382s |
| Aggregator-committee | 8s | 6s | 8s | round 11: 382s |
| Sync-committee contribution | 8s | 6s | 8s | round 6: 18s |
| Proposer | n/a (round-relative) | n/a (round-relative) | SIP-102 | SIP-102 |

*Round caps against beacon windows* (non-normative). The caps are not changed here, but they fit the windows in which each duty's output is still useful. References are to consensus-specs at [`e321975f`](https://github.com/ethereum/consensus-specs/tree/e321975f8295d6872adfeb5d35db5202676739a0), the commit SIP-94 pins.

- *Attestations and aggregates.* A block may include an attestation whose target epoch is the current or previous epoch ([`gloas/beacon-chain.md` L2342-L2344](https://github.com/ethereum/consensus-specs/blob/e321975f8295d6872adfeb5d35db5202676739a0/specs/gloas/beacon-chain.md#L2342-L2344)), and gossip accepts attestations and aggregates on the same rule ([`gloas/p2p-interface.md` L745-L748](https://github.com/ethereum/consensus-specs/blob/e321975f8295d6872adfeb5d35db5202676739a0/specs/gloas/p2p-interface.md#L745-L748), [L1244-L1247](https://github.com/ethereum/consensus-specs/blob/e321975f8295d6872adfeb5d35db5202676739a0/specs/gloas/p2p-interface.md#L1244-L1247)). For a duty slot that is the last of its epoch, this window is 32 slots, closing with the block at 384s.
- *Reward timeliness.* The source flag needs an inclusion delay of at most 5 slots, the target flag only inclusion within the window, and the head flag a delay of exactly 1 slot ([`gloas/beacon-chain.md` L1378-L1383](https://github.com/ethereum/consensus-specs/blob/e321975f8295d6872adfeb5d35db5202676739a0/specs/gloas/beacon-chain.md#L1378-L1383)). A committee decision in a late round still earns the target reward.
- *Sync-committee messages and contributions.* Gossip accepts them only in their own slot ([`altair/p2p-interface.md` L267-L269](https://github.com/ethereum/consensus-specs/blob/e321975f8295d6872adfeb5d35db5202676739a0/specs/altair/p2p-interface.md#L267-L269), [L366-L368](https://github.com/ethereum/consensus-specs/blob/e321975f8295d6872adfeb5d35db5202676739a0/specs/altair/p2p-interface.md#L366-L368)).
- *SSV message validation.* ssv accepts committee, aggregator and aggregator-committee messages until 34 slots after their slot starts, and sync-committee contribution messages until 3 slots after.

The committee and aggregator-type caps fit: their last round ends at 379s or 382s, inside the 384s worst-case inclusion window and the 34-slot validation window. The last sync-committee contribution rounds (4 to 6, from 12s on) start after the contribution's slot, when gossip no longer accepts it.

Conformance cases an implementation SHOULD test: each row above for both forks; the last pre-fork slot and the first Gloas slot; a timer armed for a pre-fork slot after the fork epoch has begun, which MUST use the pre-fork head start; and round estimation at each round boundary agreeing with `roundExpiry`.

*Compatibility and rollout*

- No message, signature or domain change.
- The change activates at `GLOAS_FORK_EPOCH` with the rest of Glamsterdam support. It needs no separate fork: the head start is selected by the duty's slot, so every Gloas-capable operator switches at the same slot. An operator without Gloas support cannot run Gloas duties anyway.
- ssv already implements this behaviour (`IntervalDuration` in `networkconfig/beacon.go` and `round1HeadStart` in `protocol/v2/qbft/roundtimer/timer.go`, shipped with ePBS support). Anchor MUST match it before the fork. ssv-spec defines only the timeout constants, not the slot-anchored schedule, so it needs no change.

**Security Considerations**

- *Consensus safety.* QBFT safety does not depend on timeout values. Round-change justification and message-validation semantics are unchanged. No impact.
- *Liveness.* Round 1 keeps a full `quickTimeout` after the latest normal instance start, so an honest leader has the same time to decide as today. The only change is that every round of a Gloas slot ends 1s (committee) or 2s (aggregator-type) earlier relative to slot start, which tracks the 1s and 2s earlier instance starts. An instance that starts on a block arriving before the new deadline gets a longer round 1 than its start-to-deadline gap, exactly as today.
- *Message validation.* Round estimation moves with the head start. If one client applied the Gloas head start and another did not, their estimates for the same message would differ by up to one round: 1s against a 2s round for the committee, and exactly 2s, one full round, for aggregator-type roles. The `allowedRoundsInFuture = 1` slack absorbs the committee case and only barely absorbs the aggregator case, with no room for clock drift. A message outside the allowed spread is IGNOREd, not rejected, so a disagreement does not lower peer scores. Its cost is propagation: a node that estimates differently drops, and does not forward, messages its peers consider valid. This is why every implementation MUST select the head start by the duty's slot fork, and why ssv nodes older than v2.5.0, which keep the pre-Gloas head start after the fork, MUST be upgraded before `GLOAS_FORK_EPOCH`.
- *Slashing.* Unchanged. Earlier round changes do not create a new way to sign two values: an instance still decides at most one value, and the slashing-protection checks before signing are untouched.
- *Fork boundary.* An instance for the last pre-fork slot can still be running after the fork epoch starts. Because `is_gloas` is evaluated on the duty's slot, it keeps the pre-fork schedule to the end, and both sender and validator agree on it.

**Alternatives Considered** (non-normative)

1. *Keep the pre-Gloas head starts.* The committee's round 2 begins at the 6s aggregate deadline, so a faulty round-1 leader costs the whole committee's attestations a slot of aggregation. Aggregator-type instances wait 2s after their value is available for no benefit.
2. *Shorten `quickTimeout` instead of the head start.* A 1s committee `quickTimeout` with a 4s head start ends round 1 at 5s too, but a stalled instance would then cycle through quick rounds twice as fast, and a deadline-fallback start would get only 1s for round 1. It also changes later rounds' timing, which this problem does not require.
3. *End round 1 at the deadline (head start = deadline − `quickTimeout`).* An instance that starts at the deadline fallback would time out round 1 immediately, forcing a round change on every duty whose block is late.
4. *Instance-relative timers, as for the proposer.* This removes clock-based round estimation, which message validation relies on for these roles. It would need a new validation rule and is a larger change than the deadline shift calls for.

**Open Questions**

- Whether 2s is still the right `quickTimeout` for the committee under a 3s attestation deadline is not settled here. This SIP preserves today's round-1 budget and changes only where it is anchored. Revisiting it needs Gloas-era timing data (block arrival, round-1 duration) that only exists after the fork.
