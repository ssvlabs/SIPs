| Author | Title | Category | Status | Dependency SIP | Date |
|--------|-------|----------|--------|----------------|------|
| Gal Rogozinski ([@GalRogozinski](https://github.com/GalRogozinski)) | PQ Threshold Scheme Profile | Core | draft | none | 2026-12-26 |

**Summary**

Ethereum's post-quantum fork replaces BLS validator signatures with leanXMSS. SSV must still split one validator key between `n` operators so that any `t` of them can sign. This SIP fixes the scheme SSV uses for that: a leanXMSS key whose one-time secrets come from a replicated threshold PRF, following PRAWNS ([ePrint 2026/2142](https://eprint.iacr.org/2026/2142), Sections 3 and 5). A trusted dealer draws the PRF seeds and builds the key, as [PQ dealer key generation](./pq_dealer_keygen.md) specifies.

This SIP pins the leanXMSS version and defines the threshold PRF, the chain values, the public helper data, the key's Merkle tree, the randomizer rule, and what each operator holds for each SSV cluster shape. It states the security bounds against BLS, and how far existing proofs reach. File formats, signing and on-chain registration are separate SIPs.

*Two forks.* These SIPs name two Ethereum consensus-layer forks. **Heze** starts processing EIP-8483 PQ registrations; BLS still signs every duty. **Izar**, the fork after Heze, ends BLS signing: each registered validator's beacon-chain public key becomes its PQ public key. Izar is the fork that consensus-specs specify in `specs/izar/` (`IZAR_FORK_EPOCH`, not yet set) and that EIP-8483 calls "the migration fork". Between Heze and Izar, a registered validator has both keys. A bare "fork" is not used.

*Pinned Ethereum specifications.* Every consensus-specs fact in these SIPs is read at ethereum/consensus-specs commit `b7568632697193ad344fb4146e6596f7c37fc225` (`master`, committed 2026-12-25), files `specs/heze/` and `specs/izar/`. EIP-8483 is read at ethereum/EIPs commit `7107043e221513e888054c266b6fb0b1b53b7c1d`. That consensus-specs commit links an older EIP-8483 revision (`03b1c726`, with 36-byte keys), but its code follows the 80-byte layout of the newer text. Read but not relied on: EIP-8394 as merged (ethereum/EIPs commit `98ec91fba9f2cd5226293c20b9a08dfb13d701b1`) and as revised in open ethereum/EIPs PR 12968 (head `d5a394b68763d97ac45eae32bcf81aede9b47e90`); see key-generation SIP, *Validators created after Izar*.

**Rationale & Design Goals**

In priority order:

1. **Unchanged verification.** Every signature the cluster makes is a plain leanXMSS signature that consensus clients and the EIP-8483 verifier contract accept unchanged. The chain must not learn that a key is distributed.
2. **Hash-only.** Keccak-256, SHA-256 and HKDF, as leanXMSS and its tooling already use. No lattice, curve or group assumption.
3. **Every SSV cluster shape.** 3-of-4, 5-of-7, 7-of-10 and 9-of-13, with the thresholds SSV uses for BLS today.
4. **Signing without MPC.** Signers evaluate their PRF shares locally. The signing protocol is a later SIP.
5. **Close to an existing implementation.** Where nothing argues otherwise, this profile uses the byte layouts of ObolNetwork's tlxmss (commit `c0024d2`), so its code and test vectors can serve as a cross-check. Nothing here depends on tlxmss: the profile is complete without it.

*Rejected alternative: splitting the staker's EF key.* An earlier draft also masked chain position 0 (`y_0 ⊕ F`), so the dealer could split a key that the Ethereum Foundation deposit tool had already built. That keeps the EF tool's public key and allows dealing it again to a new cluster. It was dropped: it needs the full `2^32`-leaf key first (about 15 hours per CPU core), adds 1,600 bytes of helper data per leaf, leaves the staker's keystore as a second complete secret, and has no proof of its own.

**Specification**

*Notation.* `‖` is concatenation. `BE_k(x)` is `x` as `k` bytes, big-endian. `Keccak256` is the original Keccak (Ethereum's), `Trunc20(x)` the first 20 bytes of `x`, `⊕` bytewise XOR. Operator indices are `0 … n-1`: the cluster's operator IDs sorted in increasing order, operator `j` having the `j`-th smallest ID.

*leanXMSS version.* This profile is `ssv-prawns-v0`. It uses leanXMSS as specified in `formal/Scheme/Spec.lean` of [ethereum/lean-xmss](https://github.com/ethereum/lean-xmss) at commit `627950c605b243fa4abbf5942ec8037e30951586`, the version [ERC-8519](https://eips.ethereum.org/EIPS/eip-8519) pins (leanVM `bindings-v0.25.0`):

| Name | Value |
|------|-------|
| `N` | 20 bytes per hash value |
| `V` | 80 chains |
| `W` | 4 positions per chain, `0 … 3` |
| `T` | 160, the target sum of the 80 digits |
| `H` | 32, tree height |
| public key | 40 bytes, `P ‖ root` |
| message | 40 bytes |
| signature | 2,264 bytes: `BE_4(e) ‖ R ‖ 80 chain values ‖ 32 path nodes` |

Implementations MUST refuse any other version. leanXMSS changed several times in 2026; a new version gets a new profile name (`ssv-prawns-v1`, …) and is never mixed with this one.

The public-key byte order and the leaf-index byte order both changed between versions. leanVM `bindings-v0.24.0-beta.1` uses `root ‖ P` and a little-endian leaf index. From `bindings-v0.25.0` the key is `P ‖ root` and the index is big-endian, as the pinned `Spec.lean`, ERC-8519 and [EIP-8483](https://eips.ethereum.org/EIPS/eip-8483) state. A wrong order fails every verification silently, so an implementation MUST check itself against the pinned specification's test vectors before use.

The pinned Ethereum specifications agree with this pin on the wire format. consensus-specs delegate signing and verification to `py-lean-pq==0.26.0`; `XMSSPubkey` is "the public parameter followed by the Merkle root", `XMSS_SIGNATURE_SIZE` is 2,264 and the signed message is 40 bytes. The leaf index is big-endian both in the signature bytes and in the hashed inputs, in the pinned `Spec.lean` (`be 4 e`) and in EIP-8483; the consensus-specs text does not state it. EIP-8394, in both its merged text and PR 12968, describes the leaf index in the signature bytes as little-endian, which conflicts with both; that is not settled upstream. EIP-8483 now pins lean-xmss tag `v0.2` (commit `85ea0cc29991a8fd3a25fc9ccba0f1282253f468`). Its `Spec.lean` differs from this pin only in key generation, which gains keys pruned to the leaf indices below `2^b` with type-8 surrogates; `sign` and `verify` produce and accept the same bytes. It also states that "A key over any other set of leaf indices is not a leanXMSS key, and no theorem covers it", which includes the dealt-range keys of this profile.

Functions used from the pinned specification:

- `adrs(typ, keypair, w2, w3) = BE_1(0) ‖ BE_8(0) ‖ BE_1(typ) ‖ BE_4(keypair) ‖ BE_4(w2) ‖ BE_4(w3)`, 22 bytes.
- `Th(P, A, x) = Trunc20(Keccak256(P ‖ A ‖ x))`.
- Chain step of chain `i` of leaf `e` from position `p`: `step(e, i, p, y) = Th(P, adrs(0, e, i, p), y)`.
- Leaf hash of leaf `e`: `Th(P, adrs(1, e, 0, 0), top_0 ‖ … ‖ top_79)`, where `top_i` is position 3 of chain `i`.
- Tree node `j` at height `z ≥ 1`: `Th(P, adrs(2, 0, z, j), left ‖ right)`.
- The message digest, the codeword (the digits of the digest, which must sum to `T`), and verification.

leanXMSS uses address types 0, 1, 2, 5, 8 and 9. This profile adds five types that leanXMSS does not use:

| Type | Name | Use |
|------|------|-----|
| 16 | `SURROGATE` | tree node with no dealt leaf beneath it |
| 17 | `COMMIT` | randomizer commitment |
| 18 | `GRIND` | start of the randomizer search |
| 19 | `PRF_CHAIN` | PRF point of a chain value |
| 20 | `PRF_RAND` | PRF point of a randomizer value |

*Cluster shapes.* A cluster has `n = 3f + 1` operators and threshold `t = 2f + 1`:

| Shape | `n` | `t` | `f` |
|-------|-----|-----|-----|
| 3-of-4 | 4 | 3 | 1 |
| 5-of-7 | 7 | 5 | 2 |
| 7-of-10 | 10 | 7 | 3 |
| 9-of-13 | 13 | 9 | 4 |

Any other `(n, t)` MUST be refused.

*Terms.* A term is a set of `t − 1` operator indices. Write a term as the integer `Σ 2^j` over its members `j`; terms are numbered `0, 1, …` in increasing order of that integer. For 3-of-4 the order is `{0,1}, {0,2}, {1,2}, {0,3}, {1,3}, {2,3}`. This is not the lexicographic order of the sorted index lists, which would put `{0,3}` third; tlxmss uses the integer order too. Each term `T` has a secret 32-byte seed `k_T`. Operator `j` holds `k_T` for every term with `j ∉ T`, which is `C(n − 1, t − 1)` seeds, kept in term order. Any `t` operators together hold every seed; any `t − 1` operators miss the seed of the term that is exactly their set.

*Pair keys.* Each unordered pair of operators `{i, j}` has a secret 32-byte key `K_{ij}`, held by `i` and `j`. Pair keys mask signing shares (PRAWNS Section 5.1); the signing SIP defines their use.

*The threshold PRF.* Let `tag(s)` be the ASCII string `s`, longer than 20 bytes and with no zero byte, padded on the right with `_` (0x5F) to 32 bytes. A `Th` input has a zero byte at offset 20, where its address starts, and a tag block has none, so no other hash input can start with a tag block. Then

```
F(x) = ⊕ over all terms T of Trunc20(Keccak256(tag("ssv-prawns-v0-prf") ‖ k_T ‖ x))
```

PRF points are addresses: `x = adrs(19, e, i, p)` for position `p` of chain `i` of leaf `e`, and `x = adrs(20, e, 0, 0)` for the randomizer value of leaf `e`.

*Chain values.* For a dealt leaf `e` and chain `i`:

```
y_{i,0}   = F(adrs(19, e, i, 0))
y_{i,p+1} = step(e, i, p, y_{i,p})            for p = 0, 1, 2
```

*Helper data.* The public helper table holds, for each dealt leaf `e` and chain `i`:

```
m_{i,1} = y_{i,1} ⊕ F(adrs(19, e, i, 1))
m_{i,2} = y_{i,2} ⊕ F(adrs(19, e, i, 2))
top_i   = y_{i,3}
```

and, for each dealt leaf, the randomizer commitment

```
ρ_e = F(adrs(20, e, 0, 0))
c_e = Th(P, adrs(17, e, 0, 0), ρ_e)
```

A signature with digit `p` at chain `i` reveals `y_{i,p}`. Signers reconstruct `F(adrs(19, e, i, p))`: at `p = 0` that is `y_{i,0}` itself, and at `p = 1, 2` it unmasks `m_{i,p}`. Position 3 is `top_i`, in clear.

*Tree.* A key covers a set of *dealt* leaves: 1 to 16 disjoint ranges `[first, last]` of leaf indices. The tree has height 32. Its node `(z, j)`, for height `z` and index `j`, is:

- if no dealt leaf lies in `[j·2^z, (j+1)·2^z − 1]`: the surrogate `Th(P, adrs(16, 0, z, j), "")`, a hash of `P` and the address alone;
- else at `z = 0`: the leaf hash of leaf `j`;
- else: `Th(P, adrs(2, 0, z, j), node(z−1, 2j) ‖ node(z−1, 2j+1))`.

`root` is node `(32, 0)`. The authentication path of leaf `e` is node `(z, (e >> z) ⊕ 1)` for `z = 0 … 31`. A path holds only leaf hashes of dealt leaves, inner nodes and surrogates, so anyone with the helper table can compute it. A leaf outside the dealt ranges cannot be signed: its place in the tree is a surrogate, and a signature there would need a `Th` second preimage.

Surrogates use type 16, not leanVM's own pruned-tree type 8, because leanVM derives its type-8 nodes from the secret seed `S`, which no operator holds. An SSV key's root therefore differs from what leanVM would compute for the same leaves; verification is unaffected, since it only hashes up the path.

*Randomizer.* leanXMSS searches for a randomizer `R` whose message digest is a codeword. A threshold key has no single holder of a randomizer secret, so the search starts from `ρ_e`:

```
R_0 = Trunc20(Keccak256(P ‖ adrs(18, e, 0, 0) ‖ ρ_e ‖ m))
```

`R` is `R_0 + c` (as 160-bit big-endian integers, mod `2^160`) for the least `c` in `0 … 2^32 − 1` whose digest is a codeword. If no such `c` exists, the search fails: that leaf cannot sign that message, and signers MUST NOT use the leaf for any other message. The chance of a failure is negligible for these parameters, but every signer MUST apply the same cap of `2^32` trials, or one signer would fail where another succeeds. Every signer that holds `ρ_e` finds the same `R`, so the same message at the same leaf always gives the same signature. Signers MUST check `ρ_e` against `c_e` before using it. Verification accepts any `R`.

*Hash input lengths.* Every hash input of this profile has a fixed length:

| Input | Bytes |
|-------|------:|
| `Th`: chain step, commitment | 62 |
| `Th`: surrogate | 42 |
| `Th`: tree node | 82 |
| `Th`: leaf hash | 1,642 |
| PRF term | 86 |
| randomizer start `R_0` | 102 |
| leanXMSS first randomizer, message digest | 116, 124 |

A later SIP that adds a hash input MUST give it a tag block or an address type of its own.

*What a share is.* Operator `j`'s share of a key is `(n, t, j)`, its `C(n − 1, t − 1)` term seeds, its `n` pair-key slots (zero at `j`), and the key's VRF seed. Its format is the formats SIP's. The share holds no leaf data; the leaves it signs at are those in the helper table.

*Per-shape figures.* `F` at one point costs `C(n, t − 1)` Keccak-f permutations. A dealt leaf needs 241 points (80 × 3 chain values and one randomizer).

| Shape | Terms | Seeds per operator | Share size | Keccak-f per dealt leaf | Same, for `2^18` leaves |
|-------|------:|-------------------:|-----------:|------------------------:|------------------------:|
| 3-of-4 | 6 | 3 | 256 B | 1,446 | 3.8 × 10⁸ |
| 5-of-7 | 35 | 15 | 736 B | 8,435 | 2.2 × 10⁹ |
| 7-of-10 | 210 | 84 | 3,040 B | 50,610 | 1.3 × 10¹⁰ |
| 9-of-13 | 1,287 | 495 | 16,288 B | 310,167 | 8.1 × 10¹⁰ |

Share size counts term seeds, `n` pair-key slots and the VRF seed, 32 bytes each, without headers or encryption. The helper table is 4,820 bytes per dealt leaf at every shape. `2^18` leaves is a comparison point only: the leaf count an SSV validator needs is not computed yet. At an assumed `10^7` permutations per second per core (not measured), the `2^18` column takes about 40 s, 4 min, 22 min and 2.3 h on one core, and the work parallelizes fully across leaves. Signing work per signer grows with its seed count the same way. The 9-of-13 row is the one to watch: its share is 64 times the 3-of-4 share.

**Security Considerations**

*Thresholds.* Two attacks matter, with different bounds.

- *Key theft.* Signing at a leaf no honest operator has signed at needs `F` there, which needs every seed. `t − 1 = 2f` operators miss one seed. Same as BLS.
- *Equivocation at a leaf.* A leaf that signs two different messages lets anyone forge at it (see below). An honest operator releases signing shares for at most one message per leaf, and only after an agreement certificate from `Q ≥ t` operators. Two certificates for different messages share at least `2Q − n` operators, who must all be corrupt. The cluster tolerates `min(t − 1, 2Q − n − 1)` corrupt operators against forgery. With `Q = t = 2f + 1`, SSV's QBFT quorum, that is `f`, where BLS tolerates `2f`. A larger `Q` raises it at the cost of liveness: 5-of-7 with `Q = 6` tolerates 4. The signing SIP fixes `Q`; the table is for `Q = t`.

| Shape | BLS forgery needs | leanXMSS forgery needs |
|-------|------------------:|-----------------------:|
| 3-of-4 | 3 | 2 |
| 5-of-7 | 5 | 3 |
| 7-of-10 | 7 | 4 |
| 9-of-13 | 9 | 5 |

*Cost of a forgery after equivocation.* With two messages at one leaf, a forgery at that leaf costs about `2^72` Keccak-f calls (median; `2^62` for the easiest of 400 leaves), and about `2^49` with three, per ethstaker-deposit-cli's [leaf reuse analysis](https://github.com/ethstaker/ethstaker-deposit-cli/blob/main/docs/src/leanxmss_leaf_reuse.md) for these parameters. A cluster MUST treat any leaf signed twice as a key compromise.

*Lost signing records.* An operator that loses its record of signed leaves cannot keep the one-message-per-leaf rule, and counts as corrupt until it recovers. Leaf records are the signing SIP's.

*The dealer and the master seed.* The dealer holds every seed while it runs, and the staker may keep the master seed they derive from (key-generation SIP). A kept master seed signs at every leaf, so a stolen one is worse than a stolen BLS keystore: signing at a leaf the cluster also signs at is leaf reuse. The bounds above hold against operators only.

*The VRF seed.* Every share holds the VRF seed in clear, so any one operator can compute the validator's RANDAO reveal for any slot in advance. Under BLS this needed `t` operators. Safety is unaffected: the reveal is fixed by the VRF root registered through EIP-8483, and one operator learning it early gains the lookahead a solo validator already has.

*What is proved, and what is not.* PRAWNS proves its replicated PRF secure (Theorem 5.1) and its threshold one-time signature for Winternitz chains (Theorem 3.1). tlxmss has machine-checked Lean proofs (`formal/`, commit `c0024d2`) of strong unforgeability (`stronglyUnforgeable`: against `t − 1` adaptively corrupted operators, bound `(q + slack) / 2^127` in the random-permutation model) and of signing correctness, for its trusted dealer. Those proofs are about a different scheme from this profile, and they do not transfer:

| | Lean model (tlxmss `formal/ThresholdLeanXmss`) | This profile |
|---|---|---|
| Committee | `n = 2t − 1` only. Its README: "No theorem covers another committee than `n = 2t − 1`" | `n = 3f + 1`, `t = 2f + 1`: no SSV shape is covered |
| leanXMSS | earlier two-layer version: top and bottom trees of `2^16` keys, 58 chains, 16-byte values | `bindings-v0.25.0`: one tree of height 32, 80 chains, 20-byte values |
| Tree | full trees; "No theorem covers the pruned keys" | dealt ranges with surrogates |
| PRF tag and points | `"thlxmss-prf"`, 16-byte points | `"ssv-prawns-v0-prf"`, 22-byte addresses |
| Randomizer commitment | modelled; the README notes the check "has no published source" | the same check |
| Agreement on the message | assumed: the first round-1 request at a leaf locks its message for every honest operator | the same assumption, which the signing SIP's agreement step must provide |
| Network | assumed synchronous rounds and private authenticated links | the signing SIP's |
| Code | the README states that no theorem shows the Lean model and the Rust code compute the same values | — |

What carries over is the structure of the argument: one secret seed per `(t − 1)`-set, masked chain values, a committed randomizer. This profile's committee shapes, parameter set and tree are outside every existing proof. That `f` is the forgery bound depends on the agreement assumption, which the proofs assume and do not provide. A review by cryptographers of exactly these gaps is a precondition for this SIP leaving draft.

*Differences from tlxmss.* The tlxmss Rust code at `c0024d2` was compared with this profile:

| Point | tlxmss | This profile | Kind |
|---|---|---|---|
| leanXMSS version | `bindings-v0.24.0-beta.1` | `bindings-v0.25.0` | version: ERC-8519 pins 0.25 |
| Public key | `root ‖ P` | `P ‖ root` | version |
| Leaf index in signatures | little-endian | big-endian | version |
| PRF tag | `"tlxmss-prf"` | `"ssv-prawns-v0-prf"` | deliberate: SSV's own domain |
| Dealer seeds | random | derived from a master seed | deliberate: the staker may keep the master seed |
| VRF seed | none | in every share | deliberate: EIP-8483 registers a VRF root |
| Shapes | any shape for signing; its dealer helper fixes `t = ⌈n/2⌉` | the four SSV shapes | deliberate |

Address types 16 to 20, term order, chain values, helper-table rows, the commitment, the randomizer start and the surrogate tree are the same as tlxmss's.

*Version drift.* leanXMSS is not final. A key generated under one profile is never signed with another's code.

**Requirements on later SIPs**

The following requirements bind SIPs not yet written. Items 1 to 7 come from a security review of these drafts; item 8 is a design decision.

*Registration SIP:*

1. Each registration publishes one `table_hash`, and each operator checks its own envelope's clear `table_hash` against it. Otherwise a dealer can give two operators two tables with the same tops and different masks, and both pass every check.
2. One PQ public key maps to one SSV validator, across current and removed registrations. One key in two clusters lets two committees sign different messages at one leaf, which enables forgery: worse than the BLS duplicate-share case. EIP-8483 does not prevent this: its contract "does not check that either BLS public key belongs to a validator", and its *Reusing a leaf for proofs of possession* section leaves leaf reuse to tooling and requires "separate leanXMSS keys per network and per validator". This holds for both kinds of validator label (key-generation SIP). A conforming dealer never reuses a key, since `ctx` includes the label: the BLS public key of a migrating validator, or a fresh random salt for one created after Izar. SSV cannot assume every dealer conforms. For validators created after Izar, consensus-specs at `b7568632` treats a deposit to an existing key as a top-up (`apply_pending_deposit`). That keeps one beacon-chain validator per key, not one SSV registration per key. For migrating validators, `process_validator_pq_registration_request` in the Heze spec ignores a registration whose first 40 bytes another validator has already registered. Neither rule covers SSV registrations, so this requirement stays.
3. A failed check that only the receiving operator can run (an acceptance check, or a setup step: table fetch, table checks, VRF root) leaves the validator in that node's registry without a usable share. The node never drops the validator: otherwise validator counts diverge between nodes, and a node then rejects messages its peers relay. Fetching a helper table of about 1.26 GB off chain can fail with no attacker.

*Signing SIP:*

4. No PQ signature with a key before its Ethereum match (registered key and VRF root, key-generation SIP) passes and its setup is complete. Between Heze and Izar the PQ shares sign nothing: BLS shares sign every duty, and the only PQ signature in that window is the dealer's proof of possession. The first PQ duty comes at Izar.
5. A signing share that fails the `top` or commitment check MUST NOT lower any peer's score: the fault cannot be attributed to one operator.
6. No message-validation REJECT may depend on a locally counted validator set.
7. The SIP states when a combined value is revealed relative to the `top` check.

*Registration and fork-transition SIPs:*

8. SSV identifies a validator by the public key the beacon chain uses for it, so SSV and Ethereum never name one validator differently. This gives three periods:
   - *Before the validator registers a PQ key*: the BLS public key only.
   - *From its EIP-8483 registration (from Heze on) to Izar*: the beacon chain still names it by the BLS public key, and BLS still signs its duties. Its PQ public key is registered alongside. SSV holds both keys for it, and both BLS shares and PQ shares. The BLS public key is the identifier; the PQ public key is known and paired with it.
   - *From Izar on*: the PQ public key.

   At consensus-specs at `b7568632`, `upgrade_validators_to_izar` in `specs/izar/fork.md` gives each validator an eligible registration's key and VRF root, at the same validator index. A registration is eligible only if it is for the validator itself (not a consolidation into another validator) and its latest write is at or before the finalized slot at the upgrade. Each validator without one gets a key derived from its BLS public key (`compute_legacy_xmss_pubkey`), and `initiate_legacy_validator_exits` exits it at the Izar fork epoch unless it is slashed or already withdrawable. A consolidation source is consolidated into its target at the upgrade and exits the same way. No one can sign with that derived key, and anyone can compute it, so SSV MUST treat such a validator as exited. The validator index does not change at Izar, and the PQ registration, which the `heze` spec stores by validator index, pairs the two keys, so either can carry the transition. How the contract and node storage move to the new key is left to those SIPs. The validator label in `DealContext` is not SSV's identifier: it is an input to key derivation (key-generation SIP).
