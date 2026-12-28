---
arc: 54
title: "Post-quantum identities: a new form of `address`"
authors: Aleo Labs
discussion: https://github.com/aleo-labs-protocol/ARCs/discussions/170
topic: Protocol
status: Active
created: 2026-12-21
signature_domain: aleo-gov-54-v1
pass_threshold: 66
quorum_threshold: 66
voting_start: 25315000
voting_end: 25653000
snapshot: 25315000
---

> **Updated on 2026-12-28.** The update gives the bytes that a new identity signs for a deployment freeze vote. The earlier text gave them for a proof switch vote only. The update also moves the activation of this ARC from consensus version `V25` to `V26` or a later version. See [*Changes on 2026-12-28*](#changes-on-2026-12-28).

## Abstract

This ARC defines a second form of the `address` type. The new form is a 65-byte **identity**: a version byte and a 64-byte hash of the account's public keys. It lets validators, exchanges and holders of credits move to post-quantum signatures before a post-quantum proof system exists.

- An `address` value is an old address or a new identity. Existing mappings hold both. Program text does not change.
- A new identity commits to a signing key. It can also commit to an ML-KEM-768 key and a serial-number key, so that it can receive private records when a new proof system ships.
- A new identity acts through the signed transactions of [ARC-53](../arc-0053): a signed execution for transfers and staking, and a built-in transaction for validator votes. Each has a signature and no proof.
- There is one signature format for every use. Each use has its own context string.
- A Varuna proof never contains a new identity.

This ARC specifies the format and the rules for the first release. The private pool, program addresses and account migration are later work. [snarkVM#4055](https://github.com/aleo-labs-protocol/snarkVM/issues/4055) has the extended discussion.

## Motivation

An Aleo address is a point on a curve. A signature, a view key and a record's serial number all rest on the discrete logarithm of that curve. A quantum computer that solves discrete logarithms breaks all three.

Post-quantum keys are large. An ML-DSA-65 public key is 1,952 bytes and an ML-KEM-768 key is 1,184 bytes. Programs store an `address` in mappings, structs and records, and they compare addresses for equality. So the value that programs handle must stay small, and it must not change when a signing scheme or an encryption scheme is added.

The identity format must be final before validators and custodians create keys. A key that is created in the first release must still work when private records for new identities exist. [snarkVM#4054](https://github.com/aleo-labs-protocol/snarkVM/issues/4054) states the problems in full.

## Specification

### Terms

| Term | Meaning |
|---|---|
| Old address | Today's address: a point on the Edwards-BLS12-377 curve, 32 bytes |
| New identity | The 65-byte value that this ARC defines. Also called the short form |
| Identity | Any `address` value: an old address or a new identity |
| Long form | A new identity together with the data that a sender needs to encrypt a record to it |
| `BLAKE2b-512[d](x)` | The BLAKE2b hash of `x` with a 64-byte output and with `d` as the 16-byte personalization parameter. No key and no salt |
| `‖` | Concatenation of byte strings |

### Parameters

| Parameter | Value |
|---|---|
| Activation | Consensus version `V26` or a later version. It is after `V25`, which activates ARC-53 |
| `id_version` | `1` |
| `sig_scheme` | `1` ML-DSA-65. `2` ECDSA on P-521. `0` is never valid |
| `kem_scheme` | `0` no encryption key. `1` ML-KEM-768 |
| Reserved values | In `id_version`, `sig_scheme`, `kem_scheme` and an address kind byte, a value above 127 is reserved. It means "read more bytes to decide". The rule for those bytes is not defined yet |
| `domain_nk` | `"Aleo_Id_NkCommit"` |
| `domain_spend` | `"Aleo_Id_SpendKey"` |
| `domain_recv` | `"Aleo_Id_RecvKeys"` |
| `domain_identity` | `"Aleo_Id_Identity"` |
| `domain_keyless` | `"Aleo_Id_NoSigner"`. Reserved for identities that no key controls |
| Short form | 65 bytes |
| Long form, `kem_scheme` 1 | 1,378 bytes |
| Text form of a new identity | `aleo1`, 104 data characters and 6 checksum characters: 115 characters |
| Text form of a long form, `kem_scheme` 1 | `aleo1`, 2,205 data characters and 6 checksum characters: 2,216 characters |
| Literal variant index | `18`, for a new identity. `0` stays the old address |
| Address kind byte | `0` old address, 32 bytes. `1` new identity, 65 bytes |
| Pricing size of `address` | 65 bytes, from `V26` |

### The identity

A new identity has these inputs:

```
id_version          1 byte.
sig_scheme          1 byte.
signing_public_key  The public key of the signing scheme, in the bytes that the scheme defines.
kem_scheme          1 byte.
ek                  The encryption public key. Absent with kem_scheme 0.
nk                  64 bytes. The serial-number key. Secret. Absent with kem_scheme 0.
nk_pub              64 bytes.
```

It is computed in this order:

```
nk_pub      = BLAKE2b-512[domain_nk](nk)                          kem_scheme 1
              a free 64-byte tag; the default is 64 zero bytes    kem_scheme 0

spend_hash  = BLAKE2b-512[domain_spend](sig_scheme ‖ signing_public_key)

recv_hash   = BLAKE2b-512[domain_recv](kem_scheme ‖ nk_pub ‖ ek)  kem_scheme 1
              BLAKE2b-512[domain_recv](kem_scheme ‖ nk_pub)       kem_scheme 0

short form  = id_version ‖ BLAKE2b-512[domain_identity](spend_hash ‖ recv_hash)

long form   = short form ‖ spend_hash ‖ kem_scheme ‖ nk_pub ‖ ek  kem_scheme 1 only
```

- The short form is the identity. It is the value of an `address`.
- `id_version` fixes the hash function and the identity hash over `spend_hash ‖ recv_hash`. A `sig_scheme` value defines the input of `spend_hash`. A `kem_scheme` value defines the input of `recv_hash`. A new scheme value needs no new `id_version`.
- A long form is valid only if the short form at its start equals the short form that is computed from the rest. A wallet must make this check when it reads a long form.
- An identity with `kem_scheme` 0 has no long form and cannot receive a private record.
- The identity of a program, or of another signer with no key, will use `domain_keyless` in place of `domain_identity`. This ARC does not define its input.

### Signing schemes

| `sig_scheme` | Scheme | `signing_public_key` | Signature `sig` |
|---|---|---|---|
| `1` | ML-DSA-65: `ML-DSA.Verify` of FIPS 204 with an empty context string, as `mldsa65.verify` of ARC-51. Hedged or deterministic signing | 1,952 bytes, the public key encoding of FIPS 204 | 3,309 bytes |
| `2` | ECDSA on P-521 with SHA-512, as `ecdsa.verify.p521.sha512` of ARC-51 | 67 bytes: the compressed point of SEC 1 | 132 bytes: `r` and then `s`, each 66 bytes, big-endian, with `0 < r < n` and `0 < s < n` |

A node accepts a key only in the one encoding of its scheme:

- **ML-DSA-65.** Every string of 1,952 bytes is a key. A verifier must make the length checks and the hint check of FIPS 204.
- **P-521.** The bytes must be the compressed encoding of a point on the curve. The first byte is `0x02` or `0x03`, and the coordinate is less than the field modulus.

Both schemes are the schemes of [ARC-51](../arc-0051), with the same key bytes, signature bytes and checks. As in ARC-51, there is no low-`s` rule for P-521, so `(r, s)` and `(r, n − s)` are both valid. The ID of a signed transaction covers only its body, so this does not change an ID.

An identity with a P-521 key is not post-quantum. Its owner must move to a new identity before discrete logarithms are easy.

An ARC that adds a signing scheme must define the bytes of its public key and its signature, and the rule for a valid key.

### Encryption scheme and serial-number key

- `kem_scheme` 1 is ML-KEM-768 of FIPS 203. `ek` is the 1,184-byte encapsulation key. It must pass the encapsulation key check of FIPS 203 (section 7.2).
- `nk` is 64 secret bytes. A wallet can derive it from its seed. To spend a record, the circuit of the new pool checks `nk` against the `nk_pub` in the owner's identity and computes the serial number from `nk` and the record. This ARC does not define the serial-number function.
- With `kem_scheme` 0, `nk_pub` commits to nothing. An owner can set it to get more than one identity from one signing key.

### Signatures

Every signature by a new identity uses one rule:

```
digest     = BLAKE2b-512[context](short form ‖ message)
sig        = the signature of the scheme over digest

signature  = sig_scheme ‖ signing_public_key ‖ recv_hash ‖ sig
```

A verifier makes two checks:

1. It computes `spend_hash` from `sig_scheme` and `signing_public_key`, and then the identity hash from `spend_hash` and `recv_hash`, with the `id_version` of the signer. The result must equal the signer's identity.
2. It checks `sig` over the digest under `signing_public_key`.

A signature is 5,326 bytes for ML-DSA-65 and 264 bytes for P-521.

The digest covers the signer's identity. One signing key can belong to more than one identity, and a signature for one of them is not valid for another.

The digest does not cover the network. A validator must not use one signing key on two networks.

Each use has a context of 16 ASCII bytes:

| Context | Use | Message | Active from |
|---|---|---|---|
| `Aleo_Sig_PubCall` | A signed execution | The bytes of the call body (see "Signed transactions") | `V26` |
| `Aleo_Sig_BuiltIn` | A built-in transaction | The bytes of the action body (see "Signed transactions") | `V26` |
| `Aleo_Sig_Propose` | A batch that the validator proposes | The batch ID | `V26` |
| `Aleo_Sig_Endorse` | A batch that another validator proposes | The batch ID | `V26` |
| `Aleo_Sig_BftPeer` | The handshake between validators | The role of the signer and the hash of the handshake | `V26` |
| `Aleo_Sig_P2pPeer` | The handshake with clients and provers | The nonces of the two peers | `V26` |
| `Aleo_Sig_VoteMsg` | A vote in `protocol_vote` | The function tag and the bytes of the vote (see "Signed transactions") | `V26` |
| `Aleo_Sig_ProgOwn` | The owner's signature on a deployment | The deployment ID | A later ARC |
| `Aleo_Sig_Program` | A message that a program checks | The bytes of the message | A later ARC |
| `Aleo_Sig_Request` | A call in the new pool | Not defined yet | A later ARC |

The last three rows reserve the strings. A later ARC defines their use.

### Encodings

**Text.** A new identity and a long form are Bech32m text with the prefix `aleo`, as an old address is. The data is the bytes of the form. The last 6 characters are the Bech32m checksum of the whole text. A parser uses the length to tell the forms apart:

| Data | Text length | Form |
|---|---|---|
| 32 bytes | 63 characters | Old address |
| 65 bytes | 115 characters | New identity |
| 1,378 bytes | 2,216 characters | Long form, `kem_scheme` 1 |

A text of another length is not valid. An ARC that adds a `kem_scheme` adds the length of its long form.

- **One checksum rule.** Each form uses the constant and the generator of Bech32m (BIP-350). BIP-350 limits a text to 90 characters. Aleo does not apply this limit.
- **Padding.** The data of a long form is 11,024 bits in 2,205 characters. The one padding bit must be zero.
- **The long form does not contain the text of the new identity.** The two texts have the same first 109 characters: the prefix and the 104 data characters of the short form. Then the new identity has its checksum, and the long form has the rest of its data. The checksum of a new identity is not part of a long form.
- **The checksum does not replace the binding check.** It finds a typing or copying error before a wallet computes a hash. A wallet must still make the binding check of "The identity".

**Bytes and bits.** An old address keeps every encoding that it has today.

| Where the `address` is | Old address | New identity |
|---|---|---|
| A literal: mapping keys and values, inputs | Variant index `0`, then 32 bytes | Variant index `18`, then the 65 bytes. The literal type is still `address` |
| The bits of a plaintext | The type ID, the size `253`, then 253 bits | The same type ID, the size `520`, then the 65 bytes in order, each with its least significant bit first |
| Alone in a container | 32 bytes, no tag | Left to the implementation (see "Validators") |

A signed transaction already writes a kind byte for its signer. The batch header, the batch certificate and the committee do not. From `V26` they must hold a new identity and its signature (see "Validators").

### Signed transactions

A new identity acts through the two signed transactions of ARC-53. A signed execution (variant `4`) calls one of the six `credits.aleo` functions that ARC-53 allows: the transfer and the staking functions. A built-in transaction (variant `3`) carries `protocol_vote`. This ARC refines ARC-53 in five places. The envelope, the allowed functions, the function tag, the fee formula and the staking rule do not change.

1. **Signer kind 1.** The signer of a signed transaction is a kind byte and a body. Kind `1` is a new identity.
2. **Inputs.** An `address` input of a signed execution is a plaintext literal, and a new identity is the literal variant `18` (see "Encodings"). So a recipient, a validator, a delegator and a withdrawal address can each be an old address or a new identity. The node evaluates the body of the function with the signer as `self.signer` and `self.caller`, as in ARC-53. The body is evaluated and not proved, so consensus rule 1 holds. In the body, a new identity is an ordinary value, as in consensus rule 2.
3. **Authorization.** For a signer of kind 1, the authorization is the signer and then a signature. The context is `Aleo_Sig_PubCall` for a signed execution and `Aleo_Sig_BuiltIn` for a built-in transaction. The message is the bytes of the body. So a signature for one variant is not valid for the other, as with the two signature domains of ARC-53.
4. **Votes.** In `protocol_vote`, the entry of a voter of kind 1 is the kind, the identity and a signature with the context `Aleo_Sig_VoteMsg`. The message is the function tag and the bytes of the vote, for the deployment freeze and for each proof switch.
5. **State.** Balances and stake of new identities are entries in the existing `credits.aleo` mappings. The six functions of ARC-53 serve both kinds, and the kind does not select a program.

**Bytes.** Integers are little-endian, as in ARC-53.

```
signer         = 0 (u8) ‖ account address (32)                  an old address
               | 1 (u8) ‖ short form (65)                       a new identity

body           = the call body or the action body of ARC-53, with the signer written as above
authorization  = signer ‖ signature
signature      = 128 bytes (Schnorr)                            for a signer of kind 0
               | sig_scheme ‖ signing_public_key ‖ recv_hash ‖ sig    for a signer of kind 1
```

For a signer of kind 1, the message is the body, byte for byte as the transaction carries it:

```
digest = BLAKE2b-512["Aleo_Sig_PubCall"](short form of the signer ‖ call body)      a signed execution
digest = BLAKE2b-512["Aleo_Sig_BuiltIn"](short form of the signer ‖ action body)    a built-in transaction
```

The body ends with the signer, so the digest covers the identity twice. The kind byte is not part of the short form.

An `address` input of a signed execution is 35 bytes for an old address and 68 bytes for a new identity: the plaintext tag in one byte, the literal variant in two bytes, and the value.

The arguments of `protocol_vote` (tag 12) are:

```
arguments      = vote ‖ count (u8) ‖ entry, count times
vote           = network_id (u16) ‖ control (u8) ‖ parameters
parameters     = action (u8) ‖ duration (u32) ‖ nonce (u64) ‖ expires (u32)     control 0, the deployment freeze
               | action (u8) ‖ nonce (u64) ‖ expires (u32)                      the control key of a proof system
entry          = 0 (u8) ‖ account address (32) ‖ signature (128)     a voter of kind 0
               | 1 (u8) ‖ short form (65) ‖ signature                a voter of kind 1
```

`control` is the control key of ARC-53: `0` for the deployment freeze of ARC-48, and the key of a proof system for its proof switch (`1` for `varuna`). The control selects the parameters. A deployment freeze vote is 20 bytes, and a proof switch vote is 16 bytes. A thaw carries a `duration` of zero, as in ARC-48, so a deployment freeze vote is 20 bytes for a freeze and for a thaw. The integers are little-endian. The values are the members of the vote message of ARC-48 or of ARC-53, in the order above.

One rule covers both controls. A voter of kind 0 signs the fields of the vote message of the control, as in ARC-48 and ARC-53. A voter of kind 1 signs these bytes:

```
message = 12 (u8) ‖ vote                                        21 bytes for the deployment freeze, 17 for a proof switch
digest  = BLAKE2b-512["Aleo_Sig_VoteMsg"](short form of the voter ‖ message)
```

The first byte is the function tag of `protocol_vote`. Both controls use this tag. The control byte is in the signed bytes, and the two layouts have different lengths, so a signature for one control is not valid for another. The network, the nonce of the control and the expiry are in the signed bytes, as in the vote message. One list can hold voters of both kinds: each entry is verified by the rule of its kind, and the tally of ARC-53 counts them together.

| Vote | Kind 0 signs | Kind 1 signs |
|---|---|---|
| Deployment freeze (control `0`) | The fields of `{ aleo_protocol_controls: true, network_id, action, duration, nonce, expires }` | `12 ‖ network_id ‖ 0 ‖ action ‖ duration ‖ nonce ‖ expires` |
| Proof switch (control `k`) | The fields of `{ aleo_proof_switch: true, network_id, system, action, nonce, expires }` | `12 ‖ network_id ‖ k ‖ action ‖ nonce ‖ expires` |

A reader finds the length of a signature of kind 1 from its `sig_scheme` byte. A scheme that is not active has no encoding. The transaction ID is computed as in ARC-53, over the body, and does not cover a signature.

The fee formula of ARC-53 applies. With ML-DSA-65, a signed execution of `transfer_public` between two new identities is 5,722 bytes, and its minimum base fee is about 8,850 microcredits. For two old addresses the figures are 425 bytes and 2,730 microcredits, as in ARC-53. The figures for new identities are computed, not measured.

An old address uses a signed execution of `transfer_public` to pay a new identity, and a signed execution of `bond_public` to delegate to a validator that is a new identity.

### Consensus rules

1. **A Varuna proof never contains a new identity.** A new identity is not an input, an output, a record owner, a signer, a caller or a constant of a proved function. A node rejects a transaction or a deployment that breaks this rule.
2. **In a finalize scope, a new identity is an ordinary value.** Mapping operations, comparisons, struct construction and hashes use the encodings above. A conversion that needs a curve point, for example from `address` to `field` or `group`, fails.
3. **Before `V26`,** a node rejects every transaction, deployment and mapping value that contains a new identity.
4. **Pricing.** From `V26`, the type size of `address` for finalize pricing is 65 bytes. This also changes the fees of programs that use only old addresses. For example, a `set` on a mapping from `address` to `u64` costs 692 microcredits after the compute discount, not 560.

### Validators

From `V26`, a new identity can be a validator. It bonds with a signed execution, proposes and endorses batches, and votes.

- **A mixed committee.** A committee can hold old addresses and new identities at the same time. A certificate can carry signatures of both kinds. A quorum counts stake, and the kind of a validator does not change its weight. A validator that stays an old address keeps its key, its address and its Schnorr signatures, and it does nothing at `V26` except run the new software.
- **Signatures.** A proposal and an endorsement carry a signature in the format above, over the batch ID.
- **Containers.** The batch header, the batch certificate and the committee must hold a new identity where they hold an address, and a new signature where they hold a signature. This ARC does not define their byte layouts. They are left to the implementation.
- **IDs.** The batch ID, the certificate ID and the committee ID are computed as today, with BHP, over the new bytes. Their move away from BHP is a later stage, and a future ARC specifies it ([snarkOS#4917](https://github.com/aleo-labs-protocol/snarkOS/issues/4917)).
- **Moving.** Validators and delegators move one at a time, each when it chooses. There is no date by which all must move, and no step that the committee takes together. The committee and the stake mappings are keyed by `address`, so a validator cannot change its identity in place. It unbonds, and then bonds again with its new identity. Each delegator unbonds, and then delegates again. A delegator of either kind can delegate to a validator of either kind.
- **Keys.** A new signing key gives a new identity. There is no way to change the key of an identity.

### What this ARC does not specify

- The private pool for new identities: the proof system, the record format, the serial-number function and the key table of a proving request.
- A text form of a signature.
- `sign.verify` for a new signature, and deployments by a new identity.
- A new form of program address ([snarkVM#4061](https://github.com/aleo-labs-protocol/snarkVM/issues/4061)).
- Conversions and programs that must upgrade ([snarkVM#4069](https://github.com/aleo-labs-protocol/snarkVM/issues/4069)).
- Account and program migration ([snarkVM#4068](https://github.com/aleo-labs-protocol/snarkVM/issues/4068)).
- The byte layouts of the batch header, the batch certificate and the committee, which are left to the implementation, and the move of their IDs away from BHP ([snarkOS#4917](https://github.com/aleo-labs-protocol/snarkOS/issues/4917)).
- A shorter signature form for validators ([snarkVM#4072](https://github.com/aleo-labs-protocol/snarkVM/issues/4072)).
- A general call without a proof.

### Activation

This ARC activates at consensus version `V26` or a later consensus version, and always after `V25`. The rest of this document writes `V26` for whichever version that is.

This one version activates everything in this ARC: the new identity and its encodings, signer kind 1 and new identities in signed transactions, the consensus rules, the pricing size, and validators that are new identities. ARC-53 activates before it, at `V25`. So signed transactions exist when the first new identity can act, and from `V25` until `V26` only old addresses use them. The activation of `V25` does not activate any part of this ARC.

### Usage

- **Validators** create a new identity, bond with it through a signed execution, and sign batches with the new key.
- **A validator that is a new identity** does not sign a vote with `snarkos account sign`: that command signs the fields of the vote message with an account key. It signs the bytes of "Signed transactions" with the key of its identity. The `deployment-freeze` and `proof-switch` commands of ARC-48 and ARC-53 each get a `sign` step for this. The `payload`, `tally` and `submit` steps serve both kinds.
- **Exchanges and custodians** create new identities for deposits and withdrawals. One signing key in an HSM can serve many identities: each identity has its own `nk`, or with `kem_scheme` 0 its own tag.
- **Holders** move public credits from an old address to a new identity with a signed execution of `transfer_public`.
- **Until the new proof system,** a new identity can hold, transfer and stake credits, and a validator can vote. It can call only the six `credits.aleo` functions that ARC-53 allows in a signed execution. It cannot call another function or deploy a program. A program cannot pay it, with a record or with `transfer_public`: the recipient of a proved call is in the proof (consensus rule 1). An account of either kind pays it with a signed execution of `transfer_public`.

### Test Cases

Test vectors are to be added. They must cover:

- the identity of a fixed key set, for each `sig_scheme` and each `kem_scheme`, with every intermediate hash;
- the default tag and a nonzero tag with `kem_scheme` 0;
- a long form that fails the binding check in each field;
- a signature for each context, and a signature that is valid under one context and rejected under another;
- one signing key with two identities: a signature for one is rejected for the other;
- the P-521 cases of ARC-51: `r` or `s` equal to zero or at least `n`, an uncompressed key, and a point that is not on the curve;
- an `ek` that fails the FIPS 203 check;
- a reserved value above 127 in each version, scheme and kind byte;
- the literal, bit and text encodings, a text with fewer than 65 bytes of data that is not an old address, and a text with more than 65 bytes of data that is not a long form;
- the text of a long form, a long form with a wrong checksum, and a long form with a padding bit that is not zero;
- a proof transaction that contains a new identity in each position of consensus rule 1;
- a finalize scope that converts a new identity to `field`;
- the pricing of a `set` before and after `V26`;
- a signed execution of each staking function with addresses of both kinds, and a vote list with voters of both kinds, for the deployment freeze and for the proof switch;
- a vote signature of kind 1 for one control, action, duration, nonce, expiry or network, which no other vote accepts, and which no other context accepts;
- the signed bytes of three votes on network `1`, in hex:
  - disable `varuna`, nonce 0, expires 420: `0c010001010000000000000000a4010000`
  - freeze, duration 61, nonce 7, expires 420: `0c010000013d0000000700000000000000a4010000`
  - thaw, nonce 7, expires 420: `0c01000002000000000700000000000000a4010000`
- a batch that a new identity proposes, and a certificate with signers of both kinds that reaches a quorum only with both;
- a delegation in each of the four combinations of delegator kind and validator kind.

## Reference Implementations

None yet. A partial prototype of an earlier design is described in the comments of [snarkVM#4054](https://github.com/aleo-labs-protocol/snarkVM/issues/4054). It differs from this ARC in several places.

## Dependencies

- **snarkVM:** the `address` type and its encodings, the signature format, signer kind 1 in the signed transactions, the consensus rules, the pricing size, and a batch header, certificate and committee that hold a new identity and its signature.
- **snarkOS:** validator keys and signing, the two handshakes, and commands to create an identity and to sign.
- **SDK and wallets:** create and parse new identities, build signed transactions with a signer of kind 1, and create and check a long form.
- **Explorers and indexers:** the 115-character and 2,216-character text forms, the literal variant 18, and the address kind byte.
- **HSMs and custody systems:** ML-DSA-65 or P-521 signing over a 64-byte digest.
- **ARC-52 and ARC-53:** see "Relation to ARC-52 and ARC-53".

### Backwards Compatibility

This is a consensus change at one version, `V26`. Old addresses keep every encoding, and every stored value, transaction and block decodes as today. A node from before `V26` rejects literal variant 18 as an unknown variant.

No account has to move at `V26` or at any later date that this ARC sets. Old addresses keep working: transactions with proofs, signed transactions, staking and validator signatures. Validators and delegators move to new identities one at a time, and the committee can hold both kinds for as long as needed.

Two things change for existing users:

- Finalize fees rise for programs that use `address` in mappings, because of the pricing size.
- A tool that assumes that an address is 63 characters or 32 bytes must be updated before it meets a new identity.

## Security & Compliance

- **Hash sizes.** The owner of an identity chooses every input of its hashes. So each hash needs collision resistance, and each is 64 bytes. A collision in `nk_pub` or `recv_hash` gives one record two serial numbers, which is a double spend.
- **Poseidon and BHP.** This ARC adds no use of either. Old addresses, program addresses and the old pool still depend on them.
- **P-521.** It is the classical scheme of ARC-51. It gives no protection against a quantum computer. A P-521 signature has two valid forms, as in ARC-51.
- **No key rotation.** A stolen signing key cannot be replaced. The owner moves to a new identity.
- **Linkability.** A signature shows the signing public key and `recv_hash`. Identities that share a signing key are linked at their first signature.
- **Key reuse across networks.** The digest does not cover the network. See "Signatures".
- **Deployment freeze vote.** The deployment freeze vote of ARC-48 runs in a program, `submit_votes`, with its signature checks inside a proof. The call takes the whole committee as a public input, not only the voters, and it converts each member to a `field`. A new identity cannot be an input of a proof and cannot be converted to a `field`. So a validator that is a new identity cannot sign this vote, and while the committee holds one new identity, no validator can cast it. This vote moves to the built-in `protocol_vote` at `V25`, before `V26` lets a new identity join the committee. There the node tallies it, and a validator of either kind can sign it. ARC-53 specifies the built-in.
- **The first release fixes the format.** If the design of the private pool needs a key that the identity does not commit to, identities with `kem_scheme` 1 from the first release cannot receive private records, and their owners create new identities.

## Rationale

This section is a summary. [snarkVM#4055](https://github.com/aleo-labs-protocol/snarkVM/issues/4055) has the full discussion and the alternatives.

- **One type.** `address` holds both forms, so that existing mappings and program text do not change. A new type would need a change to every program that holds an address.
- **A hash, not the keys.** Programs compare and store identities, so the value is small and has a fixed size. The keys are bound by hash, so a sender that gets a wrong long form fails at proving time and does not send a record to a key that the payee does not hold.
- **Serial-number key in the identity.** An ML-DSA signature is not unique, and a key in an HSM cannot be a witness in a proof. So the signing key cannot fix serial numbers as it does today. The identity must bind a separate key, or a record has more than one serial number.
- **No salt.** A different `nk`, or a different tag, already gives one signing key many identities.
- **`kem_scheme` inside `recv_hash`, and personalization strings.** The input of the identity hash is then exactly 128 bytes, which is one BLAKE2b block.
- **A 64-byte hash of `ek`.** ML-KEM computes a 32-byte hash of `ek`, but it was not sized for collision resistance against the owner of the key.
- **A checksum on the long form.** Six more characters in 2,216 cost little, and they find a copying error before a wallet does any other work. The long form does not repeat the checksum of the new identity inside its data: a parser tells the forms apart by length, so the long form does not need to contain the text of the new identity.
- **A digest with a context.** One rule serves every scheme. ML-DSA has a context field and ECDSA has none. An HSM signs 64 bytes for every message.
- **The schemes of ARC-51.** A node then has one ML-DSA-65 verifier and one P-521 verifier, with one set of rules.
- **The signature carries the key.** The identity is a hash, so a verifier needs the key and `recv_hash` to check a signature. This costs about 2 KB for each ML-DSA-65 signature. A shorter form for validators can come in a later ARC ([snarkVM#4072](https://github.com/aleo-labs-protocol/snarkVM/issues/4072)).
- **State in `credits.aleo`.** A second credits program needs an alias address for each validator and a second copy of the staking logic.
- **Proofs never contain a new identity.** An ML-DSA-65 check costs about 24 million constraints in Varuna, and a change to the circuit type of `address` changes the verifying key of every deployed program.
- **No network ID in the digest.** Validators have no good reason to use one key on two networks.

### Changes on 2026-12-28

This ARC was updated while its vote was open. The update changes the activation and one signing rule, and adds text:

1. **A new identity signs a deployment freeze vote.** The earlier text gave the vote of `protocol_vote` as 16 bytes with a `system` byte. That is the proof switch vote only. ARC-53 also carries the deployment freeze of ARC-48 in `protocol_vote`, under control key `0`, and its vote has a `duration`. The text now gives the bytes of both votes. This resolves a [review comment](https://github.com/aleo-labs-protocol/ARCs/pull/169#discussion_r5043493856) on the proposal.
2. **One function tag.** The earlier text said that a later vote of another kind uses another tag. Both controls of ARC-53 use tag `12`. The control byte in the signed bytes separates them.
3. **The activation moves from `V25` to `V26` or a later version.** `V25` activates ARC-53, and this ARC follows in a later consensus version. The pricing size of `address` moves with it, so finalize fees do not rise at `V25` because of this ARC.
4. **Nothing else changes.** The identity, the encodings, the contexts, the digest, the consensus rules, the pricing size, the entry format, the bytes that a new identity signs for a proof switch vote and what an old address signs are as before.

### Relation to ARC-52 and ARC-53

- This ARC supersedes ARC-52 in these parts: the format of the new address, the meaning of address kind 1, and the second credits program with its alias address and its own function tags.
- This ARC refines ARC-53 in the five places that "Signed transactions" lists.

## References

- [snarkVM#4054](https://github.com/aleo-labs-protocol/snarkVM/issues/4054): the problem statement.
- [snarkVM#4055](https://github.com/aleo-labs-protocol/snarkVM/issues/4055): the proposal and the extended discussion.
- [snarkOS#4917](https://github.com/aleo-labs-protocol/snarkOS/issues/4917): the batch header, the move of the batch, certificate and committee IDs away from BHP.
- [ARC-48: Deployment Freeze by Validator Vote](../arc-0048)
- [ARC-51](../arc-0051)
- [ARC-52](https://github.com/aleo-labs-protocol/ARCs/pull/164)
- [ARC-53: Proof switch](../arc-0053)
- FIPS 203, Module-Lattice-Based Key-Encapsulation Mechanism Standard
- FIPS 204, Module-Lattice-Based Digital Signature Standard
- SEC 1: Elliptic Curve Cryptography, version 2.0
- The BLAKE2 specification, and RFC 7693
- BIP-173 and BIP-350
