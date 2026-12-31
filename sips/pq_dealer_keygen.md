| Author | Title | Category | Status | Dependency SIP | Date |
|--------|-------|----------|--------|----------------|------|
| Gal Rogozinski ([@GalRogozinski](https://github.com/GalRogozinski)) | PQ Dealer Key Generation | Core | draft | [PQ Threshold Scheme Profile](./pq_threshold_profile.md), [PQ Share and Helper Table Formats](./pq_share_formats.md) | 2026-12-26 |

**Summary**

A tool run by the staker, the *dealer*, creates a post-quantum validator key for an SSV cluster, as ssv-keys does for BLS keys today. It derives every secret of the key from one master seed, builds only the leaves the cluster will sign at, and writes one encrypted share per operator, one public helper table, and the data that registers the key on Ethereum. It covers both kinds of validator: one that has a BLS key and migrates through [EIP-8483](https://eips.ethereum.org/EIPS/eip-8483), with a proof of possession, and one created after Izar, which has no BLS key (profile, *Two forks*). The staker submits the registration the same way as with the Ethereum Foundation's deposit tool.

The staker decides whether to keep the master seed or erase it. Distributed key generation, resharing and signing are later SIPs.

**Rationale & Design Goals**

- **Same trust model as ssv-keys.** The staker runs the dealer and holds every secret while it runs. Afterwards the staker keeps or erases the master seed. Both paths are specified.
- **A native threshold key.** The key's chain starts are outputs of the threshold PRF, as PRAWNS defines its dealer. No full `2^32`-leaf key is built, and nothing depends on an existing EF keystore. The [profile](./pq_threshold_profile.md) explains why splitting an EF key was rejected.
- **Bounded work.** The dealer hashes only the dealt leaves; everything else in the signing tree is a surrogate node. The VRF tree is the exception: see step 4.
- **Deterministic.** The same master seed and the same inputs give the same `pubkey`, `vrf_root`, share bundle plaintexts, helper table and proof of possession, byte for byte. Envelopes are not reproducible (KEM randomness and a random nonce), and neither are the timestamps in file names and the deal record. A staker who kept the seed can rebuild a lost share. Different inputs give a different key, so one master seed can never produce two deals that sign at the same leaf of one key.
- **Reuse EF outputs.** The registration data follows EIP-8483 and the EF deposit tool's output file; the VRF root follows consensus-specs.

**Specification**

Terms, `F`, addresses, chain values, helper data, the tree and the randomizer rule are those of profile `ssv-prawns-v0`. File formats are those of the [formats SIP](./pq_share_formats.md).

*Inputs.*

| Input | Source |
|-------|--------|
| Master seed: 32 bytes | drawn by the dealer from a cryptographically secure random source, or read from the staker's master keystore (formats SIP). It MUST be uniformly random: never derived from a password, a mnemonic or any other low-entropy source, because step 1 uses it directly as an HKDF pseudorandom key (RFC 5869, Section 3.3) |
| `chain_id` | the network |
| Validator label (formats SIP): for a validator that migrates through EIP-8483, its 48-byte BLS public key; for a validator created after Izar, a 48-byte random salt | the staker gives the BLS public key. The dealer draws a new salt, or, on a rerun, reads it from the deal record |
| Cluster: sorted operator IDs, threshold, each operator's current encryption key ([Operator PQ Encryption Keys](./pq_operator_encryption_keys.md)) | SSV network |
| Dealt leaf ranges: 1 to 16 disjoint ranges `[first, last]` | the staker, from the signing SIP's leaf layout |

The dealer MUST refuse a cluster whose `(n, t)` is not one of the profile's four shapes or that repeats an operator ID, and MUST refuse leaf ranges that are not canonical (formats SIP).

*Deal context.* `ctx = hash_tree_root(DealContext)` (formats SIP), over the profile name, `chain_id`, the validator label, the operator IDs, `t` and the leaf ranges. Every secret depends on `ctx`, so changing any input gives an unrelated key. Every field of `DealContext` is public. The master seed is the only secret input.

*BLS keys.* "BLS key" in these SIPs always means the BLS *public* key. The dealer never takes a BLS secret key, and the migration does not need one: EIP-8483 authorizes a registration by the execution address in the withdrawal credentials, and the only signature it checks is the proof of possession by the new key.

*The label is not SSV's identifier.* The label is an input to key derivation only. SSV names a validator by the key the beacon chain uses (profile, *Requirements on later SIPs*, item 8): the BLS public key until Izar, with the PQ public key paired with it from its EIP-8483 registration on, and the PQ public key from Izar on. A migrating validator's label still holds its BLS public key after Izar, because that key is in the EIP-8483 proof-of-possession message, which is Ethereum's own binding of the two keys. It does not mean SSV keeps naming the validator by its BLS key.

*Why a salt, and not an index.* One master seed may serve several deals. Two `LABEL_SALT` deals from one seed, with the same cluster and leaf ranges, need different labels, or they give one key to two validators. An index would make the staker track which indexes a seed has used, and a reused index gives exactly that duplicate. A random salt needs no state. It must be kept to rerun a deal, and it is: the deal record, every share bundle and the helper table carry the full `DealContext`.

*Procedure.*

1. **Derive the secrets.** With `HKDF-Expand` over SHA-256 ([RFC 5869](https://www.rfc-editor.org/rfc/rfc5869)), taking the master seed as the pseudorandom key, and `L = "ssv-prawns-v0"`:
   - `P = HKDF-Expand(master, L ‖ "/P" ‖ ctx, 20)`
   - `k_T = HKDF-Expand(master, L ‖ "/term" ‖ ctx ‖ BE_4(T), 32)` for every term number `T`
   - `K_{ij} = HKDF-Expand(master, L ‖ "/pair" ‖ ctx ‖ BE_1(i) ‖ BE_1(j), 32)` for every pair `i < j`
   - `vrf_seed = HKDF-Expand(master, L ‖ "/vrf" ‖ ctx, 32)`

   The four `info` strings differ in label and in length (47, 49, 52 and 54 bytes), so no two derivations share an input.
2. **Chain values and helper data.** For every dealt leaf `e`: compute `y_{i,p}`, `m_{i,1}`, `m_{i,2}`, `top_i`, `ρ_e` and `c_e`, as the profile defines.
3. **Tree.** Compute every leaf hash from the `top` values, then the tree as the profile defines, with surrogates for every subtree without a dealt leaf. `pubkey = P ‖ root`.
4. **VRF root.** `vrf_root = compute_vrf_root(vrf_seed)` as consensus-specs define it (`specs/izar/validator.md`, *VRF tree*, at the pinned commit; profile, *Two forks*). That is a full tree of depth `VRF_TREE_DEPTH = 32`, about `2^33` SHAKE256 calls (not measured here). It is the same work the EF deposit tool does for a solo key, and it does not depend on the cluster shape or the dealt leaves.
5. **Proof of possession.** The *registration leaf* is the first leaf of the first dealt range. For a `LABEL_SALT` deal, skip this step: nothing is signed (*Validators created after Izar*). For a `LABEL_BLS_PUBKEY` deal, sign the EIP-8483 proof-of-possession message for `chain_id`, the BLS public key in the label, and `pubkey` at that leaf, with chain values from `F`, the randomizer rule of the profile and the path from step 3. If the randomizer search fails (negligible chance), abort with no output; the staker must choose other leaf ranges, which gives a new key. Verify the signature with an independent leanXMSS verifier at the pinned version; on failure, abort with no output.
6. **Self-check.** For at least 16 points, spread over the dealt leaves and including some randomizer points: for every set of `t` operators, combine `F` from the term seeds that set's shares hold, and compare with the value used in step 2. A mismatch MUST abort with no output. This catches a share built with the wrong seeds. It does not check the helper table, which step 3 binds to `pubkey`.
7. **Outputs.** Write the helper table and compute its `table_hash`. For each operator, build its share bundle and encrypt it to the operator's encryption public key. Write the registration data for the label's kind.
8. **Erase.** Overwrite in memory, then drop: every `k_T`, `K_{ij}`, `vrf_seed`, every `y` and `ρ`, and the master seed unless the staker keeps it (*Erasure policy*). Nothing secret is written to disk except the encrypted shares and, if kept, the encrypted master keystore.

*Outputs.*

- One encrypted share bundle per operator.
- The helper table.
- The registration data. For `LABEL_BLS_PUBKEY`: the 2,394-byte EIP-8483 registration calldata `validator_pubkey ‖ pq_data ‖ sweep_threshold ‖ signature`, where `validator_pubkey` is the label's BLS public key and `pq_data = pubkey ‖ vrf_root`. It is written in the file layout ethstaker-deposit-cli uses for its `pq-registration` output (`pq_registrations/pq_registration_data-<timestamp>.json`), so stakers have one submission flow. The `sweep_threshold` is the staker's; the proof of possession does not sign it. For `LABEL_SALT`: `pubkey` and `vrf_root`, the values a deposit after Izar carries (*Validators created after Izar*).
- A deal record: the full `DealContext` (so the label too), `ctx`, `pubkey`, `table_hash`, date. It holds no secret.

*Erasure policy.* The dealer MUST ask the staker to choose, and MUST NOT choose by default without saying so:

- **Keep.** The dealer writes the master seed to a master keystore (formats SIP), encrypted under the staker's password. With it the staker can rebuild any share of this deal, for example after more than `n − t` operators lose theirs, by re-running the dealer with the same inputs. A kept master seed can also sign at every leaf. The staker MUST NOT sign outside the cluster at a dealt leaf. A thief of the master keystore and its password can sign anything, and signing at a leaf the cluster also uses is leaf reuse (profile, *Security Considerations*). This is the ssv-keys model, where a kept BLS keystore also signs everything.
- **Erase.** The dealer keeps the master seed only in memory and drops it at step 8. After the deal no one but a quorum of operators can sign. A lost share can then be replaced only by a new key.

The dealer cannot verify an erasure and does not claim to.

*The dealt set is final.* `leaf_ranges` is in `ctx` and the root commits to exactly the dealt leaves, so a key can never get more leaves. How many leaves to deal is a decision the staker makes once, for the life of the key; it sets the helper table's size (4,820 bytes per leaf).

*Changing operators.* A key belongs to one cluster. Shares of a deal stay valid for its leaves forever: a new deal does not revoke them. Changing operators therefore means a new key: a new deal (any new input changes `ctx`) and a new EIP-8483 registration, which replaces the old one until Izar. At the pinned consensus-specs, only a registration whose latest write is finalized at the upgrade counts, and a later write replaces an earlier finalized one, so a replacement made too close to Izar leaves the validator with its derived key, and it is exited. After Izar, the only way is to exit the validator. Resharing among a new operator set is a later SIP.

*Validators created after Izar.* A validator created between Heze and Izar deposits with a BLS key and registers through EIP-8483 like any other, so it is a `LABEL_BLS_PUBKEY` deal. A BLS deposit still pending at Izar for a validator that does not exist yet creates a validator that is exited at once (`process_legacy_deposits` in `specs/izar/fork.md`); after Izar, a deposit naming a BLS key is ignored (`process_deposit_request`). At the pinned consensus-specs (profile, *Two forks*), a validator created after Izar registers its key only by a deposit, which carries no signature by the new key:

- Its 48-byte `pubkey` field is `XMSS_DEPOSIT_PREFIX ‖ pubkey` (`compute_deposit_pubkey`), and its `signature` field is `vrf_root` followed by 56 zero bytes (`compute_deposit_vrf_root` reads the first 40). The spec notes that "Deposits carry no signature, so a deposit for a new validator is not verified".
- The first deposit for a key creates the validator with that deposit's withdrawal credentials, whose last 20 bytes become its execution address; a later deposit for the key tops it up (`apply_pending_deposit`). Anyone who learns `pubkey` and `vrf_root` before the staker's deposit lands can therefore create the validator first with other withdrawal credentials. The [registration SIP](./pq_registration.md) handles this: the staker registers on SSV only after the deposit has been processed, and nodes sign only if the validator's execution address is the one the SSV registration names (its *Order of registrations* and *Ethereum match*).

The EIP-8205 preregistration, present in earlier drafts of the spec, is not in the pinned commit. consensus-specs PR 6056 ("Remove EIP-8205 preregistrations", merged 2026-12-22) removed it because "The new deposit contract will handle this".

*Open: EIP-8394, a deposit with a proof of possession.* EIP-8394 ("Post-quantum-ready deposit contract") would replace the unsigned deposit with one that carries a leanXMSS proof of possession by the new key, verified by the contract and then discarded. It is not in the pinned consensus-specs, and it exists in two states:

- *As merged* (ethereum/EIPs commit `98ec91fb`, 2026-12-14): the proof signs `chain_id`, the key, the VRF data and the withdrawal credentials, not the amount. It still uses an older leanXMSS parameter set (36-byte keys, 72 chains, 1,894-byte signatures, 36-byte messages) and has no registry.
- *As revised in open ethereum/EIPs PR 12968* (head `d5a394b6`, updated 2026-12-23): current parameters (40-byte key, 80 chains, 2,264-byte signature). The deposit record is `pubkey ‖ vrf_material ‖ withdrawal_credentials ‖ sweep_threshold ‖ amount` (40, 40, 32, 8 and 8 bytes). The proof signs `keccak256(POP_DOMAIN ‖ chain_id ‖ CREDENTIAL_DEPOSIT_CONTRACT_ADDRESS ‖ first 120 bytes of the record)` padded with 8 zero bytes; `amount` is not signed. A registry marks each key unused, occupied or preregistered. A direct deposit reverts on an occupied key. A *preregister* call stores the proof with zero value on an unused key, and a *finalize* call lets any caller fund it. A top-up needs an occupied key and cannot create a validator. Keys of EIP-8483 registrations forwarded from Heze until Izar are marked occupied, and stay occupied even if superseded. The PR asks for feedback on that cutoff and handoff.

Its stated purpose is the front-running above: with the withdrawal credentials signed, publishing `pubkey` early no longer lets a third party set them, and under PR 12968 the registry also stops a deposit from silently becoming a top-up. If EIP-8394 does not ship in a form that binds the withdrawal credentials, the gap above stays, and the registration SIP must close it, for example by not publishing a key before its deposit lands.

If it ships as in PR 12968:

- A `LABEL_SALT` deal has a proof of possession at its registration leaf, signed by the dealer as in step 5. The registration leaf no longer stays unused.
- By the rule below, `withdrawal_credentials` and `sweep_threshold` join the `LABEL_SALT` label: they are signed and not in `DealContext`. `pubkey` and `vrf_material` come out of the deal, and `chain_id` is in `DealContext`. `POP_DOMAIN` and `CREDENTIAL_DEPOSIT_CONTRACT_ADDRESS` are constants of the EIP version (the address is an EIP-7997 `CREATE2` address, the same on every chain), so they follow from the pinned version and need not be in the label. The salt is still needed: one staker can make two validators with the same credentials, cluster and leaf ranges from one master seed.
- `amount` is not signed, so the dealer need not know it.
- Preregister then finalize fits SSV: the dealer's proof goes on chain with zero value before any ETH moves, and anyone can fund it.
- Test-signature options A and B would then exist for `LABEL_SALT` deals too, and option C would cost a leaf for them.
- The Ethereum match for a `LABEL_SALT` deal reads the deposit request or the registry.

So at that commit the new key signs nothing when it registers, and the registration leaf of a `LABEL_SALT` deal stays unused. It is still reserved and never signs a duty, so both kinds follow one rule. If a later consensus-specs version has the new key sign at registration, every field of that message not already in `DealContext` or fixed by the pinned specification version MUST be added to the `LABEL_SALT` label. Otherwise a rerun with the same seed and salt but, say, other withdrawal credentials would sign a second message at the registration leaf. This is the reason the BLS public key is the label of a migrating validator: it is in the EIP-8483 message.

*Open question: output file after Izar.* No Ethereum Foundation tool output for deposits after Izar was found to follow. Until one exists, this SIP fixes only the values (`pubkey`, `vrf_root`), not a file layout. Not decided.

*Operator checks on receipt.* An operator handles a delivered share in two stages: cheap *acceptance checks*, then heavy *setup*. It MUST NOT fetch the helper table or start the VRF tree before every acceptance check has passed, so a bad share costs it no download and no tree.

*Acceptance checks*, in this order. A share that fails any of them is *refused*.

1. The envelope's clear fields: `operator_id` is the node's own, and `pubkey` and `table_hash` equal the PQ public key and `table_hash` that the SSV registration publishes for the validator (profile, *Requirements on later SIPs*, item 1).
2. Decrypt the envelope and run the formats SIP's decryption and bundle checks.
3. The node's operator ID is at `index` in `operator_ids`; `operator_ids` is the cluster the validator is registered to on SSV; `context.chain_id` is the node's own chain; the bundle's `pubkey` is the PQ public key of that SSV registration. For `LABEL_BLS_PUBKEY`, the label's value is the BLS public key of that validator, its identifier until Izar. A salt has nothing public to compare with: what binds a `LABEL_SALT` share to its validator is the envelope's associated data, which covers `pubkey`, and the Ethereum match below. The salt therefore need not be in the envelope's clear fields.
4. Record the registration leaf as used, so the node never signs there.

*Setup.* Work the operator needs in any case to sign and to produce VRF proofs, each ending in a comparison. A share that has passed acceptance but not finished setup is *accepted but not usable*.

1. Fetch the helper table, check `table_hash`, and run the formats SIP's table checks, which rebuild the tree from the `top` values and compare it with `pubkey`. The table is 4,820 bytes per dealt leaf, about 1.26 GB at `2^18` leaves; the rebuild is cheap. A failed fetch MAY be retried, from any source, since the table is checked against `table_hash`.
2. Build the VRF tree from `vrf_seed` and compare its root with `vrf_root`. This is the same full tree as step 4 of the dealer, about `2^33` SHAKE256 calls (not measured here), once per validator per operator. A mismatch cannot make the cluster sign anything wrong: the validator cannot produce valid RANDAO reveals, so it cannot propose. That is why it is setup and not an acceptance check.

Setup MUST be complete before the validator's first PQ duty: Izar for a migrating validator, activation for one created after Izar.

*Ethereum match.* Once the key is registered on Ethereum, check that the registered key and VRF root (the EIP-8483 `pq_data`, or the deposit's values) equal `pubkey` and `vrf_root` of the bundle.

A node MAY postpone setup until the Ethereum match passes. Each attempt to make an operator spend bandwidth and CPU then costs an Ethereum registration from the validator's withdrawal address. The cost is a later start: setup must still finish before the first PQ duty.

*Signing rule.* A node MUST NOT make any PQ signature with the key before the Ethereum match passes and setup is complete. The signing SIP enforces this. Between Heze and Izar the PQ key signs no duties at all.

*Failure.* A refused share, or an accepted share whose setup fails or is unfinished, leaves the validator in the node's registry without a usable PQ share; the node does not drop the validator (profile, *Requirements on later SIPs*, item 3). The two outcomes are distinct: a refused share is never used, while setup can be retried.

These checks bind the share to the public key. They cannot show that the masked values `m` decrypt to the key's chain values, because no single operator can compute `F`. A dealer that writes bad `m` values makes a cluster that fails to sign at those leaves; it cannot make the cluster sign something else, since each revealed value is checked against `top` before use.

An operator MUST key its leaf records by `(pubkey, leaf)`.

*Open question: owner binding.* `DealContext` names no SSV owner and no nonce, and the EIP-8483 proof of possession does not cover the SSV owner. Nothing therefore stops someone from copying a pending SSV registration of the key and submitting it from another account. Under BLS, the share signature over `owner:nonce` closed this, and every node could check it. Putting the owner in the envelope's clear fields and its associated data does not close it. Associated data authenticates a clear field only to a node that can decrypt. A copier who rewrites the clear owner field to their own address passes every node outside the cluster, while the cluster's operators fail to decrypt and refuse, so the verdicts split. A verdict shared by all nodes needs a check that every node can run. Not decided. The options:

- *Option 1: a proof of possession for the owner.* The validator's PQ key signs the owner's address, as the BLS share signature does today. The EIP-8483 message names no SSV owner, so this signature cannot use the registration leaf without signing two messages at one leaf. It needs its own reserved leaf, outside every `leaf_ranges` entry, which each operator records as used. Each SSV registration grows by 2,264 bytes, checked off chain by every node or on chain by a call to the verifier. At deal time the dealer signs it, since only a holder of every seed can. If the message also carried a nonce, each re-registration would need a new leaf and a holder of every seed, which an erased master seed rules out. A message with the owner only avoids that.
- *Option 2: bind the owner into `P`.* **This option needs review by cryptographers before it can be adopted.** Binding a value into `P` is not part of leanXMSS or PRAWNS, and no existing proof or implementation does it. It rests on treating SHA-256 as a random oracle independent of the scheme's Keccak permutation. The tlxmss Lean model samples `P` uniformly and independently, and a SHA-256 output keeps `P` outside the permutation. That is a modelling choice, not a requirement: leanXMSS itself derives `P` with SHAKE256 over the same permutation. The construction: in step 1, replace the derivation of `P` with
  - `p_salt = HKDF-Expand(master, L ‖ "/P-salt" ‖ ctx, 32)`
  - `P = Trunc20(SHA-256("ssv-prawns-v0/P" ‖ owner ‖ ctx ‖ p_salt))`

  The registration carries `ctx` and `p_salt`, 64 bytes. Anyone recomputes `P` from `owner`, `ctx` and `p_salt` and compares it with the first 20 bytes of the public key. The public check takes `ctx` as an opaque 32-byte value. Matching `ctx` to the cluster's `DealContext` stays a check for the cluster's own operators. leanXMSS verification puts no condition on `P` (the pinned `Spec.lean` `verify` takes `P = pk.take N`), so the key stays a valid leanXMSS key. There is no signature and no leaf. The SSV contract could run the same check with one SHA-256 precompile call, so a copied registration reverts and no node ever sees it. `p_salt` stops anyone but the dealer from grinding `P` and makes each input fresh. To move a key to another owner, an attacker needs a second preimage on 160 bits: 2^160 hash calls classically and about 2^80 with Grover, less log2 of the number of keys attacked at once. The prize is a copied registration, not a forged signature. A collision (2^80) only makes one key valid for two owners, both chosen by whoever ran the dealer. Only keys from a dealer that follows this rule qualify, and this profile's key-generation test vectors change, while signing and verification do not.
- *Option 3: both.* `P` binds the first owner as in option 2, and each later owner needs an option 1 signature at a reserved leaf. First registration is cheap and owner change needs no new contract function. It still needs the review of option 2 and the reserved leaves of option 1.

*Trade-offs.*

| | Option 1: owner signature | Option 2: owner in `P` |
|---|---|---|
| Registration size | 2,264 B | 64 B (`ctx`, `p_salt`) |
| Leaves | one reserved leaf per owner | none |
| Operator state | a record of each reserved leaf | none |
| On-chain check | a verifier call over 2,264 B, or off chain only | one SHA-256 precompile call |
| Key generation without a dealer (later SIP) | the cluster threshold-signs once, so the signing protocol must exist first | nothing: `P` comes from public inputs before the tree is built |
| Owner change, same operators and shares (ssv-dkg calls this a resign) | works: a new signature at a fresh reserved leaf, by a kept master seed or by the cluster's threshold signing | impossible in the key: needs a contract transfer function or a new key, which after Izar means an exit |
| Operator change | a new key in these drafts, the same for both options | the same |
| New risk | two owner messages at one reserved leaf break that leaf's one-time key and can let others forge an owner binding there | the SHA-256 assumption above; the binding is permanent |
| Review | a standard leanXMSS signature | needs review by cryptographers |

*Cheap on-chain check, or more contract functionality.* This is the main trade. Option 2 makes the on-chain check cheap: one SHA-256 call, a copied registration reverts, and no node has to judge it. Its price is in the contract: owner change then needs a transfer function that the current owner calls. The contract would check the binding at first registration and be the authority on the owner after that. The SSV contract has no such function today (ssvlabs/ssv-network `d4fcb0b`: `ISSVValidators` offers register, remove and exit only). Without one, a new owner needs a new key, and removing the validator and registering it from another account fails the check. Option 1 needs no new contract function for owner change, but its on-chain check is a verifier call over 2,264 bytes, so in practice it runs off chain. It also needs a rule for which owner signature is current, for example the one at the highest reserved leaf; otherwise a previous owner can register again with its old signature. Every owner change uses up one reserved leaf, and how many to reserve is fixed at deal time.

*Operator change.* In these drafts a new operator set is a new key, since `DealContext` includes the operator IDs (*Changing operators*), so the options do not differ. A later SIP could add a reshare that keeps the key, as ssv-dkg does for BLS. Whether that is possible without a party that learns every chain value is itself open, since the new term seeds need new masked values. If it is, option 1's signature stays valid when its message holds the owner only; with a nonce, each reshare also needs a new signature. Option 2's `P` and root do not change, so its check still passes, because the public check takes `ctx` as an opaque value and not as the current operator list.

*What the contract does today.* The SSV contract keys a registration by `keccak256(publicKey ‖ owner)` (ssvlabs/ssv-network `d4fcb0b`, `ValidatorLib`). A copy from another account therefore sits beside the owner's registration and does not block it, and nodes tell the two apart by the share signature. The [registration SIP](./pq_registration.md) keeps that rule and runs the owner-binding check on the nodes (its check 3), so an off-chain check (option 1) is enough to reach one verdict, with the copy left in the contract and ignored by every node. For a migrating validator (`LABEL_BLS_PUBKEY`), the registration SIP needs no owner binding: nodes accept PQ data only from the owner of the BLS registration they accepted, and only with the proof of possession that names that BLS key. The contract alone could not tell: a copier's invalid BLS registration exists there too, under its own owner key.

*Open question: test signature.* Should the cluster sign once after the shares are delivered, to show end to end that they work? The dealer's proof of possession does not show it, since the dealer signs with every seed. Without a test, a bad deal shows first at the validator's first PQ duty. For a migrating validator that is at Izar, after EIP-8483 registration has closed, when the only remedy is to exit. Not decided. The options:

*What is signed.*

- **A. The cluster signs the proof of possession.** The dealer signs nothing; step 5 and the registration data are produced by the cluster after the shares are delivered. The registration itself is the test. Needs `t` operators online, with setup complete, and the signing protocol running before the staker can register, and an exception to the signing rule (*Operator checks on receipt*) for this one message. It conflicts with postponing setup until the Ethereum match: an operator that postpones cannot take part, so A would make setup before registration mandatory. `LABEL_BLS_PUBKEY` only, and `LABEL_SALT` too if EIP-8394 ships (*Validators created after Izar*).
- **B. The cluster reproduces the dealer's proof of possession.** The dealer signs as now; the cluster later signs the same message at the registration leaf, and the result is compared with the registered signature. In this profile the signature is deterministic: the chain values come from `F`, `ρ_e` comes from `F` and is bound by `c_e`, `R` is the least valid increment of `R_0`, and every chain value is bound by `top`. So any output that passes the `top` and commitment checks is byte-identical to the dealer's, reveals nothing new, and is not leaf reuse. This holds only if the signing SIP has no freedom over `R` and no other randomness, and if operators sign at the registration leaf only the proof-of-possession message, recomputed from `chain_id`, the label's BLS public key and `pubkey`, and refuse any other. The registration-leaf record (acceptance check 4) would then allow that one message there. `LABEL_BLS_PUBKEY` only, and `LABEL_SALT` too if EIP-8394 ships.
- **C. A separate test message.** A fixed 40-byte message under its own domain tag (the verifier takes 40-byte messages), at a leaf. For `LABEL_SALT` the registration leaf signs nothing (*Validators created after Izar*) and can carry it. For `LABEL_BLS_PUBKEY` it costs one more dealt leaf, reserved like the registration leaf. If a later consensus-specs version makes `LABEL_SALT` registration signed, as EIP-8394 would, that message takes the registration leaf and C costs a leaf there too.
- **D. No test.** The first duty is the test. ssv-keys today signs no test either, but under BLS each operator's share public key is published, so every node can check every partial signature. Here nothing comparable exists.

*Where the verdict comes from.*

1. **Ethereum's registration contract.** It verifies the proof of possession through `STATICCALL` to the standalone leanXMSS verifier; a registration with a bad one fails. Public and free for SSV. Covers A directly, and B, whose output is compared with the registered calldata.
2. **The SSV contract**, calling the same verifier. EIP-8483 specifies it as a stateless `verify(pk, message, sig)` (`pure`, selector `0xde8f50a1`) at `LEANXMSS_VERIFIER_ADDRESS`, deployed through the EIP-7997 `CREATE2` factory independent of any fork, so any contract can call it once deployed. Public; about 20,000 gas for verification, about 3,000 for the cold call, plus 2,264 bytes of signature calldata. Fits C.
3. **Every SSV node, off chain**, verifying a signature published where all nodes read it. Public if the place is agreed or on chain; needs no contract verifier.
4. **The cluster's own operators.** Cheapest, but private: nodes outside the cluster cannot reach the same verdict, with the divergence that *Requirements on later SIPs* item 3 (profile) describes.

| Option | Extra leaf | Label kinds | Verdict | Needs from the signing SIP | Dealer changes |
|--------|-----------|-------------|---------|----------------------------|----------------|
| A | none | BLS key only (both with EIP-8394) | public (1) | signing before registration; one exception to the signing rule; no postponed setup | step 5 and outputs move to the cluster |
| B | none | BLS key only (both with EIP-8394) | public (1, 3) | deterministic `R`; one message allowed at the registration leaf | none |
| C | one for BLS key, none for salt (one with EIP-8394) | both | public (2, 3) or private (4) | a test-message domain tag | the staker deals one more leaf |
| D | none | both | none before the first duty | nothing | none |

All tests share one limit: they exercise one leaf, the chain positions its codeword uses, and only the `t` operators that take part. Each leaf has its own masked values. A test catches a broken dealer, not a dealer that corrupts chosen leaves or one operator's share. A cheaper partial check exists without a test: the dealer's self-check (step 6). It checks shares, not masked values. Per-seed commitments were considered and left out (*Alternatives Considered*).

No default is needed for this SIP to be implementable: B, C and D leave the dealer as specified, and only A changes it.

*Conformance cases.* A dealer SHOULD be tested on: each of the four shapes; a range that starts and ends on odd leaves; two ranges far apart; a re-run with the same inputs (identical `pubkey`, `vrf_root`, bundle plaintexts, table and proof of possession); a re-run with one changed operator ID (unrelated key); two `LABEL_SALT` deals with one seed, cluster and leaf ranges but different salts (unrelated keys); a `LABEL_SALT` and a `LABEL_BLS_PUBKEY` deal whose `value` bytes are equal (unrelated keys); a `LABEL_SALT` deal (no proof of possession, registration leaf unsigned); a corrupted share seed (abort at step 6). Its outputs SHOULD be cross-checked against an independent implementation of the profile.

**Security Considerations**

- **Dealer trust.** The dealer sees every secret, as ssv-keys sees the full BLS key. It runs on the staker's machine, offline where possible. A compromised dealer machine compromises the key.
- **Derived secrets.** All secrets come from the master seed through HKDF, keyed by `ctx`. Two deals with different inputs share no secret that HKDF does not hide, and the same inputs give the same key, so a rerun never signs a leaf with a second set of chain values. The label is in `ctx` so that every validator gets its own key. For a migrating validator the label is the BLS public key because that key is in the proof-of-possession message: without it, a rerun for another BLS key would sign a second message at the same registration leaf of the same key. For a validator created after Izar the salt keeps two deals from one seed apart.
- **The master seed.** A kept master seed is a complete secret of the key, at every leaf. See *Erasure policy*.
- **The registration leaf.** It signs at most one message, the proof of possession (none for `LABEL_SALT`), and is never used for duties: each operator records it as used.
- **Undealt leaves.** They have no chain values and sit under surrogates. No one can sign there: not the operators, and not a holder of the master seed either, since the public root does not commit to any key at those leaves.
- **Bad tables.** The operators' table checks catch a table that does not match `pubkey`. They do not catch bad masks; see *Operator checks on receipt*.
- **Slashing.** Unchanged in kind from BLS: the cluster signs only what its agreement decides, and each operator's leaf record stops it signing twice at one leaf. The new failure mode, two messages at one leaf, is covered in the profile.

**Alternatives Considered** (non-normative)

*Per-seed commitments.* An operator checks its seeds only for count and non-zero values, and the helper table is bound to `table_hash`, not to the seeds. A dealer could give two co-holders of one term different seeds. The helper table could carry a commitment to every term seed and every pair key (`Trunc20(Keccak256(tag("ssv-prawns-v0-seed-commit") ‖ ctx ‖ BE_4(T) ‖ k_T))`, and likewise for pair keys), and each operator would check its own seeds against them on receipt, so co-holders would know they hold the same seed. Cost, at 20 bytes each, once per key:

| Shape | Term seeds + pair keys | Size |
|-------|-----------------------:|-----:|
| 3-of-4 | 6 + 6 | 240 B |
| 5-of-7 | 35 + 21 | 1,120 B |
| 7-of-10 | 210 + 45 | 5,100 B |
| 9-of-13 | 1,287 + 78 | 27,300 B |

Left out. Without the check, a mismatch between co-holders' seeds shows only when shares are opened during signing, and then the faulty party cannot be pinpointed. The profile already forbids lowering any peer's score for a failing share (profile, *Requirements on later SIPs*, item 5), so no operator is punished either way. The dealer is the staker's own tool, so a dealer that hands out inconsistent seeds mostly harms the staker's own validator. The check would also cover shares only, not the masked values `m`.
