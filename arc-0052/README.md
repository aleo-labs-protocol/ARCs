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

Every Aleo account is controlled by a Schnorr key on Edwards BLS12-377. A large enough quantum computer could forge those signatures and move any public balance or stake.

This ARC adds transparent accounts, or t-addresses, controlled by an ML-DSA-65 key (post-quantum) or an ECDSA P-521 key (classical). They hold public balances and stake in a new built-in program, `credits_t.aleo`, and move funds with a new native `Builtin` transaction that is signed directly instead of proven. T-addresses can also run validators, which sign batches with their new keys in the same committee as Schnorr validators.

This is the first stage of Aleo's move to post-quantum cryptography. It protects public funds and consensus signatures first, because they can be moved to new keys without changing the proof system. T-address balances are public. Private records are out of scope and will be addressed in later stages, and legacy accounts and `credits.aleo` don't change.

## Motivation

Making Aleo post-quantum means replacing account keys, validator keys, the proof system and the record model. The first two are the most direct way to steal funds or attack consensus, and they don't depend on the others, so this ARC starts there.

Public balances and bonded stake are protected by nothing but an account signature. Letting holders move them to an ML-DSA-65 key protects them now, without waiting for a post-quantum version of the proof system and record model.

The same goes for consensus. Batch certificates are signed with validator Schnorr keys, so forged signatures from enough stake could certify batches. Validators that sign with ML-DSA-65 remove that risk one at a time, with no flag day.

P-521 is there for operators and custodians whose HSMs and key services support NIST curves but not ML-DSA yet. It is not quantum-resistant. It's the same scheme ARC-51 adds for programs.

Transfers and bonds are a signature check and a few mapping writes. Proving them would mean verifying ML-DSA inside a circuit, which ARC-51 estimates at about 24 million constraints. Checked natively, a `Builtin` transaction is about 0.4 kB with a legacy signer and 5.3 kB with ML-DSA-65.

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
| `pool` | `u8` | `u64` (unused, see *Open questions*) |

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

`V_T` comes after ARC-51's `V25`, which provides the signature schemes. The first block of `V_T` creates the `credits_t.aleo` mappings, and transfers work from the next block. Transparent staking, and then legacy delegation to transparent validators, open at later heights set by the release.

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
- ARC-51, for the signature schemes.
- Wallets, SDKs, explorers and exchanges, which need to handle `aleot` addresses, `Builtin` transactions and `credits_t.aleo` balances.

### Backwards Compatibility

This is a consensus change from `V_T`. Existing accounts, programs and transactions work as before, and v1 headers and certificates are unchanged. Anything that parses blocks has to learn the new transaction variant, the two confirmed variants, and v2 headers, certificates and committees. Explorers that show staking rewards should read both programs.

## Security & Compliance

- Funds in an ML-DSA-65 account, and certificates from ML-DSA-65 validators, don't rely on discrete-log hardness. Legacy and P-521 accounts are still exposed to a quantum attacker, and moving funds is up to each holder.
- A t-address keeps its public key private until it first signs.
- Each body is tied to one network, genesis, recent state root and expiry, and its ID can only be confirmed once. Signatures use their own domains, separate from validator messages.
- P-521 signatures must be low-`s`, and the ID doesn't cover the signature, so re-signing can't produce a second valid transaction.
- Each `Builtin` transaction costs one native signature check before it reaches the mempool. They can be up to about 5.3 kB, which the storage fee and the 64-per-block cap keep in check.
- Mixed committees and v2 certificates are new consensus code. Each v2 certificate is bound to its genesis and its round's committee.
- At 116 characters, Bech32m can miss some errors with four or more wrong characters. Wallets should double-check addresses before large transfers.

## Open questions

1. `pool` is declared but never used. It should be specified or dropped.
2. Is a flat 1,000 microcredits right for staking calls, which write more than transfers?
3. An existing validator can't move to a t-address without unbonding first. Is a migration path needed?
4. Should t-addresses be able to delegate to legacy validators?
5. Should accounts be able to use ML-DSA-87 (category 5) as well as ML-DSA-65?

## References

- [ARC-51: ML-DSA-65 and P-521 Signature Verification Opcodes](../arc-0051)
- [FIPS 204, Module-Lattice-Based Digital Signature Standard](https://csrc.nist.gov/pubs/fips/204/final)
- [FIPS 186-5, Digital Signature Standard](https://csrc.nist.gov/pubs/fips/186-5/final)
- [BIP-350: Bech32m](https://github.com/bitcoin/bips/blob/master/bip-0350.mediawiki)
