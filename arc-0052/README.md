---
arc: 52
title: Transparent Accounts (T-Addresses)
authors: Aleo Labs
discussion: # TBD
topic: Protocol
status: Draft
created: 2026-12-17
---

## Abstract

Aleo accounts are secured by Schnorr signatures and Diffie-Hellman encryption on Edwards BLS12-377. A large enough quantum computer could break the discrete log on that curve, and with it both.

This ARC is the first step toward post-quantum Aleo accounts. It adds t-addresses: transparent accounts controlled by an ML-DSA-65 key (FIPS 204, post-quantum) or an ECDSA P-521 key (FIPS 186-5, classical). A t-address can hold a public balance, stake, and run a validator. Its transactions use a new native `Builtin` type that carries a signature instead of a proof, and its balances and stake live in a new built-in program, `credits_t.aleo`. Nothing about it goes through Varuna.

Private accounts come later, as z-addresses that add an ML-KEM-768 view key for receiving private records. Existing addresses keep working as they do today.

## Motivation

### What has to change

An Aleo address today is one point on Edwards BLS12-377, and it is both the view key and the spend key. As a view key, it is the public key that records are encrypted to, through a Diffie-Hellman exchange with the record nonce. As a spend key, it commits to the Schnorr key that signs transitions, inside the circuit, and that validators use to sign batches. The address is the public key itself, not a hash of it, so anyone who can solve discrete log on the curve can recover the view key of every address that has been shared, and forge its signatures.

These two failures are different. A signature only needs to hold until the funds move, so migrating to a new key in time fixes it completely. Encryption has no such fix. Record ciphertexts and nonces stay on chain, so an attacker can collect them now and decrypt them later. Both the spend key and the view key need post-quantum replacements.

### Why two kinds of address

No post-quantum key can be both a KEM public key and a signing public key, so a new private address needs two: an ML-KEM-768 view key to receive records, and a signing key such as ML-DSA-65 to spend. The signing key can be replaced by its hash, as Bitcoin does with pay-to-hash addresses, because the signer reveals it when it signs. The KEM key can't, because the sender needs the whole key to encapsulate to it. An ML-KEM-768 public key alone is 1,184 bytes, so any address that carries one is over a kilobyte.

Many of Aleo's biggest users never receive private transfers. Exchanges, custodians and bridges like NEAR deal only in public deposits and withdrawals. Making their addresses carry a key they'll never use would break their systems for no benefit.

So we propose two kinds of address. A t-address has only a hashed spend key. It's 65 bytes, close to today's 32, and it's all an exchange or bridge needs. A z-address adds the ML-KEM-768 view key for private records. Zcash uses the same split, so many users and integrators already understand it.

### Staged rollout

Having two kinds of address also lets us ship in stages, which is a strong reason on its own.

Private transfers need a new proving system. Aleo proves record encryption and checks spend signatures inside Varuna circuits, and ML-KEM and ML-DSA are both built on standard hashes that are expensive there; ARC-51 estimates about 24 million constraints to verify one ML-DSA-65 signature. Moving to a binary-field proving system will take time.

T-addresses don't wait on it. Their signatures are verified natively by validators and never go into a circuit, so they can ship now. Validators can start signing with post-quantum keys first, one at a time, by registering under a t-address, which protects consensus long before private transfers are ready. Holders can move public funds and stake at the same time. With a single address type, nothing could ship until everything was ready.

Ethereum and Zcash took the same path. Ethereum is moving validators first, and Zcash is shipping post-quantum transparent addresses before private ones.

### Crypto-agility

A t-address is a one-byte scheme tag followed by a BLAKE2b-512 hash of the tag and the public key, not the key itself. So every t-address is 65 bytes, whether the key behind it is a 1,952-byte ML-DSA-65 key or a 67-byte compressed P-521 key.

That means we can add signing schemes later, such as a hash-based scheme or ML-DSA-87, by assigning each a new tag and defining its key and signature encodings. The address length, its text form, and how wallets, exchanges and `credits_t.aleo` store it all stay the same. Post-quantum cryptography is still settling, and this lets Aleo add or retire schemes without another address change.

