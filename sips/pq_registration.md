| Author | Title | Category | Status | Dependency SIP | Date |
|--------|-------|----------|--------|----------------|------|
| Gal Rogozinski ([@GalRogozinski](https://github.com/GalRogozinski)) | PQ Validator Registration | Core | draft | [PQ Threshold Scheme Profile](./pq_threshold_profile.md), [PQ Dealer Key Generation](./pq_dealer_keygen.md), [PQ Share and Helper Table Formats](./pq_share_formats.md), Operator PQ Encryption Keys (not yet written), PQ Signing (not yet written) | 2026-12-28 |

**Summary**

This SIP registers a post-quantum (PQ) validator key with an SSV cluster. It changes the SSV contract as little as possible: it accepts 40-byte public keys, and it adds one function that emits an event for a validator that is already registered. Every security check runs on the nodes when they read the events, as share verification does for BLS today. Checks that would be stronger in the contract are listed as open questions.

**Rationale & Design Goals**

- **Smallest contract change.** The contract stores no new data and keeps its fee accounting as it is. It checks only what it checks today: that the caller owns the cluster and, for an existing validator, the registration.
- **Node-side checks with one verdict.** Every check whose result decides whether a node keeps a validator in its registry uses data that every node reads alike: events and finalized beacon state. Checks that only a cluster operator can run (decryption, share checks, helper table) never remove a validator from any registry (profile, *Requirements on later SIPs*, item 3).
- **Both kinds of validator.** A validator that has a BLS key adds PQ shares to its existing registration between Heze and Izar. A validator created after Izar registers its 40-byte PQ key directly (profile, *Two forks*).
- **All cluster shapes.** 3-of-4, 5-of-7, 7-of-10 and 9-of-13. The share envelopes of a 9-of-13 cluster come to about 232 KB, more than one transaction can carry, so envelopes may be spread over several transactions.

**Specification**

*The contract today.* This section describes ssvlabs/ssv-network at commit `d4fcb0b`. A registration is stored as `validatorPKs[keccak256(publicKey ‖ owner)] = keccak256(operatorIds) | 1` (`ValidatorLib.registerPublicKey`). `registerPublicKey` reverts unless the key is 48 bytes long. `sharesData` is passed through to the `ValidatorAdded` event unchecked. Removal deletes the entry (`SSVValidators._bulkRemoveValidator`), so the contract remembers no removed validator. Since the owner is part of the storage key, two accounts can register the same public key, and the contract cannot look a validator up by its key alone. The contract offers register, remove and exit, each also in bulk, and nothing else for validators.

*Contract changes.*

1. **40-byte public keys.** `registerPublicKey` accepts a public key of 40 bytes as well as 48. Nothing else changes: the storage key, the cluster and fee accounting, `removeValidator` and `exitValidator` (which have no length check) work as they do for BLS keys. A 40-byte key is a leanXMSS public key `P ‖ root` (profile).
2. **Adding PQ data to an existing validator.** A new function:

   ```solidity
   event ValidatorPQDataAdded(address indexed owner, uint64[] operatorIds, bytes publicKey, bytes data);

   function addValidatorPQData(bytes calldata publicKey, uint64[] calldata operatorIds, bytes calldata data) external {
       StorageData storage s = SSVStorage.load();
       _validateExistingValidator(publicKey, msg.sender, ValidatorLib.hashOperatorIds(operatorIds), s);
       emit ValidatorPQDataAdded(msg.sender, operatorIds, publicKey, data);
   }
   ```

   It writes no storage and changes no count or balance. It reverts unless the caller has a registration of `publicKey` with exactly `operatorIds`. `publicKey` is a validator's 48-byte BLS key (a migrating validator) or its 40-byte PQ key (a validator created after Izar, to deliver envelopes that did not fit its registration transaction).

A migrating validator must not be registered a second time to carry its PQ shares: a second registration would count it twice for fees and validator limits, while profile item 8 requires one validator holding both share sets from Heze to Izar.

*Registration data.* The PQ data of a registration is the `sharesData` of `ValidatorAdded` for a 40-byte key, or the `data` of `ValidatorPQDataAdded`. Its first byte is a type, followed by an SSZ encoding:

```python
PQ_DATA_REGISTRATION = 0
PQ_DATA_ENVELOPES = 1

MAX_TABLE_URIS = 4

class PQRegistration(Container):
    pubkey: Bytes40                                  # P ‖ root
    vrf_root: Bytes40
    table_hash: Bytes32
    withdrawal_credentials: Bytes32                  # 40-byte key: those of its deposit; migrating: zero
    envelope_hashes: List[Bytes32, MAX_OPERATORS]    # hash_tree_root(ShareEnvelope), in operatorIds order
    envelopes: List[ShareEnvelope, MAX_OPERATORS]    # any subset, possibly empty
    table_uris: List[ByteList[256], MAX_TABLE_URIS]
    key_binding: ByteList[4096]                      # see check 3

class PQEnvelopes(Container):
    pubkey: Bytes40                                  # the PQ key of the registration it completes
    envelopes: List[ShareEnvelope, MAX_OPERATORS]
```

`ShareEnvelope` and `MAX_OPERATORS` are defined in the formats SIP. The type byte is `PQ_DATA_REGISTRATION` for `sharesData` of a 40-byte key, and for the first `ValidatorPQDataAdded` of a migrating validator. `PQ_DATA_ENVELOPES` delivers envelopes left out of the registration.

*Node processing: public checks.* Every node runs these on every event, using only the event and its own registry. A failure makes the event *malformed*: the node ignores it, as it ignores a malformed BLS event today. Because every node has the same inputs, every node reaches the same verdict.

1. **Decoding.** The type byte is known, the SSZ decodes, and re-encoding gives the same bytes. `len(envelope_hashes) == len(operatorIds)`. For a migrating validator, `withdrawal_credentials` is all zero.
2. **The validator.** For `ValidatorAdded` with a 40-byte key: `pubkey` equals the event's public key. For a `PQ_DATA_REGISTRATION` in `ValidatorPQDataAdded`: the event's public key is a BLS validator in the node's registry whose owner is the event's owner and whose operators are the event's operators. If that validator already has a PQ registration, the new one replaces it, but only if the event's block is before the Izar fork epoch; after it, the event is malformed. The current PQ registration of a BLS validator is therefore its latest one in chain order. For `PQ_DATA_ENVELOPES`: a PQ registration with this `pubkey` is current, and the event's public key, owner and operators are those of its validator.
3. **Key binding.** This check ties `pubkey` to the registrant, so that nobody can register a key that is not theirs.
   - Migrating validator: `key_binding` is the `signature` of the validator's EIP-8483 registration (dealer SIP, step 5 and *Outputs*). It must be a valid leanXMSS signature by `pubkey`, under the pinned verifier, of the EIP-8483 proof-of-possession message for the node's `chain_id`, the event's BLS public key and `pubkey`. Only a holder of the key's seeds can make it, and it names one BLS key. It is the signature the staker submits to Ethereum anyway, so it costs no extra leaf, and signing it twice is not leaf reuse.
   - 40-byte key: the owner-binding check that the open question of the dealer SIP settles, over `key_binding`. There is no default. **Registration of 40-byte keys MUST NOT be activated before that question is decided**: without the check, anyone can register a deposited key first, and check 4 then locks the staker out for good.
4. **One PQ key, one committee.** Each node keeps, for good, a record of every PQ public key that has passed checks 1 to 3 and 5. The record holds the operator IDs of the first registration that passed and, for a 40-byte key, its owner. A registration whose `pubkey` is active in the registry is malformed. A registration whose `pubkey` is recorded with other operator IDs is malformed. A removed key may be registered again with the recorded operator IDs, and for a 40-byte key only by the recorded owner. The same committee then signs, and its operators still hold their leaf records. The recorded owner of a 40-byte key changes only through an owner-transfer event (open question B). A migrating validator's owner is the owner of its BLS registration, as today. Since check 3 admits only the key's own registrant, nobody else can make the record. The record depends only on events in chain order, so every node makes the same one.
5. **Envelopes.** For each envelope delivered in the event, take the position `i` with `operatorIds[i] == envelope.operator_id`. It must exist, `hash_tree_root(envelope)` must equal `envelope_hashes[i]`, and the envelope's clear `pubkey` and `table_hash` must equal the registration's (profile item 1). A second envelope for one position is ignored. An envelope that fails these checks makes its whole event malformed.

A `ValidatorAdded` event with a 40-byte key bumps the owner's nonce exactly as a BLS one does today, malformed or not, so the nonce stays the count of the owner's `ValidatorAdded` events that BLS tooling expects. `ValidatorPQDataAdded` does not bump it.

*Node processing: the Ethereum match.* Every node computes it from finalized beacon state, so every node agrees. It passes when the validator's PQ key on Ethereum equals `pubkey` and its VRF root equals `vrf_root`. For a migrating validator that is the EIP-8483 registration of the validator's index (`pq_data`); for a validator created after Izar, the validator with that key, created by a deposit. For a 40-byte key it also requires the validator's `execution_address` to equal the last 20 bytes of the registration's `withdrawal_credentials`. Publishing `vrf_root` and `withdrawal_credentials` in the registration is what lets non-members compute the match. The execution-address comparison recovers nothing: it tells the staker, before any top-up, that someone else's deposit created the validator (*Order of registrations*), and no operator signs for it. It is stable: at the pinned consensus-specs, a validator's `execution_address` is set once, when the first deposit creates it, and no Izar operation changes it (`bls_to_execution_changes` is removed). Until it passes the validator stays registered, and no node makes a PQ signature with the key (dealer SIP, *Signing rule*).

*Node processing: member checks.* An operator in `operatorIds` also runs the dealer SIP's acceptance checks and setup (*Operator checks on receipt*) on its own envelope once it has arrived. The bundle's `vrf_root` MUST equal the registration's. It fetches the helper table from any of `table_uris` or any other source, checked against `table_hash`. A refused share, a missing envelope, or a failed setup leaves the validator in the operator's registry without a usable PQ share (profile item 3). This differs on purpose from BLS today, where only the node of an operator whose share fails to decrypt skips the registration.

*What a node outside the cluster can and cannot check.* It can check the decoding, the validator and owner relation, the key binding (the proof of possession, or the owner binding), the one-key rule, that each envelope matches its hash and carries the registration's `pubkey` and `table_hash`, and the Ethereum match. It cannot check that an envelope decrypts, that co-holders received the same seeds, that the masked values are right, or that `vrf_seed` gives `vrf_root`. It could check the helper table against `pubkey`, but need not: about 1.26 GB at `2^18` leaves.

*Removal and exit.* `ValidatorRemoved` removes the validator and its PQ registration from the registry. The PQ key stays in the one-key record, and operators keep their leaf records for it (dealer SIP: records are keyed by `(pubkey, leaf)`). `ValidatorExited` for a 40-byte key asks the cluster for a voluntary exit signed with the PQ key, under the signing SIP. For a migrating validator before Izar, the BLS key signs the exit as today.

*Order of registrations.* A migrating validator may register on SSV and on Ethereum in either order. On Ethereum, EIP-8483 accepts a registration only from the validator's withdrawal address. On SSV, check 3 accepts the key only with a proof of possession naming the validator's own BLS key. So a PQ key published early, on either side, can be registered by no one else.

A validator created after Izar has no such protection: its deposit carries no signature by the new key, and whoever deposits first for a key sets its execution address (dealer SIP, *Validators created after Izar*). The staker SHOULD register it on SSV only after the deposit has been processed on the beacon chain with the expected execution address. Otherwise the SSV registration publishes the key while the deposit can still be front-run. A tool that submits the SSV registration of a 40-byte key SHOULD check this on the beacon chain first and stop if it fails. This is a SHOULD and not a MUST because the order stops mattering once the deposit is protected some other way (below).

No contract or node rule can enforce the order in a way that protects the staker. A rejected registration has already published the key, in the mempool or on chain. A rejection would only catch honest mistakes, which a wallet that simulates the transaction already catches (open question E). Two leaks lie outside every SSV rule:

- The staker's own deposit shows `pubkey` and `vrf_root` in the public mempool, where anyone can copy them into a deposit of their own with other withdrawal credentials. This is a gap of Ethereum's at the pinned specification. A deposit submitted privately to a block builder narrows it, and EIP-8394, if it ships in a form that signs the withdrawal credentials, closes it.
- The operators learn the key from the registration. With the order above, the key is public by then anyway.

*Activation.* Node behavior changes at an SSV fork. Before it, nodes treat `ValidatorAdded` with a 40-byte key as malformed, as current nodes do, and ignore `ValidatorPQDataAdded`. The contract change SHOULD be deployed no earlier than the fork, so that no event is read differently by upgraded and other nodes.

*Sizes.* With ML-KEM-768 (1,088-byte ciphertext) as an example, since the KEM is not chosen yet:

| Shape | Bundle | Envelope | All envelopes |
|-------|-------:|---------:|--------------:|
| 3-of-4 | 504 B | 1,710 B | 6.8 KB |
| 5-of-7 | 1,008 B | 2,214 B | 15.5 KB |
| 7-of-10 | 3,336 B | 4,542 B | 45.4 KB |
| 9-of-13 | 16,608 B | 17,814 B | 231.6 KB |

A `PQRegistration` without envelopes is about 0.6 KB for 13 operators, plus the 2,264-byte proof of possession for a migrating validator. go-ethereum's transaction pool refuses transactions over 128 KB, so a 9-of-13 registration needs at least two transactions. EIP-7825 caps a transaction at 16,777,216 gas. Calldata at the EIP-7623 floor costs 40 gas per non-zero byte (64 under EIP-7976), and event data 8 gas per byte. 232 KB in one transaction would therefore cost about 11 million gas, or about 16.7 million under EIP-7976, at the cap.

**Security Considerations**

- **Why owner binding blocks 40-byte registrations.** Without check 3, nothing ties a 40-byte registration to its owner, and a key is public once its deposit is. Anyone could then register the key first, with any operator set and envelopes of their own making. Check 4 would record it, and the staker's own registration would be malformed for good. Or they could copy a pending registration with the same operators: the operators' checks pass, since the envelopes carry no owner, and the copier controls removal and exit. The copier could then have the cluster sign a voluntary exit of the staker's validator; the funds go to the withdrawal address, but the validator stops. Under BLS, the share signature over `owner:nonce` prevents both. Hence the activation rule in check 3.
- **Migrating validators: copying and squatting.** Copying fails at check 2. `addValidatorPQData` reverts unless the caller has a contract registration of the BLS key with those operators, and check 2 requires the BLS registration that the node accepted, which a copier's never is, since it fails the BLS share signature. Squatting fails at check 3. Someone who owns another BLS validator cannot attach the staker's PQ key to it, because the proof of possession names the staker's BLS key, and only the key's holder can sign one naming theirs. So no owner-binding check is needed for migrating validators.
- **Replacing a migrating validator's PQ key.** Until Izar, the owner can replace a PQ registration, for example after a bad deal. EIP-8483 likewise lets a later registration overwrite an earlier one. A replaced key stays in the one-key record. It never signs: no PQ duty happens before Izar, and after Izar replacement is closed. If the key that SSV and Ethereum hold differs at Izar, the Ethereum match fails and the validator has no PQ signer; the fork-transition SIP handles it (open question F).
- **Divergence.** Every check that decides whether a validator is in the registry, and the one-key record, uses only events in chain order. Finalized beacon state is used only for the Ethereum match, which gates signing, not membership. Member checks never remove a validator. Validator counts therefore stay equal across nodes.
- **One key, one committee.** At most one committee ever signs with a key. Check 3 lets only the key's registrant register it. Check 4 then fixes the key to the operator set of its first accepted registration, even after removal, so a later registration cannot give it to a second committee (profile item 2). A dealer that hands shares of one key to two operator sets gets only the first one registered. The Ethereum match then limits signing to the one validator that Ethereum pairs with the key. Nodes must keep that record for good. It grows by one entry per PQ key, and every entry costs its registrant a contract registration.
- **Envelopes on chain for good.** Event data stays readable forever. An envelope is only as safe as its KEM against a future quantum computer, so the Operator PQ Encryption Keys SIP must choose a PQ KEM (formats SIP, *Harvest now, decrypt later*).
- **Late envelopes.** An envelope delivered in a later transaction is checked against `envelope_hashes`, which the registration fixed, so nobody can swap it. A missing envelope leaves that operator without a share. The validator then signs only if `t` operators have theirs.
- **Contract changes.** The length relaxation and the new function add no storage and no accounting. A 40-byte value that is not a valid PQ key costs its owner a registration and is malformed on every node, as a bad BLS registration is today.

**Open Questions**

*A. Stronger checks in the contract.* A PQ-only map keyed by `keccak256(publicKey)` would give lookup by key alone, uniqueness enforced by the contract, and a basis for owner transfer (B). As a bare change it is unsafe:

1. *Squatting.* Whoever registers a key first holds it, and the real owner's transaction reverts. The map is safe only with an owner-binding check on chain at first registration: one SHA-256 precompile call under option 2 of the dealer SIP, or a verifier call over 2,264 bytes under option 1.
2. *Existing entries.* `validatorPKs` cannot be re-keyed: its keys hash in the owner, and a mapping cannot be enumerated. The new map must be a new field, appended at the end of `StorageData`.
3. *Packing.* Owner (160 bits) and operator hash in one slot leave about 95 bits of the operator hash. That hash is what remove and exit compare to find the cluster whose accounting they change, so an owner could search for two operator sets with one truncated hash, a birthday search of about 2^48. Owner and full operator hash need two slots.
4. *Removal.* If removal deletes the entry, then after an owner transfer and a removal, the owner bound in `P` (option 2) can register the key again. The record must outlive removal. Check 4 already stops this on the nodes.

Cost: one or two new storage slots per PQ validator (20,000 gas each), plus the owner-binding check. Gain: a copied registration reverts instead of being ignored, and nodes would no longer need the one-key record. This SIP leaves it to the nodes.

*B. Owner transfer.* A two-step function: the current owner offers the validator to an address, and that address accepts. Acceptance is needed because the new owner takes on fees, liquidation risk and the operators' whitelists, and because the call must carry the new owner's cluster state, which the contract checks against its stored hash. The contract moves the entry from `keccak256(publicKey ‖ old)` to `keccak256(publicKey ‖ new)`, updates both clusters' counts and balances, runs the whitelist checks for the new owner, and emits an event. Nodes update the owner in their registry. It moves no share and needs no signature from the dealer or the cluster, so it works for BLS validators too. It would replace the use of an ssv-dkg resign ceremony followed by removal and registration under the new owner for owner changes. Today the contract links nothing between those steps. It does not depend on A: the nodes check the owner binding once, at first registration, and treat transfer events as the authority after that, while check 4 stops the earlier owner from registering the key again after a removal. Open points: settling fees at transfer, transfer of a liquidated cluster's validator, and whether a pending offer lapses.

*C. Where envelopes travel.* This SIP puts them in event data, as today, spread over transactions when needed. Alternatives: off chain, with only `envelope_hashes` on chain, which saves most of the gas but adds an availability dependency like the helper table's; or blobs, about 128 KB each, which are cheaper but pruned after about 18 days, so a node syncing later needs another source. Under all three, an unavailable envelope leaves that operator without a share and never removes the validator.

*D. Reshare.* A later SIP may let a key move to a new operator set without a new key, as ssv-dkg does for BLS. Check 4 rejects that. A reshare SIP would need its own event that moves the key's record to the new operator set. It would also need a stated assumption about the old operators: their shares still cover every leaf, and old and new committees signing different messages at one leaf enables forgery (profile item 2). Under BLS reshare, old shares also stay valid, but the worst outcome there is slashing.

*E. Order with Ethereum.* *Order of registrations* keeps the order a SHOULD. A stronger option: the contract accepts a 40-byte registration only with a Merkle proof, against a beacon block root it reads through EIP-4788, that a validator with this key exists. Security considerations:

- Every node gets the same verdict, since the contract decides.
- It adds contract code and per-registration gas for the proof.
- The proof layout follows the beacon state, which changes with Ethereum forks: at Izar the `Validator` record becomes a `ProgressiveContainer`. The contract would need an upgrade at each fork that moves it. The exact layout at Izar was not checked for this SIP.
- It protects against mistakes only. A rejected registration has already published the key.

A node-side version of the rule, refusing a registration whose validator is not yet in finalized state, is worse. Nodes read beacon state at their own pace, so one event could be malformed on some nodes and accepted on others.

*F. Left to the fork-transition SIP.* How the contract record and node storage of a migrating validator move from its BLS key to its PQ key at Izar (profile item 8). The contract keeps the BLS key, and remove and exit keep naming it. When a migrating validator's BLS shares are deleted. That a validator given a derived key at Izar is treated as exited. What a validator whose Ethereum match never passed becomes at Izar.

*Owner binding.* Open in the dealer SIP, with its options and trade-offs. In this SIP the check is check 3, run on nodes, for 40-byte keys only, and it must be decided before 40-byte registrations are activated.
