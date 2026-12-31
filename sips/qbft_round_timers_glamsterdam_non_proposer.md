| Author | Title | Category | Status | Dependency SIP | Date |
| ------ | ----- | -------- | ------ | -------------- | ---- |
| Gal Rogozinski ([@GalRogozinski](https://github.com/GalRogozinski)) | Non-Proposer QBFT Round Timers for Glamsterdam | Core | draft | [SIP-6](./constant_qbft_timeout.md), ePBS Support ([#94](https://github.com/ssvlabs/SIPs/pull/94)), [SIP-17](./aggregator_committee_consensus.md) (only for aggregator-committee) | 2026-10-25 |

**Summary**

Every QBFT role except the proposer runs a slot-anchored round timer: round `r` expires at `slot_start + head_start(role) + quickTimeout × r`. The head start is one or two thirds of the slot, which were the attestation and aggregate deadlines before Glamsterdam. Glamsterdam (ePBS, [EIP-7732](https://eips.ethereum.org/EIPS/eip-7732)) moves those deadlines to 25% and 50% of the slot. If the head starts stay where they are, a committee whose round-1 leader is faulty starts round 2 at 6s, when aggregators build the slot's aggregates, so its attestation cannot be in them. With this SIP round 2 starts at 5s, 1s before.

This SIP pins each slot-anchored role's head start to that role's beacon deadline for the slot's fork. From the Gloas fork on, the committee head start is 3s and the aggregator, sync-committee-contribution and aggregator-committee head starts are 6s. The quick timeout (2s), the quick-timeout threshold, the slow timeout and the per-role round caps are unchanged. The proposer timer is covered by [SIP-102](./qbft_round_timeouts_glamsterdam.md) and is out of scope.

Tracking issue: [#104](https://github.com/ssvlabs/SIPs/issues/104).

**Rational & Design Goals**

*Slot timing under Glamsterdam.* From the `gloas` consensus specs ([`specs/gloas/validator.md`](https://github.com/ethereum/consensus-specs/blob/e321975f8295d6872adfeb5d35db5202676739a0/specs/gloas/validator.md#L43-L46), pinned at the commit SIP-94 uses), with a 12s slot:

| Deadline | Pre-Gloas | Gloas | Spec constant | Roles that wait for it |
| -------- | --------: | ----: | ------------- | ---------------------- |
| Attestation due | 4s | **3s** | `ATTESTATION_DUE_BPS_GLOAS = 2500` | committee |
| Sync committee message due | 4s | **3s** | `SYNC_MESSAGE_DUE_BPS_GLOAS = 2500` | committee |
| Aggregate due | 8s | **6s** | `AGGREGATE_DUE_BPS_GLOAS = 5000` | aggregator, aggregator-committee |
| Sync contribution due | 8s | **6s** | `CONTRIBUTION_DUE_BPS_GLOAS = 5000` | sync-committee contribution, aggregator-committee |

*What the head start is for.* A slot-anchored instance does not start at a fixed time. A committee instance starts when the slot's block arrives (plus a short propagation delay), or at the attestation deadline if no block has arrived by then. An aggregator-type instance fetches its value at the aggregate deadline. So the role's deadline is the latest time its instance normally starts, and the head start gives round 1 one `quickTimeout` measured from that deadline. An instance that starts at the deadline first fetches its value from the beacon node, so its round 1 is one `quickTimeout` minus that fetch time. That property is the one this SIP keeps.

*Why the old head starts break under Gloas.* The table shows the time-into-slot at which each round ends.

| Role | Round 1 ends | Round 2 ends | Next deadline the duty feeds |
| ---- | -----------: | -----------: | ---------------------------- |
| Committee, pre-Gloas | 6s | 8s | aggregation at 8s |
| Committee, Gloas, old head start (4s) | 6s | 8s | aggregation at **6s** |
| **Committee, Gloas, this SIP (3s)** | **5s** | **7s** | aggregation at 6s |
| Aggregator-type, pre-Gloas | 10s | 12s | next slot's proposal at 12s |
| Aggregator-type, Gloas, old head start (8s) | 10s | 12s | next slot's proposal at 12s |
| **Aggregator-type, Gloas, this SIP (6s)** | **8s** | **10s** | next slot's proposal at 12s |

Committee: aggregators build each slot's aggregates once, at the aggregate deadline, and no later aggregate covers that slot. An attestation that misses them reaches the next proposer only directly, through attestation-subnet gossip, which costs the head reward and lowers inclusion odds. Round 2 needs a round-change quorum before its proposal, then prepare, commit, post-consensus signatures and beacon gossip.

| Committee | Round 2 starts | Time before aggregation |
| --------- | -------------: | ----------------------: |
| Pre-Gloas | 6s | 2s |
| Gloas, old head start (4s) | 6s | 0s |
| Gloas, this SIP (3s) | 5s | 1s |

A head start earlier than 3s would give round 2 more time, but would cut round 1 below one `quickTimeout` for instances that start at the deadline fallback (goal 1).

Aggregator-type roles: under Gloas the aggregate is available at 6s, but with the old 8s head start round 1 runs until 10s, 4s after the instance starts instead of one 2s `quickTimeout`. Re-pinning the head start to 6s removes the extra 2s. Round 2 then starts at 8s instead of 10s, leaving 4s before the next slot's proposal instead of 2s.

*Design goals, in priority order:*

1. Round 1 MUST end no earlier than one `quickTimeout` after the role's deadline, the latest normal instance start. An instance that starts at the deadline then has one `quickTimeout` minus its beacon-node fetch time to decide. A shorter window would force more round changes on duties whose instance starts at the deadline fallback.
2. Round 2 MUST start no later than the next downstream deadline: the aggregate deadline for the committee, the next slot's proposal for aggregator-type roles.
3. The timer MUST stay a pure function of `(role, slot, round)` and the beacon config, so that message validation can keep estimating a peer's round from the clock.
4. No change to message formats, signing, domains, round caps or the quick, slow or threshold constants.

**Specification**

*Definitions*

- `slot_start(slot)`: wall-clock time, beacon genesis plus `slot × SLOT_DURATION_MS` milliseconds. `slot` is the QBFT message's `Height`. Constant names are those of consensus-specs at [`e321975f`](https://github.com/ethereum/consensus-specs/tree/e321975f8295d6872adfeb5d35db5202676739a0).
- `RoleAggregatorCommittee` exists only when [SIP-17](./aggregator_committee_consensus.md) is active. Its timing equals the aggregator's; without SIP-17 the aggregator and sync-committee-contribution rows cover those duties.
- `is_gloas(slot)`: `compute_epoch_at_slot(slot) >= GLOAS_FORK_EPOCH`. The selection below MUST use the duty's slot, never the current wall-clock slot, so a late instance for a pre-fork slot keeps pre-fork timing.
- `interval(slot)`, in integer milliseconds, truncating:

  | Slot | `interval(slot)` | Mainnet | Equals |
  | ---- | ---------------- | ------: | ------ |
  | `is_gloas(slot)` | `SLOT_DURATION_MS × ATTESTATION_DUE_BPS_GLOAS / 10000` | 3000ms | attestation and sync-message deadline; `2 × interval(slot)` equals the `AGGREGATE_DUE_BPS_GLOAS` and `CONTRIBUTION_DUE_BPS_GLOAS` deadline |
  | otherwise | `SLOT_DURATION_MS / 3` | 4000ms | today's pre-Gloas head start, unchanged (not derived from `ATTESTATION_DUE_BPS`, which gives 3999ms) |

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

*Round expiry.* SIP-6 defines only the per-round timeouts. This SIP supersedes [SIPs#37](https://github.com/ssvlabs/SIPs/pull/37) (Dynamic QBFT Timeout, closed unmerged), which proposed a slot-anchored schedule with `quickTimeoutThreshold = 6`; this SIP pins the schedule as implemented, with threshold 8.

```go
var (
    quickTimeoutThreshold = Round(8)        // SIP-6 value
    quickTimeout          = 2 * time.Second // SIP-6 value, for every slot-anchored role
    slowTimeout           = 2 * time.Minute // SIP-6 value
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

- An operator running a slot-anchored instance MUST, on entering round `r`, arm a timer that fires at `slot_start(slot) + roundExpiry(role, slot, r)`. If that instant has already passed, the timer fires immediately. Below the cutoff, the existing `UponRoundTimeout` behaviour on expiry is unchanged; at the cutoff, the stop rule below applies. The expiry instant is computed from the beacon-genesis wall clock when the timer is armed, and the remaining duration is then measured on a monotonic clock, as SIP-102 pins for the proposer, so a wall-clock step does not move a running round's expiry.
- Round limits are unchanged. Two separate limits apply per role:
  - *Validation cap* `maxRound(role)`, the highest round a message may carry: 12 for committee, aggregator and aggregator-committee; 6 for sync-committee contribution.
  - *Cutoff* `cutoffRound(role) = min(maxRound(role) + 1, CutoffRound)`, with ssv-spec `CutoffRound = 12`, as set by [Committee Consensus](./committee_consensus.md). When any round advance sets an instance's round to `cutoffRound(role)` or higher, the instance stops: it MUST NOT accept a proposal, MUST NOT broadcast a round change, a proposal or a prepare, and MUST NOT arm a round timer. This covers all four advance paths: a round timeout, the f+1 partial-quorum round change, the leader's jump to a quorum-justified round before proposing, and a justified proposal for a future round. The last round it runs is therefore `cutoffRound(role) − 1`: round 11, or round 6 for sync-committee contribution. This supersedes two points of [Instance Decided Enforcement](./instance_decided_enforcement.md) (open for discussion, never accepted): its `CutoffRound = 15`, and its `UponRoundTimeout` broadcast of a round change into the cutoff round.
- Message validation MUST check the round of every non-decided consensus message (exactly one signer) for a slot-anchored role. Let `estimated = estimatedRound(role, msg.Height, receivedAt − slot_start(msg.Height))`. The message is accepted only if `max(1, estimated − allowedRoundsInPast) ≤ msg.Round ≤ estimated + allowedRoundsInFuture`, with `allowedRoundsInPast = 2` and `allowedRoundsInFuture = 1` (unchanged). Otherwise it is IGNOREd.

*Expected values (mainnet, 12s slot)*

| Role | `headStart`, pre-Gloas slot | `headStart`, Gloas slot | Round 1 ends (Gloas) | Last round ends (Gloas) |
| ---- | --------------------------: | ----------------------: | -------------------: | ----------------------: |
| Committee | 4s | 3s | 5s | round 11: 3s + 16s + 3 × 120s = 379s |
| Aggregator | 8s | 6s | 8s | round 11: 382s |
| Aggregator-committee | 8s | 6s | 8s | round 11: 382s |
| Sync-committee contribution | 8s | 6s | 8s | round 6: 18s |
| Proposer | n/a (round-relative) | n/a (round-relative) | SIP-102 | SIP-102 |

*Round caps against beacon windows* (non-normative). References are to consensus-specs at [`e321975f`](https://github.com/ethereum/consensus-specs/tree/e321975f8295d6872adfeb5d35db5202676739a0), the commit SIP-94 pins.

| Duty output | Still useful until | SSV validation accepts until | Last round ends | Fits |
| ----------- | ------------------ | ---------------------------: | --------------: | ---- |
| Attestation | end of the next epoch: ≥ 32 slots, 384s worst case ([inclusion](https://github.com/ethereum/consensus-specs/blob/e321975f8295d6872adfeb5d35db5202676739a0/specs/gloas/beacon-chain.md#L2342-L2344), [gossip](https://github.com/ethereum/consensus-specs/blob/e321975f8295d6872adfeb5d35db5202676739a0/specs/gloas/p2p-interface.md#L1244-L1247)); source reward ≤ 5 slots, head 1 slot ([flags](https://github.com/ethereum/consensus-specs/blob/e321975f8295d6872adfeb5d35db5202676739a0/specs/gloas/beacon-chain.md#L1378-L1383)) | 34 slots, 408s ([rule](https://github.com/ssvlabs/knowledge-base/blob/c3586e8ebd645a8ae90bb0430edbb564c24e344f/p2p/MessageValidation/Rules.md#L740)) | 379s | yes |
| Aggregate | same window ([gossip](https://github.com/ethereum/consensus-specs/blob/e321975f8295d6872adfeb5d35db5202676739a0/specs/gloas/p2p-interface.md#L745-L748)) | 34 slots, 408s ([rule](https://github.com/ssvlabs/knowledge-base/blob/c3586e8ebd645a8ae90bb0430edbb564c24e344f/p2p/MessageValidation/Rules.md#L740)) | 382s | yes |
| Sync-committee contribution | its own slot, 12s ([gossip](https://github.com/ethereum/consensus-specs/blob/e321975f8295d6872adfeb5d35db5202676739a0/specs/altair/p2p-interface.md#L267-L269)) | 3 slots, 36s ([rule](https://github.com/ssvlabs/knowledge-base/blob/c3586e8ebd645a8ae90bb0430edbb564c24e344f/p2p/MessageValidation/Rules.md#L740)) | 18s | rounds 4–6 run after the slot |

Conformance cases an implementation SHOULD test: each row above for both forks; the last pre-fork slot and the first Gloas slot; a timer armed for a pre-fork slot after the fork epoch has begun, which MUST use the pre-fork head start; and round estimation at each round boundary agreeing with `roundExpiry`.

*Compatibility and rollout*

- No message, signature or domain change.
- The change activates at `GLOAS_FORK_EPOCH` with the rest of Glamsterdam support. It needs no separate fork: the head start is selected by the duty's slot, so every Gloas-capable operator switches at the same slot. An operator without Gloas support cannot run Gloas duties anyway.
- Conformance has two parts. Every implementation MUST implement both before `GLOAS_FORK_EPOCH`:

  | Part | Requirement | ssv |
  | ---- | ----------- | --- |
  | Timer | `headStart`, `roundExpiry` and the round limits above, selected by the duty's slot fork | ships since [`89364be5e`](https://github.com/ssvlabs/ssv/commit/89364be5e604adb308c5f0a2b0e73c5ba4304893) (v2.5.0) |
  | Validation | the round-spread rule above, with `estimatedRound` using the same `headStart`, for pre-Gloas and Gloas duties alike (the duty's slot selects the head start) | ships since [`89364be5e`](https://github.com/ssvlabs/ssv/commit/89364be5e604adb308c5f0a2b0e73c5ba4304893) (v2.5.0) |

- ssv-spec defines only the timeout constants, not the slot-anchored schedule. It changes to match ssv since v2.5.0 ([ssv-spec#687](https://github.com/ssvlabs/ssv-spec/pull/687)): all four round-advance paths (`UponRoundTimeout`, `uponChangeRoundPartialQuorum`, the leader path of `uponRoundChange`, and `uponProposal`) stop, without a broadcast or a timer, once the new round reaches `CutoffRound`; and, below the cutoff, a leader whose justified round is above its current round moves to that round before proposing. The second change is alignment with ssv, not part of this SIP's schedule. ssv-spec has one global `CutoffRound` and no per-role cutoff; the per-role limits are tracked in [ssv-spec#667](https://github.com/ssvlabs/ssv-spec/issues/667), and test vectors for this SIP in [ssv-spec#680](https://github.com/ssvlabs/ssv-spec/issues/680).

**Security Considerations**

- *Consensus safety.* QBFT safety does not depend on timeout values. Round-change justification is unchanged. The message-validation rule is pinned above; it does not change what an ssv node accepts. No impact.
- *Liveness.* Round 1 still ends one `quickTimeout` after the role's deadline, so an instance that starts at the deadline has the same time to decide as today: one `quickTimeout` minus its beacon-node fetch. The only change is that every round of a Gloas slot ends 1s (committee) or 2s (aggregator-type) earlier relative to slot start, which tracks the 1s and 2s earlier instance starts. An instance that starts on a block arriving before the new deadline gets a longer round 1 than its start-to-deadline gap, exactly as today.
- *Message validation.* Round estimation moves with the head start. If one client applied the Gloas head start and another did not, their estimates for the same message would differ by up to one round: 1s against a 2s round for the committee, and exactly 2s, one full round, for aggregator-type roles. The `allowedRoundsInFuture = 1` slack absorbs the committee case and only barely absorbs the aggregator case, with no room for clock drift. A message outside the allowed spread is IGNOREd, not rejected, so a disagreement does not lower peer scores. Its cost is propagation: a node that estimates differently drops, and does not forward, messages its peers consider valid. This is why every implementation MUST select the head start by the duty's slot fork, and why ssv nodes older than v2.5.0, which keep the pre-Gloas head start after the fork, MUST be upgraded before `GLOAS_FORK_EPOCH`.
- *Slashing.* Unchanged. Earlier round changes do not create a new way to sign two values: an instance still decides at most one value, and the slashing-protection checks before signing are untouched.
- *Fork boundary.* An instance for the last pre-fork slot can still be running after the fork epoch starts. Because `is_gloas` is evaluated on the duty's slot, it keeps the pre-fork schedule to the end, and both sender and validator agree on it.

**Alternatives Considered** (non-normative)

1. *Keep the pre-Gloas head starts.* The committee's round 2 begins at the 6s aggregate deadline, so a faulty round-1 leader costs the whole committee's attestations a slot of aggregation. Aggregator-type instances wait 2s after their value is available for no benefit.
2. *Shorten `quickTimeout` instead of the head start.* A 1s committee `quickTimeout` with a 4s head start ends round 1 at 5s too, but a stalled instance would then cycle through quick rounds twice as fast, and a deadline-fallback start would get only 1s for round 1. It also changes later rounds' timing, which this problem does not require.
3. *End round 1 at the deadline (head start = deadline − `quickTimeout`).* An instance that starts at the deadline fallback would time out round 1 immediately, forcing a round change on every duty whose block is late.
4. *Instance-relative timers, as for the proposer.* This removes clock-based round estimation, which message validation relies on for these roles. It would need a new validation rule and is a larger change than the deadline shift calls for.

**Open Questions**

- Whether the committee head start should be 2s instead of 3s is not settled here. A 2s head start ends round 1 at 4s and gives round 2 the 4s–6s window, 2s before aggregation as before Gloas (this SIP gives 1s). The cost is a shorter round 1 for instances that start at the deadline fallback: about 0.8–0.9s instead of 1.8–1.9s. It is the same schedule as a 3s head start with a 1s round 1; a smaller committee `quickTimeout` buys nothing more (Alternative 2). On pre-Gloas mainnet data ([ssv#2883](https://github.com/ssvlabs/ssv/issues/2883), 111,470 committee duties), a 2s head start would add about 0.3–3 round changes and save about 0.3–1.1 duties from missing the aggregate per 1,000 duties, which is within the error bars. Settling it needs: (1) round-1 duration for late starts only; (2) committee post-consensus and submit time; (3) attestation-data fetch time at the deadline fallback; (4) block arrival time under Gloas; (5) attestation gossip arrival at aggregators.