### Why ML-DSA-65 and P-521

ML-DSA-65 is a NIST standard (FIPS 204) built on the same module-lattice assumptions as ML-KEM-768, at the same security level, NIST category 3. HSMs and hardware wallets support it or plan to, and NEAR, Stellar and others already use it for accounts.

P-521 lets custodians whose HSMs support NIST curves, but not ML-DSA yet, move off BLS12-377 keys now. Like any elliptic-curve scheme it falls to Shor's algorithm, so they'll need to move again later.

We're leaving out hash-based signatures for now. The standardized one, SLH-DSA (FIPS 205), is slow to sign on hardware wallets and slow to verify, including in circuit. The faster variants other chains use, such as XMSS and SHRINCS, are each custom, and several are stateful, which breaks custodians' HSM backup and recovery. One can be added later under a new tag.

## Specification

### Addresses

```
t-address = scheme (1 byte) ‖ BLAKE2b-512(scheme ‖ public_key) (64 bytes)
```

| Scheme | Tag | Public key | Signature |
|---|---|---|---|
| ML-DSA-65 (FIPS 204) | `0x01` | 1,952 bytes | 3,309 bytes, deterministic |
| ECDSA P-521, SHA-512 (FIPS 186-5) | `0x02` | 67 bytes, compressed SEC1 | 132 bytes, `r ‖ s` big-endian, low-`s` only |

The text form is Bech32m with the prefix `aleot`, and it is always 116 characters. That is longer than BIP-173's 90-character limit, so decoders have to allow it. Anything with another length, an unknown tag or non-zero padding is invalid.

The address doesn't include the public key. The key is revealed the first time the account signs, and it must hash to the address.

A new scheme is added by assigning an unused tag and specifying its public key and signature encodings and how they are verified. Decoders reject tags they don't know, so a new scheme activates at a consensus version like any other change.

### `credits_t.aleo`

`credits_t.aleo` is built in, like `credits.aleo`. It is defined in snarkVM at edition 0 and can't be deployed, upgraded or imported. Its mappings are created, empty, in the first block of `V_T`.

| Mapping | Key | Value |
|---|---|---|
| `account` | `[u8; 65]` | `u64` |
| `bonded` | `[u8; 65]` | `{ validator: [u8; 65], microcredits: u64 }` |
| `unbonding` | `[u8; 65]` | `{ microcredits: u64, height: u32 }` |
| `committee` | `[u8; 65]` | `{ is_open: bool, commission: u8 }` |
| `delegated` | `[u8; 65]` | `u64` |
| `withdraw` | `[u8; 65]` | `[u8; 65]` |
| `metadata` | `u8` (0 committee count, 1 delegator count) | `u32` |
| `pool` | `u8` | `u64` |

Keys are t-address bytes. A legacy account delegating to a transparent validator is keyed as `0x00 ‖ legacy address ‖ zero padding`.

### The `Builtin` transaction

`Builtin` is a new transaction variant (tag 3). It has no transitions and no fee transition. One signer authorizes the call and pays for it.

```
transaction   = version ‖ 3 ‖ id (32) ‖ body ‖ authorization
body          = 1 (u8) ‖ network (u16) ‖ genesis (32) ‖ function (u8) ‖ arguments
                ‖ salt (32) ‖ state_root (32) ‖ expires_at (u32) ‖ base_fee (u64) ‖ priority_fee (u64)
                ‖ signer_kind (u8: 0 legacy, 1 t-address) ‖ signer (32 or 65)
authorization = legacy:    address (32) ‖ Schnorr signature (128)
              | ML-DSA-65: public key (1,952) ‖ signature (3,309)
              | P-521:     public key (67) ‖ signature (132)
```

Integers are little-endian, and trailing bytes are invalid.

The signer signs the body under the domain `aleo/builtin/v1`. ML-DSA-65 uses it as the context string. P-521 and Schnorr sign `aleo/builtin/v1 ‖ body`.

