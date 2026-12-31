| Author | Title | Category | Status | Dependency SIP | Date |
|--------|-------|----------|--------|----------------|------|
| Gal Rogozinski ([@GalRogozinski](https://github.com/GalRogozinski)) | Operator PQ Encryption Keys | Core | draft | None | 2026-12-28 |

**Summary**

A post-quantum (PQ) validator key reaches its operators as encrypted share bundles ([formats SIP](./pq_share_formats.md), *Envelope*). Operators hold only RSA keys today, and a quantum computer would read anything encrypted under RSA. This SIP gives each operator a second key, a PQ encryption key, published in a contract event. The key-encapsulation mechanism (KEM) combines two schemes from unrelated families, FrodoKEM-1344 and HQC-256: reading a share requires breaking both. RSA keys stay and keep every role they have today.

**Rationale & Design Goals**

- **Envelopes are public for good.** Envelopes sit behind public links ([registration SIP](./pq_registration.md)), and anyone can keep a copy. A break of the KEM, at any time in the future, reads every share ever sent under it.
- **A break would be systemic.** Every envelope of every validator uses the same KEM. If it falls, every operator's share of every validator is exposed at once, and with `t` shares of a validator an attacker can sign with its key. After Izar, the only remedy for an exposed key is an exit. This SIP therefore pays for two KEMs, so that one mathematical breakthrough is not enough.
- **Two unrelated assumptions, each with little structure.** FrodoKEM rests on plain learning with errors (LWE), with no ring or module structure. HQC rests on decoding random quasi-cyclic codes in the Hamming metric. An attack on one family says nothing known about the other. Both are used at NIST security category 5, the category of AES-256.
- **Size and speed are cheap here.** Envelopes travel by link next to a helper table of about 1.26 GB per validator (formats SIP), and a dealer encrypts once per operator per validator. A larger KEM costs 0.15 to 0.7 MB of envelopes per validator and milliseconds of computing, not a protocol change.
- **Smallest contract change.** One new function, callable by the operator's owner, emits the key in an event. The contract stores nothing and checks nothing about the key. Nodes check it when they read the event, as the registration SIP does for registrations.
- **RSA stays.** The RSA key still identifies the operator's node, signs network messages, and encrypts BLS shares. This SIP only adds a key.

**Specification**

*KEM 1.* This SIP defines one KEM, with `kem_id = 1`. It is built from two components:

- FrodoKEM-1344-SHAKE, the standard variant and not the ephemeral eFrodoKEM, as specified in *FrodoKEM: Learning With Errors Key Encapsulation, Preliminary Standardization Proposal*, revision of 2025-09-29 ([frodokem.org](https://frodokem.org/files/FrodoKEM_standard_proposal_20250929.pdf)), Table A.5. Written `F` below.
- HQC-5, called HQC-256 here, as specified in *Hamming Quasi-Cyclic (HQC)*, version 5.1 of 2026-11-09 ([pqc-hqc.org](https://pqc-hqc.org/doc/hqc_specifications_v5.1.pdf)), Table 9. Written `H` below.

Sizes in bytes:

| | Encapsulation key | Ciphertext |
|---|---:|---:|
| FrodoKEM-1344-SHAKE | 21,520 | 21,696 |
| HQC-256 | 7,237 | 14,421 |
| KEM 1 | 28,757 | 36,117 |

The encapsulation key is `ek = ek_F ‖ ek_H` and the ciphertext is `ct = ct_F ‖ ct_H`. Every part has a fixed length, so splitting is unambiguous. The key's *key ID* is `key_id = SHA-256(ek)`.

`Encaps(ek)`:

1. Split `ek` into `ek_F` and `ek_H`.
2. `(ss_F, ct_F) = F.Encaps(ek_F)` and `(ss_H, ct_H) = H.Encaps(ek_H)`.
3. `ct = ct_F ‖ ct_H`.
4. `ss = HKDF-SHA256(ikm = ss_F ‖ ss_H, salt = "", info = "ssv-pq-kem-1" ‖ SHA-256(ct) ‖ key_id, length = 32)`.
5. Return `(ss, ct)`.

`Decaps(dk, ek, ct)`: refuse unless `len(ct)` is exactly the KEM 1 ciphertext length. Split `ct`, run `F.Decaps` and `H.Decaps` with the matching decapsulation keys, refuse if either returns an error, and derive `ss` as in step 4. `ss_F` and `ss_H` are 32 bytes each.

The decapsulation key's format is left to implementations. A node stores it encrypted at rest, as it stores the RSA key today.

*Combiner.* Step 4 hashes both shared secrets, both ciphertexts (through `SHA-256(ct)`) and the encapsulation key. With HKDF-SHA256 treated as a random oracle, this is the combiner that NIST SP 800-227 (§4.6.3) describes as preserving security against chosen-ciphertext attacks when at least one component has it, after Giacon, Heuer and Poettering (*KEM Combiners*, PKC 2018). Hashing the ciphertexts matters. SP 800-227 warns that a key derived from the two secrets alone does not preserve chosen-ciphertext security, whatever the KDF: without the ciphertexts, an attacker who breaks one component may find a second ciphertext for it with the same secret, pair it with the other component's unchanged ciphertext, and get the same key from a different envelope. Binding `key_id` ties the secret to one recipient key.

*Requirements on every KEM.* A KEM registered for envelopes MUST be secure against adaptive chosen-ciphertext attacks (IND-CCA2) at NIST category 5. Chosen-ciphertext security is needed, not a nicety: anyone can register a validator naming an operator, with an envelope of their own making, and watch from the operator's behavior whether it accepted the share. A KEM may return an error on an invalid ciphertext or return a pseudorandom key (implicit rejection); either is fine under chosen-ciphertext security. FrodoKEM and HQC both reach it through a Fujisaki-Okamoto transform.

*KEM registry.*

| `kem_id` | KEM | Status |
|---:|---|---|
| 0 | reserved | never valid |
| 1 | FrodoKEM-1344-SHAKE + HQC-256, combined as above | this SIP |

A later SIP may add a KEM. It takes the next unused `kem_id`, gives the key and ciphertext encodings and their sizes, pins the exact specification of each component, and names the SSV fork from which nodes accept it. A `kem_id` is never reused or redefined. If the HQC standard that NIST publishes changes any byte of HQC-256 as pinned here, it gets a new `kem_id`; `kem_id = 1` keeps the pinned version.

*Published key.*

```python
MAX_ENCRYPTION_KEY = 2**16

class OperatorEncryptionKey(Container):
    kem_id: uint16
    ek: ByteList[MAX_ENCRYPTION_KEY]
```

*Contract change.* A new function in the operators module of ssvlabs/ssv-network, reached through `SSVNetwork` like the other operator functions:

```solidity
event OperatorEncryptionKeySet(uint64 indexed operatorId, bytes key);

function setOperatorEncryptionKey(uint64 operatorId, bytes calldata key) external {
    Operator storage operator = SSVStorage.load().operators[operatorId];
    operator.checkOwner();
    emit OperatorEncryptionKeySet(operatorId, key);
}
```

`key` is the SSZ encoding of `OperatorEncryptionKey`. `checkOwner` (`OperatorLib`, at commit `d4fcb0b`) reverts unless the caller owns the operator and the operator exists; a removed operator fails it, since removal zeroes both snapshot blocks. The function writes no storage. The contract has no operator-ownership transfer, so the owner that registered the operator is the only account that can set its key.

*Node processing.* A node reads `OperatorEncryptionKeySet` events in chain order. An event is *malformed*, and ignored, unless:

1. the operator exists in the node's registry and is not removed;
2. `key` decodes as `OperatorEncryptionKey`, and re-encoding gives the same bytes;
3. `kem_id` is registered and active at the event's block;
4. `len(ek)` is exactly the encapsulation key length of `kem_id`, and `ek` passes any input check that the components' specifications require of an encapsulation key.

A well-formed event makes `ek` the operator's *current key*, replacing any earlier one. The current key at a point in chain order is the one set by the latest well-formed event before that point. Every node has the same inputs, so every node holds the same current key for every operator. Two operators may publish the same key, and an operator may publish its current key again; neither is malformed.

When the event is for the node's own operator, the node SHOULD check that it holds the decapsulation key for `ek` and alert its operator if it does not: someone holding the owner's account has published a key the node cannot use.

*Dealer.* The dealer (dealer SIP) encrypts each share bundle to the operator's current key under the formats SIP's envelope. It MUST refuse to deal for an operator that has no current key, and MUST run checks 2 to 4 of *Node processing* on the key it uses. It SHOULD read the key from `OperatorEncryptionKeySet` logs through an Ethereum node it trusts (the operator ID is an indexed topic), or check a key from any other source against them. A wrong key sends that operator's share to whoever made the key.

*Registrations.* The registration SIP treats a registration that names an operator without a current key as malformed (registration SIP, public check 5).

*Rotation.* An operator rotates by publishing a new key. Only envelopes made after that use it: an envelope already published stays encrypted to the old key, and anyone may hold a copy. An operator keeps an old decapsulation key while it may need to decrypt an envelope it has not yet stored as a share; once every share is stored, it MAY delete the key. It SHOULD delete it at once if the key is exposed. A registration whose envelope names an older key of the operator is still usable if the operator still holds that key; member checks are local, so this affects no registry.

*Decryption location.* Decapsulation runs where the RSA key is used today: in the node, or in ssv-signer for operators that use a remote signer. ssv-signer needs a decapsulation endpoint for KEM 1, as it decrypts RSA-encrypted shares today.

*Activation.* Nodes process `OperatorEncryptionKeySet` from the same SSV fork that activates PQ registrations (registration SIP, *Activation*), and ignore it before. The contract function SHOULD be deployed no earlier than that fork.

*Costs.* A KEM 1 key event carries about 28.8 KB of key. Publishing it costs about 0.7 million gas at standard calldata prices and about 1.2 million gas at the EIP-7623 calldata floor (10 gas per token, 4 tokens per non-zero byte), or about 1.9 million if EIP-7976 raises the floor to 16 gas per token. The transaction is well under go-ethereum's 128 KB pool limit and the 2^24 gas cap of EIP-7825. An operator pays this once per key. A KEM 1 ciphertext adds about 36.1 KB to each envelope; the registration SIP's *Sizes* gives totals per cluster shape.

**Security Considerations**

- **What the combination survives.** A share stays secret while either FrodoKEM-1344 or HQC-256 holds, given the combiner above. The table compares the main choices; "exposed" means every envelope ever published becomes readable.

  | Event | ML-KEM-1024 | FrodoKEM-1344 | HQC-256 | ML-KEM + HQC | FrodoKEM + HQC (this SIP) |
  |---|---|---|---|---|---|
  | Attack on ring or module lattice structure | exposed | safe | safe | safe | safe |
  | Large advance in general lattice reduction | exposed | exposed | safe | safe | safe |
  | Attack on quasi-cyclic code structure | safe | safe | exposed | safe | safe |
  | Large advance in generic decoding | safe | safe | exposed | safe | safe |
  | Structured-lattice and structured-code attacks both | exposed | safe | exposed | exposed | safe |
  | Implementation bug in one component | exposed | exposed | exposed | safe | safe |

  Every known attack on LWE applies to the module-LWE problem behind ML-KEM, while attacks on module structure do not apply to plain LWE. That is why FrodoKEM, rather than ML-KEM, is paired with HQC here. It is a statement about known attacks, not a proof that every LWE algorithm breaks module-LWE.
- **A leaked decapsulation key.** It exposes every share ever encrypted to that key, for every validator the operator serves, for good. Rotation protects only later envelopes. A validator stays safe while fewer than `t` of its operators' shares are exposed, so one leak reduces the margin of every validator the operator serves without breaking any. Replacing exposed shares means a new key: a migrating validator can register a replacement before Izar (registration SIP), and otherwise the validator exits.
- **A compromised owner account.** Today an operator's RSA key is fixed at registration. With this SIP, whoever controls the operator's owner account can publish a key of their own, and every share dealt to the operator after that goes to them. They get one operator's shares, fewer than `t` for any validator, and the node's alert on its own key events shows it. Dealers that encrypted earlier are unaffected.
- **Decapsulation of strangers' data.** Anyone can register a validator naming an operator, so a node decapsulates ciphertexts chosen by an arbitrary account. The node checks lengths before parsing, and implementations MUST run in constant time with respect to the decapsulation key. Each attempt costs the attacker a contract registration.
- **Implementations.** The Go standard library has ML-KEM (`crypto/mlkem`) but neither FrodoKEM nor HQC. KEM 1 needs either liboqs through cgo or new Go code, and either needs review before use. HQC's earlier implementations had timing leaks, so the constant-time requirement is not a formality.
- **Standardization.** NIST selected HQC in March 2025 and planned a final standard (FIPS 207) for 2027; no draft had been published by late 2026. FrodoKEM was not selected by NIST; its authors report it standardized by ISO in ISO/IEC 18033-2:2006/Amd 2:2026. NIST SP 800-227 approves a combined KEM only when at least one component is an approved scheme, so KEM 1 cannot be FIPS-approved before HQC's standard is published. Pinning a specification version per `kem_id` keeps the bytes fixed whatever the standards do later.
- **Decryption failures.** HQC-5 claims a failure probability below `2^-256` (version 5.1, Table 8), and FrodoKEM-1344's is also negligible. A failure would cost one operator its share of one validator, and the dealer can rebuild it from a kept master seed.
- **AES-256-GCM.** The envelope's cipher (formats SIP) stays AES-256-GCM, category 5 like both components. Each envelope gets a fresh key from `ss`, so nonce reuse across envelopes cannot occur.
- **Key binding.** `key_id` in the KEM secret and in the envelope ties each envelope to one key of one operator. A node that has rotated tries only the key the envelope names.

**Alternatives Considered and Open Questions (non-normative)**

*Candidate KEMs.* Sizes at NIST category 5 unless noted.

| KEM | Assumption | Structure | Standard | Encapsulation key | Ciphertext | Implementations |
|---|---|---|---|---:|---:|---|
| ML-KEM-1024 | module LWE | module lattice over a polynomial ring | NIST FIPS 203, final (2024) | 1,568 | 1,568 | Go standard library, many audited libraries |
| FrodoKEM-1344 | plain LWE | none beyond the lattice | ISO/IEC 18033-2 Amd 2:2026 (per its authors); not selected by NIST | 21,520 | 21,696 | liboqs 0.17.0, reference code |
| HQC-256 | decoding random quasi-cyclic codes, Hamming metric | quasi-cyclic | selected by NIST (2025); FIPS 207 not yet published | 7,237 | 14,421 | liboqs 0.17.0 (version 5.1), reference code |
| Classic McEliece 6688128 | decoding binary Goppa codes | not cyclic; Goppa code | ISO (2026, per its authors); not selected by NIST | 1,044,992 | 208 | reference code; off by default in liboqs 0.17.0, to be removed in 0.18.0 |

What each means for SSV:

- **ML-KEM-1024.** Smallest envelopes (about 1.6 KB of ciphertext), the best implementations (Go's `crypto/mlkem` has ML-KEM-768 and ML-KEM-1024), a final NIST standard. All of its security rests on module lattices, the structure that the other three avoid.
- **FrodoKEM-1344.** About 21 KB of key and ciphertext. Plain LWE is the most studied lattice problem without extra structure. No Go standard library support.
- **HQC-256.** About 7 KB of key and 14 KB of ciphertext. A code-based family, so it fails independently of lattices. Its NIST standard is not yet published, even as a draft, and version 5.1 changed parameters as late as November 2026.
- **Classic McEliece.** The oldest assumption here (1978) and the smallest ciphertexts, but a key of about 1 MB at category 5 (261,120 bytes at category 1). That key cannot go in one transaction (go-ethereum accepts 128 KB), so it would need off-chain publication by hash and link, as helper tables are. BSI advised on 29 September 2026 that it "should currently no longer be used in new developments" (*Notes on recent developments concerning Classic McEliece*), citing key-recovery estimates of 2^99 to 2^102 operations for the parameter sets it recommends; BSI states these do not enable a practical attack. The underlying papers are preprints, not yet peer reviewed, and the latest version of one of them gives different estimates. Not chosen.

*One KEM or two.* One KEM is simpler and smaller. With one, a single break, or a single implementation bug, exposes every envelope at once (table above). This SIP pays for two.

*Which pair.* The main alternative is **ML-KEM-1024 + HQC-256**: ML-KEM a final NIST standard and in the Go standard library, HQC selected by NIST, about 9 KB of key and 16 KB of ciphertext. It loses only to a structured-lattice attack together with a structured-code attack, and it can be FIPS-approved under SP 800-227 today, because ML-KEM is. FrodoKEM + HQC survives that case too, for about 20 KB more per envelope and a component that Go does not ship. The team prefers schemes with less mathematical structure, so this SIP proposes FrodoKEM + HQC and keeps ML-KEM + HQC as the fallback if FrodoKEM's implementation cost, or FIPS approval, turns out to matter more.

*A classical leg.* Adding X25519 as a third component, as X-Wing does for ML-KEM, helps only until quantum computers exist: if both PQ components fall to classical attacks first, or against an implementation bug in both. It adds little cost (32 bytes each way). Not included; open.

*The symmetric cipher.* AES-256-GCM is standard and fast everywhere. A Keccak-based cipher would put the whole system, signatures included, on one hash assumption, at the price of a construction that is not standardized for this use. This SIP keeps AES-256-GCM.

*Category.* ML-KEM-768, the usual default, is category 3, below AES-256's category 5, and would be the weakest part of an envelope. Both KEM 1 components are category 5.

*Key on chain or by link.* The key goes in event data, about 28.8 KB and 1.2 million gas once per key, so nodes and dealers get it from the chain they already read. Publishing a hash with a link, as for helper tables, would cut gas and allow Classic McEliece, at the price of another fetch path with its availability risk. Open.

*Key hash in contract storage.* Storing `key_id` per operator (one slot, 20,000 gas) would let the contract check later that a registration names only operators with a key, as the registration SIP's open question A discusses for other checks. This SIP leaves the check to the nodes.

*Explicit key ID.* The envelope carries `key_id` (formats SIP) so an operator that rotated knows which of its keys to try, and so a wrong-key envelope fails before decapsulation. The KEM secret binds it as well, so a forged `key_id` gains nothing.

*RSA signatures.* Operators also sign network messages with RSA. Moving those signatures to a PQ scheme is a separate question, not this SIP's.
