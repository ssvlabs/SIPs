| Author | Title | Category | Status | Dependency SIP | Date |
|--------|-------|----------|--------|----------------|------|
| Gal Rogozinski ([@GalRogozinski](https://github.com/GalRogozinski)) | PQ Share and Helper Table Formats | Core | draft | [PQ Threshold Scheme Profile](./pq_threshold_profile.md), [Operator PQ Encryption Keys](./pq_operator_encryption_keys.md) | 2026-12-26 |

**Summary**

[PQ dealer key generation](./pq_dealer_keygen.md) produces a secret *share bundle* for each operator and one public *helper table* per key, and optionally a *master keystore* for the staker. This SIP fixes their bytes, how a share is encrypted to an operator, how the table is committed to, and the checks a node runs before using either.

**Rationale & Design Goals**

- **Exact bytes.** Two implementations must write identical tables from the same deal and read each other's shares. Both files are SSZ, which every consensus-client team already implements.
- **Self-checking table.** Anyone can check a helper table against the validator's PQ public key without a secret, so the table can be fetched from any source.
- **The KEM is another SIP's.** Operators hold only RSA keys today, and a share encrypted under RSA can be recorded now and read by a quantum computer later. The share envelope is therefore defined over a key-encapsulation mechanism (KEM) named by `kem_id`. The [Operator PQ Encryption Keys SIP](./pq_operator_encryption_keys.md) defines the KEMs and how operators publish their keys.

The helper table and the share bundle are in one SIP because they are produced together and each refers to the other through `table_hash`.

**Specification**

SSZ types and `hash_tree_root` are as in consensus-specs (`ssz/simple-serialize.md`). Profile terms are those of [`ssv-prawns-v0`](./pq_threshold_profile.md).

*Common types.*

```python
MAX_OPERATORS = 13
MAX_TERMS_PER_OPERATOR = 495     # C(12, 8), the 9-of-13 shape
MAX_RANGES = 16

class LeafRange(Container):
    first: uint32
    last: uint32                 # inclusive

LABEL_BLS_PUBKEY = 0
LABEL_SALT = 1

class ValidatorLabel(Container):
    kind: uint8                  # LABEL_BLS_PUBKEY or LABEL_SALT
    value: Bytes48               # the BLS public key, or 48 random bytes

class DealContext(Container):
    profile: ByteList[32]                         # b"ssv-prawns-v0"
    chain_id: uint64
    validator: ValidatorLabel
    operator_ids: List[uint64, MAX_OPERATORS]     # sorted ascending
    threshold: uint8
    leaf_ranges: List[LeafRange, MAX_RANGES]
```

The *validator label* names the validator a key is dealt for. It is public, like every other field of `DealContext`; the master seed is the only secret input of a deal.

- `LABEL_BLS_PUBKEY`: a validator with a BLS key, which registers its PQ key through EIP-8483 between Heze and Izar (profile, *Two forks*). `value` is its 48-byte BLS *public* key. The dealer never takes a BLS secret key as input.
- `LABEL_SALT`: a validator created after Izar, which has no BLS key. `value` is 48 bytes drawn by the dealer from a cryptographically secure random source.

`kind` is its own SSZ field, so it is its own chunk in `hash_tree_root`. Two labels of different kinds therefore give different `ctx` values whatever their `value` bytes are: a salt cannot equal a BLS public key, by construction. A plain container is used rather than an SSZ `Union`, which consensus-specs define but no fork uses, so not every SSZ library implements it. A node MUST refuse a `kind` other than these two.

A list of `LeafRange` is *canonical* when it has 1 to 16 entries, each with `first ≤ last`, sorted by `first`, and each entry's `first` is greater than the previous entry's `last + 1` (no overlap, no adjacency). The *registration leaf* is `leaf_ranges[0].first`.

*Share bundle.*

```python
class ShareBundle(Container):
    context: DealContext
    pubkey: Bytes40                               # P ‖ root
    vrf_root: Bytes40
    index: uint8                                  # this operator's position in operator_ids
    table_hash: Bytes32
    term_seeds: List[Bytes32, MAX_TERMS_PER_OPERATOR]
    pair_keys: List[Bytes32, MAX_OPERATORS]
    vrf_seed: Bytes32
```

- `term_seeds` holds `k_T` for every term `T` with `index ∉ T`, in the profile's term order.
- `pair_keys[j]` is `K_{index, j}` for `j ≠ index`, and 32 zero bytes at `j = index`. It has exactly `n` entries.

A node MUST refuse a bundle unless all of these hold:

1. `context.profile` is one it implements;
2. `(n, t)` is one of `(4, 3)`, `(7, 5)`, `(10, 7)`, `(13, 9)`, where `n = len(context.operator_ids)` and `t = context.threshold`;
3. `operator_ids` is strictly increasing, `index < n`, and `context.validator.kind` is `LABEL_BLS_PUBKEY` or `LABEL_SALT`;
4. `len(term_seeds) == C(n − 1, t − 1)`;
5. `len(pair_keys) == n`, `pair_keys[index]` is zero, and no other entry is zero;
6. `leaf_ranges` is canonical;
7. the SSZ encoding is canonical: re-encoding the decoded bundle gives the same bytes.

*Envelope.* A share bundle is encrypted to one operator as:

```python
MAX_KEM_CIPHERTEXT = 2**16

class ShareEnvelope(Container):
    kem_id: uint16                     # Operator PQ Encryption Keys SIP, KEM registry
    operator_id: uint64
    key_id: Bytes32                    # key ID of the operator's encryption key
    pubkey: Bytes40                    # the bundle's, in clear
    table_hash: Bytes32                # the bundle's, in clear
    kem_ciphertext: ByteList[MAX_KEM_CIPHERTEXT]
    nonce: Bytes12
    ciphertext: ByteList[32768]        # AES-256-GCM output, tag included
```

To encrypt `bundle` to operator `o` with its current encryption key `ek_o` (Operator PQ Encryption Keys SIP), of KEM `kem_id` and key ID `key_id`:

1. `(ss, kem_ciphertext) = KEM.Encaps(ek_o)`, for the KEM of `kem_id`;
2. `key = HKDF-SHA256(ikm = ss, salt = "", info = "ssv-pq-share-v0" ‖ BE_8(o) ‖ BE_2(kem_id) ‖ key_id ‖ pubkey, length = 32)`;
3. `nonce` is 12 random bytes;
4. `ciphertext = AES-256-GCM(key, nonce, plaintext = serialize(bundle), aad = BE_8(o) ‖ pubkey ‖ table_hash)`.

`pubkey` and `table_hash` are the bundle's, and are also written in clear in the envelope, so it can be decrypted from its own fields.

Decryption reverses this. It MUST refuse the envelope if `kem_id` is not a KEM it implements, if `key_id` names none of its own keys, if the tag fails, if `operator_id` is not the node's own, or if the decrypted bundle's `pubkey` and `table_hash` differ from the envelope's. AES-256 is chosen for its quantum margin, as in ERC-8519. How envelopes reach operators (on chain or off) is the registration SIP's.

*Helper table.*

```python
MAX_DEALT_LEAVES = 2**32

class ChainRecord(Container):
    masked: Vector[Bytes20, 2]          # m_{i,1}, m_{i,2}
    top: Bytes20                        # y_{i,3}

class LeafRecord(Container):            # 4,820 bytes
    chains: Vector[ChainRecord, 80]
    commitment: Bytes20                 # c_e

class HelperTable(Container):
    context: DealContext
    pubkey: Bytes40
    leaves: List[LeafRecord, MAX_DEALT_LEAVES]   # dealt leaves, range by range, increasing leaf
```

`table_hash = hash_tree_root(HelperTable)`. A node can thus prove one `LeafRecord` to a peer with an SSZ Merkle proof instead of shipping the table. The record of leaf `e` is at list position `k`, its position among the dealt leaves counted across the ranges in order. The registration leaf has a record like any other dealt leaf.

*Table file.* The published table file is `serialize(HelperTable)`, with no header, wrapper or compression. A transport may compress it in transit, but the file it delivers is these bytes. For `n` operators, `r` leaf ranges and `L` dealt leaves, the file is exactly

```
131 + 8·n + 8·r + 4,820·L bytes
```

48 bytes are the table's fixed part (two 4-byte offsets and `pubkey`). `83 + 8·n + 8·r` bytes are the `DealContext`: 70 fixed bytes, 13 bytes of `profile`, then the operator IDs and the ranges. The rest is one `LeafRecord` per dealt leaf. An operator knows `n`, `r` and `L` from its decrypted bundle, so it knows the size before fetching, and MUST stop reading a file that runs past it. One range of `2^18` leaves in a 9-of-13 cluster gives 1,263,534,323 bytes.

*Table checks.* A node MUST run these before signing with a table, and MUST refuse the table if any fails:

1. the file has exactly the size above, decodes as `HelperTable`, and re-encoding the decoded table gives the same bytes;
2. `hash_tree_root` of the table equals the share's `table_hash`, and the table's `context` and `pubkey` equal the share's;
3. `leaves` has exactly one record per dealt leaf;
4. the tree built from the records' `top` values, with surrogates as the profile defines, has root `pubkey[20:40]`, under the public parameter `pubkey[0:20]`.

After these checks every `top` value is bound to the public key. The node keeps the tree levels it computed, or recomputes them, to read authentication paths.

*Master keystore.* A staker who keeps the master seed stores it in a keystore with the layout of [ERC-8519](https://eips.ethereum.org/EIPS/eip-8519) version 5 (KDF, AES-256-CTR, checksum, 64-byte derived key), with these changes: `scheme` is `"ssv-prawns-v0-master"`, the secret is the 32-byte master seed, and `pubkey` is empty, since one master seed may serve several deals. The deal record of each deal, which holds its full `DealContext` and so its validator label, is stored next to it. A salt is needed to rebuild a deal; it is public, and also sits in the context of every share bundle and of the helper table. Neither file holds signing state.

*Storage at rest.* A node SHOULD keep decrypted bundles encrypted under its own storage key, as it keeps BLS shares today. A node MUST NOT write `term_seeds`, `pair_keys` or `vrf_seed` to storage in clear.

*Sizes.*

| Item | Size |
|------|------|
| `LeafRecord` | 4,820 B per dealt leaf |
| `ShareBundle` | about 0.5 KB (3-of-4) to 16.6 KB (9-of-13) |
| Helper table, `2^18` dealt leaves | about 1.26 GB |

**Security Considerations**

- **Harvest now, decrypt later.** A share bundle encrypted under RSA or any elliptic-curve scheme can be stored by anyone who sees it and read once a quantum computer exists. Shares are delivered before Izar and outlive it, so this matters even before then. The KEM MUST be post-quantum. The [Operator PQ Encryption Keys SIP](./pq_operator_encryption_keys.md) chooses it and gives the reasons.
- **The table is public.** It holds masked values, chain tops and commitments. Fewer than `t` operators cannot unmask any value. The table reveals which leaves the cluster can sign at; that is not secret, since signatures reveal their leaf.
- **Table substitution.** A node that signs with a table not bound to its share could reveal chain values for the wrong key, or check them against the wrong `top`. `table_hash` in the share and in the AAD prevents that.
- **Envelope binding.** The AAD binds the ciphertext to the operator, the public key and the table, so an envelope cannot be replayed to another operator or swapped between validators.
- **No signing state.** Neither file records which leaves were signed. Leaf records belong to the node, as in ERC-8519, and their format is the signing SIP's.