The intent ID is `BHP1024("aleo/builtin/intent/v1" ‖ body)`, and the transaction ID is the Merkle root of a single leaf `{ variant: 3, index: 0, id: intent }`. Because the ID covers the body and not the signature, signing the same body twice gives the same ID.

| Tag | Call | Signer | Effect |
|---|---|---|---|
| 0 | `transfer_in(recipient, amount)` | legacy | `credits.aleo` balance to `credits_t.aleo` |
| 1 | `transfer(recipient, amount)` | t-address | within `credits_t.aleo` |
| 2 | `transfer_out(recipient, amount)` | t-address | `credits_t.aleo` balance to `credits.aleo` |
| 3 | `bond_validator(withdrawal, amount, commission)` | t-address | see *Staking* |
| 4 | `bond_public(validator, withdrawal, amount)` | t-address | |
| 5 | `unbond_public(staker, amount)` | t-address | |
| 6 | `claim_unbond_public(staker)` | t-address | |
| 7 | `set_validator_state(is_open)` | t-address | |
| 8 | `bond_legacy(validator, withdrawal, amount)` | legacy | |
| 9 | `unbond_legacy(staker, amount)` | either | |
| 10 | `claim_legacy(staker)` | either | |

The tag has to match the call and the kinds of address involved. Legacy-to-legacy transfers stay in `credits.aleo`.

A `Builtin` transaction is valid only if:

- `network` and `genesis` match the chain;
- the block height is below `expires_at`, which is not 0;
- `state_root` is a canonical root from an earlier block;
- its ID hasn't been used, in the ledger or the block;
- `base_fee` is at least 1,000 microcredits plus the storage cost of the whole transaction, priced as for executions, and the total fee is at most `MAX_FEE`;
- the public key hashes to the signer and the signature verifies;
- the block holds at most 64 of them.

Finalize takes the fee from the signer's `account`, then runs the call atomically. If the signer can't pay the fee, the transaction is aborted. If the call fails, for example on an insufficient balance or a staking rule, it is rejected: the fee is kept, nothing else changes, and the ID is used up. Otherwise it is accepted. As with executions, the base fee is burned and the priority fee goes into the block reward.

Blocks record these with two new confirmed variants, `AcceptedBuiltin` (tag 4) and `RejectedBuiltin` (tag 5), which carry their finalize operations. A block checker re-runs finalize and requires an exact match.

### Staking

Transparent staking follows `credits.aleo`, with the same minimums: 100 credits of validator self-stake, 10M credits per validator, and 10,000 credits per delegator. Each bond call moves at least 1 credit, and unbonding takes 360 blocks. Beyond that:

- A validator's withdrawal address must differ from the validator, and its commission (at most 100) is fixed at the first bond.
- A closed validator doesn't accept new delegators.
- A delegator is unbonded by its own withdrawal address, or removed by the validator's. A validator that falls below 10M credits or its self-stake minimum leaves the committee.
- Anyone can claim a matured unbond. The funds go to the withdrawal address, in whichever program matches its kind.
- With `bond_legacy`, a legacy account delegates to an open transparent validator, paying from `credits.aleo`. It can't also have stake in `credits.aleo`, and its withdrawal address may be either kind.

Legacy accounts can delegate to either kind of validator. T-addresses can delegate only to transparent validators.

The committee and delegator limits apply to both programs together: at most `MAX_CERTIFICATES` validators and 100,000 delegators in total.

### Committee and rewards

At each block reward, the VM builds one committee from both programs, with legacy members first and transparent members after them, sorted by t-address. It runs the existing reward calculation over everyone and writes the results back to each program. Transparent rewards compound into `bonded` and `delegated`.

In the committee, a transparent validator appears under an alias address, `hash_to_group_bhp512("aleo/credits_t/roster/v1" ‖ t-address)`, which nobody holds a Schnorr key for. A legacy account can't stake in `credits.aleo` under an alias, or if it already has a transparent position.

Committee v2 adds the transparent members to the end of the v1 encoding as `u16 count` followed by `(u16 member index, t-address)` pairs in index order, and adds them to the committee ID preimage under `aleo/credits_t/committee/v2`. The genesis committee can't be mixed.

### Validator signatures

Transparent validators sign with their t-address key, inside a tagged envelope: 0 Schnorr, 1 ML-DSA-65 (5,262 bytes), 2 P-521 (200 bytes). Each role has its own domain: `aleo/validator/batch-author/v1`, `aleo/validator/batch-endorsement/v1` and `aleo/validator/peer-auth/v1`. For batches they sign

```
network (u16) ‖ genesis ‖ committee_id ‖ round (u64) ‖ batch_id ‖ u32 length ‖ unsigned batch
```

Schnorr validators keep signing the batch ID as they do now.

A batch header uses v2 (`2 ‖ genesis ‖ v1 fields ‖ author signature`) only when its author is transparent. A certificate uses v2 (`2 ‖ genesis ‖ header ‖ u16 count ‖ signatures`) when the author or any endorser is transparent. Everything else stays v1.

A v2 certificate must name the committee for its round, and every signer must be in that committee with the scheme it signed with. The stake quorum is checked as today. A subdag that contains a v2 certificate must also have at most `MAX_CERTIFICATES` certificates per round, filed under the right round, with no repeated author.

### Activation

The first block of `V_T` creates the `credits_t.aleo` mappings, and transfers work from the next block. Transparent staking, and then legacy delegation to transparent validators, open at later heights set by the release.

### Test Cases

- The NIST ACVP ML-DSA-65 key (keyGen group 2, case 26) encodes to `aleot1q95me3zykv46z2nnvhvzsdgve94cvga8x0e6kcsxfmvqrpzkf37sfttyfjq7mnkcy3ztyatl77288j5smh9l33c3k6jp62z9fuhdhcxr0m370d`, and the P-521 generator to `aleot1qf00cwmhv4un4ans295zus4q28v67galvpljt7tg3j8trswz94n5j6ywuggjaw3nu7hhuztwk7qetaz3ldsygqy3ag8j2vcttl05mectnke2kl`.
- A canonical `transfer_in` encoding round-trips to the same bytes and ID.
- Each validity rule above rejects on its own, including a key that doesn't hash to the signer, a high-`s` P-521 signature and a wrong domain.
- An unpayable fee aborts, a failed call keeps only the fee, and the block builder and checker always agree.
- Each staking rule, the shared limits in either order, and each delegation combination, including the refused one.
- A mixed committee round-trips, and its rewards match a single-program calculation.
- Certificates with all three schemes verify. A wrong committee, wrong genesis, an alias signing with Schnorr, or an unknown signer is rejected.
- Before `V_T`, `Builtin` transactions, v2 formats and `credits_t.aleo` are refused, and replay from genesis gives the same roots.

## Reference Implementations

Links to the snarkVM and snarkOS changes will be added.

## Dependencies

- snarkVM, for everything above.
- snarkOS, for `Builtin` transactions in the mempool and REST API, validator signing and peer authentication with the new keys, and CLI commands.
- Wallets, SDKs, explorers and exchanges, which need to handle `aleot` addresses, `Builtin` transactions and `credits_t.aleo` balances.

### Backwards Compatibility

This is a consensus change from `V_T`. Existing accounts, programs and transactions work as before, and v1 headers and certificates are unchanged. `credits.aleo` keeps its code, but its staking calls also check the shared validator and delegator limits, and reject addresses that are transparent aliases or that already have a position in `credits_t.aleo`. Anything that parses blocks has to learn the new transaction variant, the two confirmed variants, and v2 headers, certificates and committees. Explorers that show staking rewards should read both programs.

## References

- [ARC-51: ML-DSA-65 and P-521 Signature Verification Opcodes](../arc-0051)
- [FIPS 204, Module-Lattice-Based Digital Signature Standard](https://csrc.nist.gov/pubs/fips/204/final)
- [FIPS 186-5, Digital Signature Standard](https://csrc.nist.gov/pubs/fips/186-5/final)
- [BIP-350: Bech32m](https://github.com/bitcoin/bips/blob/master/bip-0350.mediawiki)
