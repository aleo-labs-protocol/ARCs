---
arc: 53
title: "Proof switch: validators vote to stop accepting a proof system"
authors: Aleo Labs
discussion: https://github.com/aleo-labs-protocol/ARCs/discussions/166
topic: Protocol
status: Active
created: 2026-12-15
signature_domain: aleo-gov-53-v1
pass_threshold: 66
quorum_threshold: 66
voting_start: 25201000
voting_end: 25653000
snapshot: 25201000
---

> **Updated on 2026-12-28.** The update adds text and changes no rule. It gives the bytes of the arguments of `protocol_vote` for both controls, and it states in one place what a validator signs for each control. See [*Changes on 2026-12-28*](#changes-on-2026-12-28).
>
> **Updated on 2026-12-23**, before any stake had voted. The update changes names only. The transaction that the text of 2026-12-22 called a *proof-less execution* is a *signed execution*, and the two variants together are *signed transactions*, after a review comment on the reference implementation: the name says what authorizes the transaction, not what it lacks. Three strings that a wallet uses change with the name: the transaction variant `SignedExecution`, the intent `"aleo/signed_execution/intent/v1"` and the signature domain `aleo/signed_execution/v1`. No rule, format, byte tag, fee or activation changes. See [*Changes on 2026-12-23*](#changes-on-2026-12-23).
>
> **Updated on 2026-12-22**, after the vote opened and before any stake had voted. The update splits the transaction without a proof into two transaction variants: the *signed execution*, a call of a program function whose finalize the node runs, and the *built-in*, an action in node code. It gives the signed execution a general format (program, edition, function, inputs) and a general mechanism (the node evaluates the body of the function and runs its finalize, and copies no part of `credits.aleo`), moves ARC-48's deployment freeze vote into the `protocol_vote` built-in at `V25`, and no longer treats signed calls of other programs as out of consideration. The signed fee, the vote, the consensus rule while a system is disabled and the activation at `V25` do not change. See [*Changes on 2026-12-22*](#changes-on-2026-12-22).

## Abstract

This ARC lets validators stop the network from accepting the proofs of a named proof system by an on-chain, stake-weighted vote, while public credits keep moving. The software supports one proof system today, `varuna`; the mechanism is the same for every system added later.

- From consensus version `V25`, a public fee (`credits.aleo/fee_public`) can be authorized by the payer's account signature instead of a Varuna proof. Wallets already produce this signature when they authorize a fee; they can stop proving it. A proof-authorized `fee_public` stays valid. Transaction IDs do not change.
- From `V25`, a **signed execution** moves public credits between two addresses, or bonds, delegates, unbonds and claims stake, with one account signature and no proof. It is a new transaction variant that names a program function and its public inputs. The node evaluates the function and runs its finalize, both as the program defines them. This ARC allows six functions of `credits.aleo`. It pays a public fee, and is available at all times, not only in an emergency.
- From `V25`, validators can vote to **disable, by name, any proof system the software supports**, and to enable it again. The vote names one system; each system has its own switch. They sign a short message with `snarkos account sign`, as for ARC votes and ARC-48. Anyone submits the signatures in a **built-in**, `protocol_vote`: a second new transaction variant, for an action that the node implements in its own code, with no program function and no proof. The node tallies them against the committee by stake; a submission carrying `total * 2 / 3 + 1` of committee stake passes. The vote is never inside a proof, so a forged proof cannot cast it, and it works while proofs are refused.
- From `V25`, ARC-48's **deployment freeze vote** is cast in the same built-in. Validators sign the message they sign today, and the node tallies it as it tallies the proof switch vote. An execution of `aleo_protocol_controls.aleo/submit_votes` is refused from then on. So every vote on a protocol control is tallied in node code, works while proofs are refused, and cannot be forged with a forged proof.
- From the block after a disable passes, every transaction that rests on a proof of the disabled system is refused: a deployment is frozen (as in ARC-48) and an execution is **rejected with its fee charged** if its fee is a signature, and aborted, uncharged, if not. No proof of the disabled system is verified. Nodes refuse such transactions at the edge. Because `varuna` is the only system today, disabling it stops every deployment and every execution.
- The disabled state is **indefinite**. It ends only when the same quorum passes an enable vote.
- While `varuna` is disabled, signed transfers, signed staking, the vote, block production and staking rewards continue, so the committee can still change. Every program call stops, including every private record operation. Deployments stop. Private balances are frozen in place; they are not lost.

## Motivation

Aleo's proof system, Varuna, rests on a polynomial commitment over the BLS12-377 pairing groups. Account signatures (Schnorr over the embedded curve, with Poseidon) and the ledger hashes (BHP and Poseidon) do not use the pairing. If the pairing assumption fails, or BLS12-377's pairing groups are judged too weak, today's only response is to stop the chain: a network upgrade takes days, and until it lands a forged proof can mint credits, drain program balances, and forge an ARC-48 thaw. This ARC is the contingency for that day. It does not assess any particular attack; it gives the network a response that is faster than a release and milder than a halt.

1. **A switch validators can throw.** When Varuna is judged unsound, a two-thirds quorum can stop every proof from being accepted, from the next block, with no release. The chain keeps producing blocks and paying rewards. Public credits keep moving through transactions that need no proof. A new proof system can then ship on a normal schedule.
2. **A transfer path that needs no proof.** Exchanges, custodians and validators can move public credits with one signature at all times. Because the path is in daily use before any emergency, it is exercised, supported by wallets, and cheap for nodes to check.
3. **A cheaper fee check.** The fee proof is the one Varuna verification every deployment and execution pays today. A transaction whose fee is a signature needs one pairing-based verification less, and its wallet proves one proof less, independent of any emergency.

The switch is per proof system, not a property of Varuna. When a second proof system ships, the network may accept both for a time, and may also accept or require a combination of the two, in which a transaction carries a proof from each. Validators can then choose by name which of these the network accepts, and can disable all of them. In the scenario above, the network disables `varuna`, a release adds the replacement, and programs resume on the replacement while `varuna` stays off.

ARC-48 notes that its own vote is an execution with the signature checks inside the proof, so an attacker able to forge proofs could forge a thaw. A control whose purpose is to distrust proofs must not depend on one. The vote in this ARC is tallied in node code, and from `V25` ARC-48's vote is tallied there too.

## Specification

### Parameters

| Parameter | Value |
|---|---|
| Signed `fee_public` accepted; signed transfers, staking and `protocol_vote` accepted; switch enforced | `V25` |
| Proof `fee_public` | Stays valid. This ARC sets no version that refuses it |
| Threshold (disable and enable) | `total * 2 / 3 + 1` of committee stake (`Committee::quorum_threshold`) |
| Vote list length | 64 `(address, signature)` entries |
| Default vote `expires` | 28,800 blocks (~1 day) after the message is printed (a `snarkos` default, not a protocol parameter) |
| Controls of `protocol_vote` | The deployment freeze of ARC-48, control key `0u8`; the proof switch of each proof system, under the system's control key |
| `submit_votes` executions | Refused from `V25`. The program, its mappings and its verifying key stay |
| Proof systems | `varuna`, control key `1u8`. An ARC that adds a proof system, or a combination of systems, names it and assigns the next key |
| Switch state, per system | `aleo_protocol_controls.aleo/freeze[k]` and `nonce[k]`, where `k` is the system's control key |
| Disable window | `{ start: H + 1, end: u32::MAX }` for a vote passed in block `H`; indefinite |
| Delay | 0 blocks beyond the one implied by reading committed state |
| Compute spend of a signed transaction | `transfer_public`: the finalize cost of `credits.aleo/transfer_public` after the ARC-5 discount, 1,305 microcredits from `V25`. `protocol_vote`: 992 plus about 2,700 per entry; 108,976 for 40 entries and 173,767 for 64 |
| `OPERATION_COST` | 1,000 microcredits per signed transaction |
| Storage term of a signed transaction | `n` microcredits for one of `n` bytes up to 5,000; `floor(n² / 5,000)` above (the execution storage formula) |
| Transaction variants | `3`, `Builtin`; `4`, `SignedExecution` |
| Functions allowed in a signed execution | `credits.aleo`: `transfer_public`, `bond_validator`, `bond_public`, `unbond_public`, `claim_unbond_public`, `set_validator_state` |
| Function tags of a built-in | 12 `protocol_vote`. This ARC uses no other tag; ARC-52 proposes tags 0–10 |
| Signer kinds | `0`, an account address. This ARC refuses every other kind; ARC-52 adds kinds for transparent addresses |

Block counts assume ~3 seconds per block.

### A signed public fee

A `Fee` is a `fee_public` or `fee_private` transition, a global state root, and an authorization. Today the authorization is a Varuna proof. From `V25` a `fee_public` may instead carry the **request signature** that the wallet produced when it authorized the fee, together with the transition view key `tvk`.

**Wire.** `Fee` bytes stay at version 1. The authorization variant byte gains a value: `0` none, `1` proof, `2` signature. Variant `2` is followed by the `Signature` (challenge, response, compute key) and `tvk` as a field. JSON and string forms gain the same variant. An old reader fails on variant `2`, as it fails on any unknown variant today.

**Transaction IDs do not change.** A transaction ID is a Merkle root over transition IDs, and a transition ID covers its inputs, outputs and `tcm` only. The authorization is outside both. A deployment or execution has the same ID with a proof fee or a signature fee.

**The native check** (`Process::verify_fee_public_signature`), given the transition `t`, the signature, `tvk`, and the deployment or execution ID `id`:

1. `t` is `credits.aleo/fee_public` with three public inputs `(r0: u64, r1: u64, r2: field)` and one output, and the input types match.
2. `tcm == hash_psd2(tvk)`.
3. `r0 != 0`, `r2 != 0`, and `r2 == id`. Each input ID recomputes from its plaintext and `tcm`.
4. The output is exactly the future `credits.aleo/fee_public(signer, r0 + r1)`, where `signer` is the future's first argument and `r0 + r1` does not overflow. The output ID recomputes.
5. `scm == hash_psd2(signer.x, tvk)`. The fee is a root request, so `root_tvk = tvk`.
6. The signature verifies under `signer` over `[tvk, tcm, function_id, 1, input_ids...]`, where `function_id = H(network_id, "credits.aleo", "fee_public")` and `1` marks a root call. No checksum is appended, because `credits.aleo` has no constructor.
7. `t.tpk == response * G + challenge * pk_sig`. The transition ID does not cover `tpk`, so the native check pins it.
8. The signature kind is accepted only for `fee_public`. `fee_private` keeps its proof.

These checks re-run `fee_public`'s four instructions natively. They bind everything the proof binds: the inputs through the input IDs in the signed message, the deployment or execution ID through `r2`, the network through `function_id`, the output through the re-execution and the transition ID, and `tpk` through the challenge. Then the existing checks continue: `MAX_FEE`, the payer's confirmed balance, and the known global state root.

`tvk` reveals nothing: `fee_public` has no private inputs or outputs, so it encrypts nothing. The compute key in the signature is already public in every ARC vote signature. A `snarkos account sign` signature can never pass as a request signature, and conversely: `Signature::sign` refuses a message whose second element is `hash_psd2` of the first, which is exactly the shape of a request message.

**Both kinds stay valid.** From `V25` both kinds are accepted for deployment and execution fees. This ARC sets no version that refuses the proof kind: a wallet moves when it is ready, and retiring the proof `fee_public` is left to a later ARC. `fee_private` is unchanged. A wallet or SDK that moves changes one thing: it stops proving the fee and ships the request's signature and `tvk` instead. The Ledger app signs requests and never proves, so it needs no change.

### Signed transactions

A **signed transaction** is a signed intent that the node checks and applies with no proof. An account signature authorizes it. This ARC defines two kinds:

- A **signed execution** is a call of a program function. The node runs the function as the program defines it: it evaluates the body of the function on the inputs, with the signer as the caller, and then runs the finalize of the function with its finalize interpreter. It is an execution without its proof: the program stays the only definition of what the call does, and no part of the program is written again in node code. This ARC allows it for six functions of `credits.aleo`: `transfer_public` and the five staking functions.
- A **built-in** is an action that the node implements in its own code and that no program defines. This ARC has one, `protocol_vote`. A validator vote on a protocol control is a built-in for three reasons. Its checks are impractical inside a proof: ARC-48 measured `submit_votes`, which checks the signatures of its vote in the circuit, at about 693,000 constraints. No program needs to call it. And a control that exists to distrust proofs must not depend on one.

**When a signed execution applies.** It fits a call in which nothing needs privacy: every input is public, and the logic of the function is in its finalize. Such a call gains nothing from a proof except the authorization of the caller, which a signature gives too. A signed execution works while a proof system is disabled, so staking and transfers go through in an emergency. It needs no prover.

**What it costs a node.** An execution proves the body of a function and never its finalize: every validator runs the finalize itself, with or without a proof. So for a function whose logic is in its finalize, a signed execution does the same finalize work as an execution. In place of one proof verification, the node verifies one signature and evaluates the body itself. That is less work for the node while the body is small, as it is for the six functions of this ARC. For a function whose body computes much, the node would do that computation in place of a proof verification, whose cost does not grow with the body; such a call would have to pay for it in its fee. This ARC allows no such function.

The two kinds are two transaction variants, `SignedExecution` and `Builtin`. They share the header fields, the ID rule, the replay rule, the fee rule and the limits, which this section specifies once. They differ in what they name: a signed execution names a program, a function and its inputs, and a built-in names an action of the node by a tag. [ARC-52](https://github.com/aleo-labs-protocol/ARCs/pull/164) (transparent accounts) proposes the same `Builtin` transaction for its own functions; see *Relation to ARC-52* below.

**Format.** `Transaction::SignedExecution(id, ..)` is variant `4` of the outer transaction and `Transaction::Builtin(id, ..)` is variant `3` (after `Deploy` 0, `Execute` 1, `Fee` 2). Each is the outer transaction version 1, the variant, the 32-byte ID, a body, and the authorization. All bytes are canonical: integers are little-endian, and an unknown tag, kind or version, a wrong length or a trailing byte has no encoding.

```
signed execution = 1 (u8) ‖ 4 (u8) ‖ id (32) ‖ call body ‖ authorization
built-in             = 1 (u8) ‖ 3 (u8) ‖ id (32) ‖ action body ‖ authorization

call body     = 1 (u8) ‖ network (u16) ‖ genesis (32) ‖ program ‖ edition (u16) ‖ function ‖ count (u8) ‖ inputs ‖ tail
action body   = 1 (u8) ‖ network (u16) ‖ genesis (32) ‖ tag (u8) ‖ arguments ‖ tail
tail          = salt (32) ‖ state_root (32) ‖ expires_at (u32) ‖ base_fee (u64) ‖ priority_fee (u64) ‖ signer
authorization = signer ‖ signature (128)
signer        = 0 (u8) ‖ account address (32)
```

| Field | Meaning |
|---|---|
| `network`, `genesis` | The network ID and the genesis block hash of the chain |
| `program`, `function` | A program ID and a function name, in the byte encoding that a transition uses for them: each name is its length in one byte, then its ASCII bytes. `credits.aleo` is 13 bytes |
| `edition` | The edition of the program that the signer calls. It binds the signature to one version of the program, as the program checksum in a request signature does for an execution: an upgrade of the program cannot change what a signed call does. `credits.aleo` is at edition 0 |
| `count`, `inputs` | The number of inputs, at most 16, and each input as a plaintext value in the standard byte encoding of `Plaintext`. An `address` is 35 bytes, a `u64` 11, a `u8` and a `boolean` 4 |
| `tag`, `arguments` | The tag of a built-in action and its arguments, as that action defines them |
| `salt` | 32 random bytes |
| `state_root` | A known global state root |
| `expires_at` | A block height, exclusive, nonzero |
| `base_fee`, `priority_fee` | Microcredits |
| `signer` | A kind byte and an address. The authorization repeats it |

The transaction ID is the Merkle root of the existing fixed-depth transaction tree over one `TransactionLeaf`, index 0, whose variant is the transaction variant (`4` or `3`) and whose ID is `hash_bhp1024(intent || body)`. `intent` is `"aleo/signed_execution/intent/v1"` for a signed execution and `"aleo/builtin/intent/v1"` for a built-in. The signature is an account signature over the field message `[D, len, chunks]`. `D` is a domain field `2^252 + n`, where `n` is the little-endian integer of the ASCII bytes of a domain name: `aleo/signed_execution/v1` for a signed execution and `aleo/builtin/v1` for a built-in. In hex, they are `0x100000000000000031762f6e6f697475636578655f64656e6769732f6f656c61` and `0x100000000000000000000000000000000031762f6e69746c6975622f6f656c61`, both below the field modulus. So a signature for one variant never serves the other. `len` is the byte length of the body. `chunks` are the bits of the body, little-endian, packed 252 bits to a field, the last chunk short. `Signature::verify` checks the signature, and `Signature::sign` refuses any message whose first field is one of the two domain fields. Re-signing the same body yields the same ID. A signed transaction whose ID is already in the block or the ledger is aborted before it adds to the block spend.

**Admission** (run instead of `check_transaction`; `VM::check_builtin_at` for a built-in, and its counterpart for a signed execution): `network == N::ID`; `genesis` is this chain's; `state_root` is a known root strictly before the block; `height < expires_at`; the ID equals the recomputed root; the signature verifies under `signer`; `base_fee >= OPERATION_COST + storage(size) + compute_charge(action)`; `base_fee + priority_fee` within `MAX_FEE` with checked arithmetic; the signer's confirmed public balance, `credits.aleo/account[signer]`, covers `base_fee + priority_fee`, as `check_fee` requires of the payer of a public fee (the amount of a transfer is checked in finalize); for a signed execution, the program and the function are in the allowed set of this ARC, `edition` is the current edition of the program, the inputs match the inputs of the function in number, order and type, the body of the function evaluates on them without a failure, and no program, function or input of the call is restricted, with each input at its position (the signer is not an input), at the height of the tip that the block extends, as for the transitions of an execution; the restrictions list does not apply to a vote, which is the path that stays open when the program cannot be used; no unknown tag, kind, length or trailing byte. Replay protection is the salt, the unique-ID rule (the committed ID index also records aborted IDs), and the mandatory expiry. There are no account nonces, so a sender's intents need no order.

**Finalize**, fee first, then the call or the action in a nested atomic scope:

| Outcome | Stored as | Effect |
|---|---|---|
| Fee unpayable from `credits.aleo/account[signer]`, because an earlier transaction in the block spent it | aborted before its compute spend counts toward the block spend limit | nothing |
| Fee paid, the call or the action fails | `RejectedSignedExecution` (confirmed tag 7) or `RejectedBuiltin` (confirmed tag 5) | only the fee persists |
| Fee paid, the call or the action succeeds | `AcceptedSignedExecution` (confirmed tag 6) or `AcceptedBuiltin` (confirmed tag 4) | the fee and the writes of the call or the action, in canonical order |

An accepted transaction of either variant must hold the fee debit and at least one more finalize operation, and at most the number that a finalize scope can produce. A rejected one holds the fee debit alone. So a rejected signed transaction cannot be relabeled as accepted, nor the reverse, without a change to the finalize root.

**Limits.** A signed transaction has no limit of its own. It has a compute spend and counts against the transaction spend limit, the batch spend limit and the block spend limit exactly as an execution does; a signed transaction over a limit is treated as an execution over that limit is. The spend of a transfer is the finalize cost of `credits.aleo/transfer_public`, so a signed transfer and a proved one weigh the same in a block. The spend of a vote is priced from the existing cost table:

```
spend     = (fixed + entries * per_entry) / ARC_0005_COMPUTE_DISCOUNT
per_entry = sign.verify + 2 * get(address)
fixed     = 2 * get(u8) + set(u8, 2 * u32) + set(u8, u64)
```

The base fee pays for the compute. Its minimum is `OPERATION_COST`, plus storage, plus a **compute charge** equal to the compute spend. For a transfer or a signed staking call, that is what an execution of the same `credits.aleo` function pays in its base fee for the finalize scope. The charge of each function is a fixed number, so a wallet computes the minimum fee from the body alone. A consensus version that changes the finalize cost of one of these scopes changes its charge with it. The charge of a vote is its spend above. In practice the batch transmission limit binds before the spend limit does for transfers.

#### The allowed functions of `credits.aleo`

| Function | Inputs | What the body passes to the finalize |
|---|---|---|
| `bond_validator` | `withdrawal: address, amount: u64, commission: u8` | `signer, withdrawal, amount, commission` |
| `bond_public` | `validator: address, withdrawal: address, amount: u64` | `signer, validator, withdrawal, amount` |
| `unbond_public` | `staker: address, amount: u64` | `signer, staker, amount` |
| `claim_unbond_public` | `staker: address` | `staker` |
| `set_validator_state` | `is_open: boolean` | `signer, is_open` |
| `transfer_public` | `recipient: address, amount: u64` | `signer, recipient, amount` |

The inputs are the inputs of the function in `credits.aleo`, in order. The third column is what the body of each function does today, for the reader: the node does not hold this table. `signer` stands for `self.caller`, which the signer of a signed execution is.

**The rule.** A signed execution of function `f` is `credits.aleo/f` run as the program defines it, with no proof. First the node evaluates the body of `f` on the inputs, with the signer as `self.signer` and `self.caller`. The body makes its checks and names the arguments of its finalize. Then the node's finalize interpreter runs the finalize of `f`, unchanged, on those arguments. A call of any other program or function is refused at admission. The node does not re-implement the staking logic, the transfer, or any check of a body. The state it reads and writes is the state a proved call uses: `committee`, `delegated`, `bonded`, `unbonding`, `withdraw`, `metadata` and `account`. A proved call and a signed call by the same account with the same inputs produce the same finalize operations for the function, and leave the same state once the fees are set aside. One difference follows from the fee being debited first: a signed transaction must pay its fee from the balance the signer has before the action, so a `claim_unbond_public` whose signer could pay only out of the claim is aborted.

The body of each of these functions does two things: a few checks that need no state, and the call of its finalize. The node evaluates the body at admission and again when a block is built or checked. A signed transaction whose body fails never enters a block, as a call that cannot be proved never does; it pays nothing. Today the checks are: for `bond_validator`, `signer != withdrawal`, `amount >= 1,000,000` and `commission <= 100`; for `bond_public`, `amount >= 1,000,000` and `signer != validator`. The other four have none. If the finalize fails, the transaction is a `RejectedSignedExecution` and only the fee persists. A `bond_validator` that would grow the committee past its maximum size is also a `RejectedSignedExecution`, as its execution is rejected today.

The compute spend of a signed staking call is the finalize cost of its function, as for the transfer. The minimum base fee is `OPERATION_COST` plus the size in bytes (the storage charge below the penalty threshold) plus the compute spend:

| Function | Size (bytes) | Minimum base fee (microcredits) | Compute spend (microcredits) |
|---|---|---|---|
| `bond_validator` | 428 | 6,130 | 4,702 |
| `bond_public` | 456 | 5,558 | 4,102 |
| `unbond_public` | 423 | 10,820 | 9,397 |
| `claim_unbond_public` | 418 | 3,153 | 1,735 |
| `set_validator_state` | 387 | 2,101 | 714 |
| `transfer_public` | 425 | 2,730 | 1,305 |

The sizes follow from the format above: 363 bytes, plus the function name with its length byte, plus the inputs. The reference implementation is to confirm them.

With these, validators can join and leave, and delegators can bond, move and withdraw stake, while every proof system is disabled.

#### `transfer_public`

Like the staking functions, a signed transfer is `credits.aleo/transfer_public` run as the program defines it. Its body makes no check, and its finalize runs unchanged. It debits `credits.aleo/account[signer]` by `amount` and credits `account[recipient]`, and it fails on an insufficient balance or an overflow at the recipient. A self-transfer is accepted and writes the debit, then the credit on the balance after the debit, so only the fee changes the balance. The payer and the recipient are ordinary `credits.aleo` public balances, so the explorer, REST and wallet views of balances are unchanged. An earlier draft of this ARC implemented the transfer in node code; see *Changes on 2026-12-22*.

#### Signed execution of other programs

The mechanism is not specific to `credits.aleo`: the node evaluates the body of the named function and runs its finalize, whatever the program. A function can run as a signed execution when nothing in it needs privacy: its inputs and outputs are public, it takes and returns no record, and its effect is its finalize. Token programs of the ARC-20 kind have such functions, for example their `transfer_public`; the discussion of this ARC raised them.

What limits this ARC to `credits.aleo` is the allowed set, which is a gate and not a part of the mechanism. Before a later ARC widens it, three things need an answer. The first is a price for the evaluation of a body: in an execution the prover pays for the body and a validator pays a constant verification, but here every validator evaluates the body, so the fee and the spend limits must count it. The bodies of the six functions are a few instructions, and this ARC does not charge for them. The second is which functions qualify, including whether a function that calls another program can. The third is evidence that the native evaluation of a body accepts exactly what its circuit accepts, for the programs to be allowed, because the native evaluation takes the place of the proof.

This ARC allows the six functions above and no other. It does not rule the extension out: a later ARC can add functions to the allowed set, with no change to the format, the ID rule, the fee rule or the switch. While `varuna` is disabled, it is the way a program other than `credits.aleo` could keep its public balances moving. A wallet, an explorer or a bridge that follows a program by its transitions must then also read signed executions, which have none.

#### Relation to ARC-52

ARC-52 and this ARC specify one `Builtin` transaction. They agree on the transaction variant `3`, the body layout, the signing domain, the transaction ID, the fee debited first, and the confirmed tags 4 and 5. This ARC adds the compute charge to the minimum base fee, which ARC-52 is to adopt for its functions. Whichever ARC activates first introduces the transaction; the other adds its functions and address kinds to it. Neither depends on the other.

| | ARC-52 | This ARC |
|---|---|---|
| Signer | An account or a transparent address | An account |
| `Builtin` tags 0–10 | Transfers and staking for its own program and its address kinds | Not used |
| `Builtin` tag 11 | Not used | Not used |
| `Builtin` tag 12 | Not used | `protocol_vote` |
| `SignedExecution` | Not used | Six functions of `credits.aleo`, for an account signer |

An earlier draft of this ARC put its `credits.aleo` functions in the `Builtin` transaction, under tags 3 to 7 and 11. They are now signed executions, so this ARC uses one `Builtin` tag.

The two drafts differ in two places, which must be settled before either activates:

- **Limit per block.** ARC-52 limits a block to 64 `Builtin` transactions. This ARC has no count limit: a signed transaction has a compute spend and counts against the spend limits (see *Limits*). A count limit would cap signed transfers far below executions, and a vote would compete for the same 64 places.
- **Transfers between accounts.** ARC-52 leaves them to `credits.aleo/transfer_public`, which needs a proof. This ARC makes them a signed execution, because they must work while proofs are refused.

### Proof systems

A **proof system**, in this ARC, is a named way to prove a transaction that the node software supports. It is an entry in a registry. An entry is either one verifier, or a **combination** that requires a proof from each of several verifiers for the same statement. A combination is an entry of its own, with its own name, control key and switch. The names are fixed by the software, not by votes: a release adds an entry, and an ARC gives it a name and a control key.

| Name | Control key | What it covers |
|---|---|---|
| `varuna` | `1u8` | Every Varuna proof, in the protocol version that the consensus version selects: execution proofs (with their inclusion proofs), fee proofs, and deployment verifying keys and certificates |

A system is **enabled** unless its switch says otherwise; a system with no switch state is enabled. Every proof-carrying transaction is made under exactly one entry, and **rests on** that entry: its proofs, verifying keys and certificates are checked by that entry's rule. A transaction is acceptable in a block only if the entry it rests on is enabled in that block. The switches are independent: disabling one entry does not change another.

Today the code admits one system, and one Varuna protocol version per height: the proof type is a Varuna proof, proof bytes carry a format byte that is always `1`, and the Varuna protocol version is a function of the consensus version. Nothing in the transaction format prevents a second system. The format byte of a proof is the natural place for a second system to identify its proofs, and a consensus version can accept two systems side by side as `V25` accepts two fee authorizations. The Varuna protocol versions are not separate systems: only one is accepted at a height, and `varuna` names whichever that is.

**Combinations.** A transition to a new proof system can require two proofs of the same statement, one from the old system and one from the new, as hybrid schemes do in TLS. The registry then holds three entries, for example:

| Entry | A transaction made under it carries | It is sound while |
|---|---|---|
| `varuna` | a Varuna proof | Varuna is sound |
| `varuna_and_new` | a Varuna proof and a proof of the new system, for the same statement | either one is sound |
| `new` | a proof of the new system | the new system is sound |

Validators choose, entry by entry, which of these the network accepts. Typical states:

| Situation | `varuna` | `varuna_and_new` | `new` |
|---|---|---|---|
| The new system is young and not yet trusted alone | enabled | enabled | disabled |
| Varuna is judged unsound | disabled | enabled | enabled or disabled |
| The new system is judged unsound | enabled | enabled | disabled |
| Neither is trusted | disabled | disabled | disabled |

Only `varuna` exists today. This ARC fixes the mechanism: named entries, one switch each, and one acceptance rule. The ARC that adds a system or a combination defines its proofs, its name and its key.

**Programs under a new entry.** A program's verifying keys belong to one proof system. The ARC that adds a proof system decides, case by case, how a program deployed under `varuna` gets keys for the new entry: its circuits can be reused, or synthesized again automatically for the new system; where neither is possible, the program's owner upgrades it.

### The proof switch vote

A validator votes by signing a **vote message** with its validator key, off chain:

```
{ aleo_proof_switch: true, network_id: 0u16, system: 'varuna', action: 1u8, nonce: 0u64, expires: 25000000u32 }
snarkos account sign --private-key-file <validator key> --message "<vote message>"
```

`system` is the name of one proof system, as an identifier literal, so a validator reads the name it signs for. `action` is `1` to disable that system and `2` to enable it. There is no `duration`: the state is indefinite. `snarkos account sign` signs the field encoding of the value, which is what the node verifies, so validators need no new release to vote. The member name `aleo_proof_switch` and the member set differ from ARC-48's message, so no signature serves both controls. `nonce` is the system's own `nonce[k]`, independent of ARC-48's `nonce[0u8]` and of every other system's, so a vote on one control does not void in-flight signatures for another.

Anyone submits the signatures as a built-in, `protocol_vote` (tag `12`), with arguments `(message, signatures)`: the message's five fields, with the system as its control key, and up to 64 entries of `(kind, address, signature)`. A list of more than 64 entries has no encoding. With 64 signatures the transaction is 10,669 bytes and its minimum fee is 197,532 microcredits (about 0.2 credits); with 40 it is 6,805 bytes and 119,237 microcredits. The submitter pays; validators pay nothing. The action step of `finalize_builtin`:

1. **Checks the message.** `network_id == N::ID`; `system` is a proof system with control key `k` (a name the software does not support has no encoding); `nonce == nonce[k]` (absent means 0); `H < expires`; `action` is `1` or `2`; and the action is a change: `1` only while no disable of that system is in force or pending, `2` only while one is. The nonce and the window are read from the block's own state at that point, so two votes in one block are tallied in order and the second sees the first.
2. **Checks the list.** It holds at least one address, and no address twice. This reads no mapping.
3. **Builds the committee** from `credits.aleo/committee` and `delegated` in the **committed** state after block `H − 1`, with the helper block rewards already use. The tally does not depend on bonds earlier in the same block. That state does not change during the block, so a node builds the committee at most once per block and every vote of the block uses it.
4. **Tallies.** Every listed address is a committee member. `support` is the sum of `delegated[v]` over the listed validators; delegators count through their validator. The vote passes if `support >= committee.quorum_threshold()` and every signature verifies under its address over the message's fields. Signatures are verified last, so a list short of the threshold costs no signature check. One bad entry fails the whole vote.
5. **Applies.** Action `1` writes `freeze[k] = { start: H + 1, end: u32::MAX }`; action `2` writes `{ start: 0, end: 0 }`. Both increment `nonce[k]`. The writes are ordinary mapping updates and enter the block's finalize root like those of any signed transaction.

If any step fails, the built-in is a `RejectedBuiltin` and only the fee persists, exactly ARC-48's "lost race, fee charged" behavior. Its stored rejection reason names `aleo_protocol_controls.aleo` and `protocol_vote`.

**No change to the program source.** `aleo_protocol_controls.aleo` has a `constructor`, so a source change moves its checksum, and every `submit_votes` request signs that checksum. The first `V24` block creates exactly its current mappings, and a replay must reproduce that finalize root. The switches therefore use the existing `freeze` and `nonce` mappings, whose keys are `u8`: one key per proof system, starting at `1u8` for `varuna`; key `0u8` stays ARC-48's deployment freeze. `submit_votes` touches only key `0u8`. The Leo source and the committed verifying key are untouched.

#### The deployment freeze vote

From `V25`, the deployment freeze of ARC-48 is the second control of `protocol_vote`, under control key `0u8`. The vote on a protocol control is a built-in, whatever the control.

**The message does not change.** A validator signs ARC-48's vote message, as today:

```
{ aleo_protocol_controls: true, network_id: 0u16, action: 1u8, duration: 28800u32, nonce: 3u64, expires: 23500000u32 }
```

A signature that is valid for `submit_votes` is valid for the built-in. The control key selects the message that a `protocol_vote` carries: with key `0u8` its arguments are ARC-48's message (`action`, `duration`, `nonce`, `expires`) and the list of signers; with the key of a proof system they are the proof switch message above. The bytes and the ID of a proof switch vote are as before.

**The arguments, in bytes.** One layout serves both controls:

```
arguments  = network_id (u16) ‖ control (u8) ‖ parameters ‖ count (u8) ‖ entry, count times
parameters = action (u8) ‖ duration (u32) ‖ nonce (u64) ‖ expires (u32)     control 0, the deployment freeze
           | action (u8) ‖ nonce (u64) ‖ expires (u32)                      the control key of a proof system
entry      = 0 (u8) ‖ address (32) ‖ signature (128)                        a voter of kind 0
```

The integers are little-endian. A thaw carries a `duration` of zero, as in ARC-48. The arguments do not carry the member name or the name of the system. The node builds the vote message from the control key and the parameters, and verifies each signature over its fields.

**What a validator signs.** This ARC defines voter kind 0, an account address with a Schnorr signature. A voter of kind 0 signs the field encoding of the vote message of the control, with `snarkos account sign`:

| Control | Key | Vote message |
|---|---|---|
| Deployment freeze (ARC-48) | `0u8` | `{ aleo_protocol_controls: true, network_id, action, duration, nonce, expires }` |
| Proof switch of a system | The key of the system, `1u8` for `varuna` | `{ aleo_proof_switch: true, network_id, system, action, nonce, expires }` |

A byte other than `0` in the kind position has no encoding in this ARC. An ARC that adds a kind of identity defines the entry of that kind and what it signs, for both controls. ARC-54 does this for kind 1: a new identity signs the function tag and the bytes `network_id ‖ control ‖ parameters` above, under its own signature context. It does not change the arguments, the entry of kind 0, or what a voter of kind 0 signs. So a vote that only old addresses sign has the same bytes and the same ID before and after ARC-54 activates.

**The rules of the message and of the window are ARC-48's**, as the finalize of `submit_votes` has them: the network, `nonce == nonce[0u8]`, `H < expires`, a valid action and duration, the freeze delay and the maximum length, a renewal that keeps `start`, and a thaw that clears the window. A passing vote writes `freeze[0u8]` and increments `nonce[0u8]`, the keys that `submit_votes` writes. The node holds these rules in its own code; tests run them against the finalize of `submit_votes` on the same state.

**The tally is the one of the proof switch vote** (steps 2 to 4 above), which differs from the tally of `submit_votes`:

| | `submit_votes` (ARC-48, before `V25`) | `protocol_vote` (from `V25`) |
|---|---|---|
| List | The whole committee, sorted, with a count and a mask of signers | The signers only |
| Committee and stake | The state at that point of the block | The committed state after the previous block |
| A bad signature | No proof can be made, so no transaction exists | The vote is rejected and its fee is charged |
| A failed vote | A rejected execution | A `RejectedBuiltin` |
| Cost to the submitter | A proof of about 693,000 constraints, and its fee | The fee: with 64 signatures the transaction is 10,673 bytes and the minimum fee is 197,549 microcredits |

**`submit_votes` is refused from `V25`.** When the tip is at `V25` or later, the node refuses a transaction that has a transition of `aleo_protocol_controls.aleo`, a nested or dynamic call included: admission refuses it, and a block aborts it. The check reads the version at the tip, as the `V24` check of ARC-48 does, so the first `V25` block can still hold a `submit_votes` execution; that block also accepts the built-in vote, and both write the same keys by the same rules. A program can still import `aleo_protocol_controls.aleo` to read its mappings. The program, its source, its mappings and its verifying key stay in the node, because a node must verify the blocks before `V25`. When this text was written, no block on mainnet or testnet held a `submit_votes` transaction; if that is still so when `V25` activates, a later release can remove the function and its keys.

**Why in this ARC.** A deployment freeze is the milder control, and validators may want it while proofs are refused or in doubt. Before this change it needed a proof, so it could not be cast while `varuna` is disabled, and a forged proof could forge a thaw. With both controls in one built-in, one rule answers how validators vote on a protocol control: they sign a message, and the node tallies it against the committee.

It also keeps the vote open to future kinds of validator identity. A vote that a proof checks can only accept a signature that is practical to verify in a circuit. [ARC-54](https://github.com/aleo-labs-protocol/ARCs/pull/169), a proposal under review, adds identities whose signatures are not: with `submit_votes`, a validator with such an identity could not vote on a deployment freeze at all. The node verifies the signatures of a `protocol_vote` in its own code, and each entry of the list carries a kind byte, so an ARC that adds a kind of identity can add its signature to both controls at once.

### Consensus rule while a proof system is disabled

For a block at height `H` with `CONSENSUS_VERSION(H) >= V25` and a proof system with control key `k`, let `P = aleo_protocol_controls.aleo/freeze[k]` in the **committed** state after block `H − 1`. The system is **disabled** in block `H` if `P.start <= H < P.end`. Then, for a transaction that rests on a disabled system:

| Transaction | Treatment |
|---|---|
| `Deploy` whose verifying keys or certificates are of a disabled system | Frozen, as ARC-48: rejected and charged if it passes ARC-48's cheap checks with a signature fee; aborted with a proof fee. ARC-48's rules, including one deployment per public fee payer per block, apply unchanged. |
| `Execute` that rests on a disabled system, with a signature `fee_public` | **Rejected and charged** if it passes the cheap checks below; otherwise aborted. Stored as a `RejectedExecute`. `Process::verify_execution` never runs. |
| `Execute` that rests on a disabled system, with no fee or a fee whose proof is of a disabled system | **Aborted**, uncharged. Nothing can be charged without a proof. |
| `Fee` | Aborted, as today. |
| `Builtin` | Unchanged. |
| Ratifications, solutions | Unchanged. |
| A transaction that rests on an enabled system | Unchanged. |

A transaction that rests on a disabled system is never verified in a block where that system is disabled. A verifier can still run there as part of another entry that is enabled, for example a combination.

**With one system.** `varuna` is the only proof system today, so every deployment and every execution rests on it, and a `fee_private` carries a Varuna proof. While `varuna` is disabled, the table reads: every deployment is frozen; every execution with a signature `fee_public` is rejected and charged; every other execution is aborted. Until a second system exists, the last row of the table is empty. The rest of this section describes that case.

**Cheap checks for an execution**, none of which touches a proof: it is within `MAX_TRANSACTION_SIZE`; it carries a fee of the signature kind; the fee names this execution ID; the base fee is at least the execution's minimum cost (storage and finalize terms, computed as `check_fee` computes them today) and the compute spend is within `TRANSACTION_SPEND_LIMIT`; no transition is restricted. Then ledger uniqueness and the signature fee check run: in the builder, in `prepare_for_speculate`; in the checker, in `check_transactions` on the `RejectedExecute`, as for a frozen deployment. The rejection reason is the existing VM reason naming the root program and function; reasons are stored beside the block, so no format changes.

An execution caught by the switch is charged only if its fee is a signature. One with a proof `fee_public`, a `fee_private` or no fee is aborted: the block stores its ID and it pays nothing. See *Aborted transactions are left as they are* in the design rationale.

#### Implementation

Against snarkVM `staging` at `fb3aea174`, beside ARC-48's deployment freeze:

- **`VM::speculate`** and **`VM::check_speculate`** read `P` once per block with `FinalizeStore::get_value_confirmed`, beside the deployment freeze read, and pass `proofs_disabled` through `prepare_for_speculate`, `atomic_speculate`, `atomic_speculate_inner` and `should_abort_transaction`, with `deployments_frozen = deployments_frozen || proofs_disabled`.
- **`VM::should_abort_transaction`**, run by builder and checker: a new "reject disabled" outcome for an execution that passes the cheap checks, beside "reject frozen".
- **`VM::prepare_for_speculate`**, builder only: the signature fee check and ledger uniqueness for such executions, never `check_transaction`.
- **`VM::atomic_speculate_inner`**: the `Execute` arm branches before `prepare_for_execution` when disabled and goes straight to the rejected path.
- **`VM::check_speculate`**: before `check_transactions`, reject a block that, while disabled, lists an `AcceptedExecute` or `AcceptedDeploy`, or a `RejectedExecute` or `RejectedDeploy` whose fee is not a signature. **`VM::add_next_block`** runs the same check.
- **`check_frozen_deployment_cheap`** requires a signature fee while disabled.
- **`Process::verify_fee`** dispatches on the authorization kind, and refuses the signature kind before `V25`. The proof kind stays valid.
- **`VM::check_transaction`** short-circuits to `check_builtin_at` for a signed transaction; its compute spend is `builtin_compute_spend_in_microcredits`, and it enters the same spend checks as an execution's. **`VM::check_protocol_vote`** tallies a vote read-only against committed state, for node policy and tools.
- **`ProofSwitchVote`** (literal, parse, from-value, mirroring `FreezeVote`) and `ProtocolVote` sit beside the `Builtin` transaction in the block crate. **`aleo_protocol_controls.rs`** re-exports them and gains `read_proof_switch(store, height, system)`, keyed by the system's control key. **`ProofSystem`** is the registry, with the one entry `varuna`.

The vote message and the switch state carry the system; the checks above ask whether `varuna` is disabled, because it is the only system. The ARC that adds a second system extends them to ask which entry a transaction rests on.

So a vote passed in block `h` takes effect from `h + 1`, and the order of votes, signed transactions and executions within a block never matters.

#### Design rationale

- **Reject and charge where a fee can be charged.** A signed fee is checked without a proof, so an execution that carries one is rejected and charged. It costs one Schnorr verification and a fee finalize, less than a signed transfer, and pays for its own storage, so no per-block cap is needed; one would only turn charged rejections into free aborts. A proof fee cannot be charged without trusting a proof of the disabled system, so an execution that carries one is aborted.
- **Aborted transactions are left as they are.** Aborted transactions are stored as IDs only and pay nothing, and `max_aborted_transactions` equals block capacity. While a system is disabled, a validator that ignores node policy can fill its batches with executions that carry a proof fee, a `fee_private` or no fee, and each is aborted at no cost to it. The switch does not create this path: a transaction that fails verification when a block is built is aborted without charge today, so the same validator can already do this. While a system is disabled such a transaction costs the network less than it does today, because its proof is never verified. A limit or a charge on aborted transactions is a separate change, and this ARC does not wait for it.
- **No delay.** ARC-48's 60-block delay protects a deployer's name premium (up to 100,000 credits). Here a caught honest execution loses only its fee, and every block of delay is a block in which an attacker who can forge proofs keeps forging. A certificate can stay in the DAG until it falls 100 rounds behind the last commit, and each block advances the committed round by at least 2, so up to about 50 blocks of already-certified executions can be caught: charged if their fee is a signature, aborted if not. The ARC accepts that.
- **Indefinite, fail-closed.** In the scenario this ARC exists for, Varuna stays unsound until a new proof system ships, which takes weeks to months. A bounded window that lapses because a renewal was late, or because a third of stake was unreachable, reopens the chain to forged proofs silently. ARC-48 chose expiry because a stuck deployment freeze is a nuisance; a stuck proof disable is the point. The enable vote covers false alarms.
- **Two variants, one set of rules.** A signed execution and a built-in are separate transaction variants, because a program defines the one and the node defines the other, and a reader of a block should see which it is. They share the header fields, the ID rule, the replay rule, the fee rule and the limits, so the node shares that code between them.
- **A consensus rule, not a signing policy.** Executions certified before the vote are already in the DAG, and block validity must not depend on any node's local policy.
- **One consensus version.** The signed fee, the signed transactions, the vote and the consensus rule all start at `V25`, and the proof `fee_public` stays valid. An earlier draft refused the proof `fee_public` at a second version, `V26`, and started the vote only then, so that every execution caught by the switch would be charged. That left the network without the switch for a version, tied the switch to a deadline for wallets, and did not close the free path, because an execution with a `fee_private` is aborted either way. The switch does not need proof fees to be gone: it charges what it can and aborts the rest.

### Node policy (snarkOS, not consensus)

From the block after a disable of a system passes until its enable, nodes:

- refuse every transaction that rests on that system. For `varuna` this is every transaction that carries a proof (bytes beginning `[1, 0]`, `[1, 1]` or `[1, 2]`: deployments, executions and fee transactions): at the REST broadcast route (error `proofs_disabled`, beside ARC-48's `deployments_frozen`), in the memory pool and the worker, and on peer receipt. The worker and the routers refuse from the first two bytes, before deserializing;
- never admit, gossip or propose them. A node still stores and signs a peer's batch that holds such transactions, because batch validity is not local policy; the consensus rule then rejects or aborts them;
- drop proof-carrying transactions queued before the vote, without charge, and forget their IDs in the seen cache so they can be gossiped again after an enable;
- admit, verify and gossip signed transactions (bytes beginning `[1, 3]` or `[1, 4]`) as they do executions. Signed transactions share the executions queue of the memory pool and compete with executions by priority fee; they have no queue, budget or priority of their own.
- hold a `protocol_vote` built-in, for either control, that passes the tally at the tip (`VM::check_protocol_vote`) outside the queue: it is not refused or evicted for fee or capacity, and it is sent to the workers first. A node holds one such vote per vote message, and checks it again before sending if the tip has moved since its last check; a vote that no longer passes is dropped. A vote that does not pass the tally, or a second one with the same message, is an ordinary signed transaction. So a flood of high-fee transactions cannot keep a quorum's vote out, and replayed signatures cannot use the exemption as a free path. The node orders the checks from cheapest to most expensive, so that junk costs little: first the message (network, expiry, the cached `nonce[k]` and switch state), then the listed signers against its cached committee and quorum, and only then, with at most a small fixed number at once, the fee check, the signatures (stopping at the first bad one) and the tally. A vote that passes but whose global state root the node does not know yet keeps its exemption while it waits, one per message, and its fee is checked when the root becomes known. The exemption does not cover the REST verification lanes.

The deployment-freeze policy becomes an admission policy with one window for deployments and one per proof system, read from `freeze[0u8]` and `freeze[1u8]` at the next height and cached as the freeze is today. Wallets and SDKs should check `GET /{network}/program/aleo_protocol_controls.aleo/mapping/freeze/1u8` before proving.

**Peer message version.** Nodes from before `V25` cannot parse a signed transaction and do not enforce the switch, so the release bumps the peer message version once, at `V25`. From `V25`, nodes disconnect peers of an older version, so old nodes cannot relay proof-carrying transactions to upgraded ones during a disable. Like any message version bump, this disconnects every node that has not upgraded.

### `snarkos` commands

```
snarkos developer transfer-public --recipient <address> --amount <microcredits> [--priority-fee 0] [--expires-in 300] --private-key-file <key> --endpoint <node> (--broadcast [--wait] | --dry-run | --store <file>)
snarkos developer bond-validator --withdrawal <address> --amount <microcredits> --commission <0-100> ...
snarkos developer bond-public --validator <address> --withdrawal <address> --amount <microcredits> ...
snarkos developer unbond-public --staker <address> --amount <microcredits> ...
snarkos developer claim-unbond-public --staker <address> ...
snarkos developer set-validator-state --open|--closed ...

snarkos developer proof-switch payload [--system varuna] --action disable|enable [--expires-in 28800] --endpoint <node>
snarkos account sign --private-key-file <validator key> --message "<vote message>"
snarkos developer proof-switch tally   --payload "<vote message>" --signatures <file> --endpoint <node>
snarkos developer proof-switch submit  --payload "<vote message>" --signatures <file> --private-key-file <funded key> --endpoint <node> [--priority-fee 0] [--transaction-expires-in 300] (--broadcast [--wait] | --dry-run | --store <file>)
snarkos developer proof-switch status  --endpoint <node>
```

From `V25`, `snarkos developer deployment-freeze submit` (ARC-48) sends a `protocol_vote` built-in in place of a `submit_votes` execution; its `payload`, the signing step and `tally` do not change.

The five staking commands take the same options as `transfer-public`; `...` stands for them. Each builds, signs and broadcasts one signed staking call. It checks the stateless rules of its function before it queries a node, and refuses a signer that cannot pay: a bond needs the amount plus the fee, the others the fee only. `--commission` is a percentage. The signer is:

- for `bond-validator` and `set-validator-state`, the validator;
- for `bond-public`, the delegator;
- for `unbond-public`, the withdrawal address of the staker that `--staker` names, or of that staker's validator;
- for `claim-unbond-public`, any account. It pays the fee and must already hold it; the credits go to the staker's withdrawal address.

`transfer-public` builds, signs and broadcasts a signed transfer: it reads a recent state root from the node, sets `expires_at` to the tip plus `--expires-in` (default 300 blocks), draws a salt, quotes the minimum fee with the VM's formula, and prints the transaction ID. Each run draws a new salt and so makes a new transaction. `--store` saves the signed transaction instead of sending it; the saved bytes can be sent, and sent again after an uncertain broadcast, under one ID. `--dry-run` prints the transaction and sends nothing. `payload` reads the named system's nonce and the tip height from the node and prints the vote message for the network that `--network` names; `--system` defaults to `varuna`. The message holds the system's name in single quotes, so it goes inside double quotes on a command line. `tally` sends nothing: it reads the height, the system's nonce and window and `/committee/latest` from the node, checks the collected signatures against them and prints signed stake against the threshold, flagging bad, duplicate and non-member signatures. `tally` and `submit` also refuse a vote on a stale nonce, an expired vote, and a vote that would not change the state. `submit` runs the same checks, refuses to send short of the threshold or before `V25`, and sends one `protocol_vote` built-in that lists only the signatures that count, the 64 with the largest stake if there are more, because one bad entry fails the whole vote. With `--wait`, it fails unless the submission was accepted; a submission that lost a race to another vote is rejected and its fee charged. `status` shows the switch state and the nonce of every proof system, the committee and the threshold.

### Activation

One release, at `V25`, carries the signature fee, signed transfers, signed staking, the `protocol_vote` built-in for the proof switch and for the deployment freeze, the refusal of `submit_votes`, and the consensus rule. Both fee kinds are accepted from then on. The network starts `V25` with every proof system enabled.

`V25` changes no state at its activation block: `freeze` and `nonce` exist since `V24`, and no new mapping is created. The fee check reads the consensus version at the tip, as every fee check does today, so signature fees are accepted from the block after the first `V25` block. Signed transactions, votes and the switch read the version at the block that includes them, so signed transfers, staking and votes are valid in the first `V25` block. A disable passed in that block is in force from the second, where a signature fee is also first accepted.

### Usage

**Daily.** Exchanges, custodians and validators can send public credits with `transfer-public` or an SDK equivalent at any time. The fee is about 2,700 microcredits for a plain transfer. Wallets should support receiving and sending signed transfers from `V25`, so the path is in daily use before the switch is ever needed.

**Emergency.** Validators are alerted through the usual upgrade channels. A coordinator prints the vote message with `payload`, each operator signs it and returns the signature, and anyone runs `submit` once `tally` shows the threshold. From the next block, no proof of the named system is accepted. Validators should publish the reason and a plan: in the real scenario, the plan is a release that adds a replacement proof system, which starts enabled while `varuna` stays off. The enable vote is for a false alarm. Operators need no funds, but should keep the validator key reachable for signing and rehearse on testnet.

**While `varuna` is disabled**, users should know plainly: no program can be called, so `transfer_public_to_private`, `join`, `split` and every private transfer stop; no record can be spent or created; no deployment, upgrade or amendment is possible; credits held by programs cannot move; `fee_private` is unusable; staking that goes through a program other than `credits.aleo`, or through a record, stops. Signed transfers between account addresses, signed bonding, delegating, unbonding and claiming, the vote, block production, rewards and REST reads work.

### Test Cases

**Signed fee.**

- A `fee_public` with a signature verifies natively; the same transaction with a proof verifies; the two transaction IDs are equal.
- Each check fails alone: wrong `tcm`, wrong `scm`, wrong `tpk`, altered amount, priority or ID, zero amount, zero ID, an output future with a changed payer or total, a different signer, a `snarkos account sign` signature over the same fields, a `fee_private` with a signature, a message with a checksum appended.
- Before `V25` a signature fee is refused; from `V25` both kinds of `fee_public` pass, and a proof `fee_private` passes.
- Equivalence: for random `(amount, priority, id, key)` the native check accepts exactly the transitions the circuit produces and rejects every single-field mutation.
- Bytes, JSON and string round trips for variant 2; variant 3 fails.
- A deployment and an execution with signature fees are accepted and finalized; their `RejectedDeploy` and `RejectedExecute` forms carry the signature fee and pass `check_speculate`.

**Signed transfer.**

- Accepted transfer; fee-only rejection on insufficient balance; unpayable fee aborted; self-transfer; overflow at the recipient; two intents with different salts settle twice; re-signing one intent keeps the ID and settles once; expiry at the exact boundary; unknown and too-new state root; wrong network; wrong genesis; trailing bytes; a signer kind other than `0` has no encoding; a program or a function outside the allowed set is refused at admission, and so is a call whose inputs differ from the inputs of the function in number, order or type. A built-in with a tag other than `12` has no encoding.
- A transfer's compute spend equals that of a `credits.aleo/transfer_public` execution. A mix of signed transactions and executions that crosses the block spend limit aborts the transactions past it, in order; the checker accepts the block at the limit and refuses it one microcredit below. 130 signed transactions in one block are accepted when within the spend limit.
- Store: insert, rollback, reinsert, reopen.
- Before `V25`: refused and aborted; accepted in the first `V25` block.

**Signed staking.**

- For each of the five staking functions, a signed execution and a proved call by the same account with the same arguments leave the same state, apart from the fee, and have the same compute spend. The same holds for `transfer_public` to a new account, to the signer and to an account with a balance.
- A call whose body fails a check is refused at admission and aborted in a block, uncharged. A call that names an edition other than the current one is refused. For each of the six functions, the arguments that the native evaluation of the body passes to the finalize equal those of the future of a proved call. A finalize failure is rejected with only the fee charged: a bond below the minimum, a bond to a closed validator, an unbond by an address that is not the withdrawal address, a claim before the unbonding height, `set_validator_state` by a non-validator.
- A full cycle with signed transactions only: a validator bonds and joins the committee, a delegator bonds, the validator closes, the delegator unbonds and later claims; balances add up.
- While `varuna` is disabled, the cycle still works, and a validator bonded by a signed transaction counts in the tally of a later vote.

**Deployment freeze vote.**

- A freeze, a renewal and a thaw pass as a `protocol_vote` with control key `0u8`, with signatures over ARC-48's message. Each writes what the finalize of `submit_votes` writes for the same message and state, and each failure of that finalize is a rejected vote here.
- A `submit_votes` execution is accepted from a `V24` tip. From a `V25` tip, admission refuses it and a block aborts it; a deployment that imports the program is still accepted.
- A deployment freeze vote passes while `varuna` is disabled.
- A proof switch vote keeps its bytes and its ID.
- A signature over the vote message of one control fails as a vote on the other control.

**Proof switch.**

- A disable passes at the threshold and fails one microcredit below. Stale nonce, expired, wrong network, non-member, duplicate member, bad signature, disable while disabled and enable while enabled all fail with the fee charged. A list of 65 entries does not parse.
- From the next block: an execution with a signature fee is a `RejectedExecute` with its fee charged and `Process::verify_execution` never runs; with a proof `fee_public`, a `fee_private` or no fee it is aborted, uncharged, and no proof is verified; a deployment is frozen, charged with a signature fee and aborted with a proof fee; a signed transfer is accepted; a vote, a transfer and an execution in one block, in every order.
- Builder blocks pass `check_speculate`; a block that, while disabled, lists an `AcceptedExecute`, an `AcceptedDeploy`, or a rejected one with a proof fee fails before `check_transactions` and in `add_next_block`.
- An enable restores executions and deployments from the next block; `nonce[1u8]` is 2; `freeze[0u8]` and `nonce[0u8]` are untouched throughout; an ARC-48 freeze and the switch coexist in both orders.
- Boundaries: heights `h − 1` to `h + 2` around a vote in block `h`; an execution certified before the vote and committed as late as GC allows is charged with a signature fee and aborted with a proof fee, never accepted; a restart keeps the state; replay from genesis reproduces every finalize root.
- Activation: before `V25` a vote built-in is refused and aborted; the first `V25` block accepts a vote and a signed transfer, creates no mappings and changes no finalize root beyond its transactions; a disable passed in it is in force from the second.
- Systems: a vote that names an unknown system has no encoding and does not parse; a vote for `varuna` reads and writes key `1u8` only; a signature over a message with another `system` does not count.
- Committee changes between signing and finalize: a member that left stops counting; a member that joined is not required, because only signers are listed.

**Node.**

- While disabled, clients and validators refuse deployments, executions and fee transactions over REST (`proofs_disabled`) and from peers without deserializing them, admit and gossip signed transactions, drop queued proof-carrying transactions, and accept them again after an enable. The message from `payload` signed by `snarkos account sign` verifies in `tally` and in the VM. `transfer-public` and the VM produce the same bytes and ID.
- Devnet rehearsal with four validators: signed transfers; four signatures over a disable; an in-flight execution rejected and charged; deployments frozen; transfers while disabled; an enable; executions accepted again; restart all four and replay from genesis.

## Reference Implementations

Pull requests, stacked in this order:

1. [aleo-labs-protocol/snarkVM#4038](https://github.com/aleo-labs-protocol/snarkVM/pull/4038), merged: the signed `fee_public`, and the consensus version `V25`.
2. [aleo-labs-protocol/snarkVM#4039](https://github.com/aleo-labs-protocol/snarkVM/pull/4039): signed transactions, including staking.
3. [aleo-labs-protocol/snarkVM#4040](https://github.com/aleo-labs-protocol/snarkVM/pull/4040): the vote and the consensus rule.
4. [aleo-labs-protocol/snarkVM#4082](https://github.com/aleo-labs-protocol/snarkVM/pull/4082), a draft: the deployment freeze vote in `protocol_vote`, and the refusal of `submit_votes`.
5. [aleo-labs-protocol/snarkOS#4910](https://github.com/aleo-labs-protocol/snarkOS/pull/4910): signed transactions in the node, and the `transfer-public` and staking commands.
6. [aleo-labs-protocol/snarkOS#4911](https://github.com/aleo-labs-protocol/snarkOS/pull/4911): the admission policy and the `proof-switch` commands.

## Dependencies

- **snarkVM:** consensus version `V25`, the signature fee and its native check, the signed transaction and its stores, the vote tally, and the consensus rule.
- **snarkOS:** admission policy, classification of signed transactions in the mempool, worker, REST and router, the `transfer-public`, staking and `proof-switch` commands, the `deployment-freeze submit` command on the built-in vote, and the message version bump.
- **SDK and wallets:** parse the signature kind of `fee_public` from `V25`, and emit it in place of the proof when ready (the proof kind stays valid); build and parse signed transfers and staking from `V25`; surface `freeze[1u8]`.
- **Explorers and indexers:** the new transaction variants `3` and `4`, confirmed tags 4 to 7, and the fee authorization variant 2.
- **Ledger app:** no change. It signs requests and never proves.

### Backwards Compatibility

This is a consensus change at one version, `V25`; validators must upgrade before it as for any consensus version. Nodes that have not upgraded are disconnected by the peer message version bump at `V25`. No existing transaction ID, block format or stored format changes: the signature fee is a new value of an existing variant byte, and signed transactions are two new transaction variants and four new confirmed tags. Rejected executions use the existing `RejectedExecute` format. A wallet that still proves `fee_public` keeps working.

## Security & Compliance

- **Power granted.** A two-thirds quorum can stop every transaction that rests on a named proof system until it votes again; with one system, that is every program on the network. It cannot move or take anyone's credits, change the program, or stop signed transfers and rewards. That quorum can already halt the chain or censor any transaction, so the vote adds no new power, only a faster, uniformly enforced way to use it. Validators should publish the reason and the plan with each use.
- **The forged-proof window.** An attacker who can forge proofs can mint public credits and drain program balances until the disable lands. Before `V25` such an attacker can also forge an ARC-48 thaw; from `V25` no vote on a protocol control rests on a proof. The window is detection, signature collection (hours, by the ARC-48 experience) and one block; the rule adds no delay. The switch bounds the damage; it does not prevent the first hours of it. Coordinators should keep `expires` short, rehearse on testnet, and alert on `freeze[1u8]` and on supply anomalies.
- **What is frozen, not lost.** While disabled, private balances, records and program-held credits stay in place. Stake bonded from an account address can still be unbonded and claimed with signed transactions. They wait for the proof system that replaces Varuna. Program-held credits cannot move at all, because a program address has no signing key.
- **Signature replay.** A fee signature binds the network through `function_id`, the execution through `r2`, and is unique through the existing `tcm`, `tpk`, input-ID and transition-ID sets. Its `tpk` and `scm` are outside the transition ID; the native check pins both, and a Schnorr `(challenge, response)` cannot be altered without the key. A vote signature binds `network_id`, `nonce[1u8]` and `expires`, and must be a change of state. A signed transaction body binds the network, the genesis hash, a known state root, an exclusive expiry and a salt, and its ID is unique across accepted and aborted IDs. Across forks, the same as any transaction today.
- **The signatures of signed transactions are domain-separated.** No signature made for another purpose authorizes one. Byte signing (`sign_bytes`, `sign_bits`), which wallets use to sign a message, packs at most 252 bits into a field, so its first field is below `2^252`, and a domain field is not. The two variants have different domain fields, so a signature for a built-in authorizes no signed execution, and the reverse. `Signature::sign` refuses a message that starts with one of the two domain fields. A request signature starts with a random `tvk`. A wallet that signs field messages for applications needs a release with this refusal.
- **Two forms of one fee.** A signed `fee_public` publishes the whole request: the signature, `tvk`, the public inputs and the signer. From `V25`, anyone can use them to prove the same transition and send the transaction again with a proof fee. The copy has the same transaction ID, payer, amount and effects, and only one of the two can be accepted. Nodes and the ledger already treat it as they treat a transaction that its author proves twice: by its ID. While `varuna` is disabled the two forms part: the signed form is rejected and charged, and the proof form is aborted, uncharged, with its proof never verified. Neither form is accepted, and honest nodes refuse both at the edge; for an execution that is already certified, the form that its batch holds decides whether the fee is charged.
- **Denial of service.** One path is free: an execution caught by the switch with a proof fee, a `fee_private` or no fee is aborted and pays nothing. Honest nodes refuse such transactions at the edge and never propose them, so only a validator that ignores node policy can place them, in its own batches, up to `max_aborted_transactions` in a block. That validator can already do the same today with transactions that fail verification (see *Aborted transactions are left as they are*). Everything else pays: a caught execution with a signed fee pays its fee, a signed transaction pays `OPERATION_COST`, storage and its compute, as an execution of the same function pays for its finalize, and counts against the spend limits like an execution, a signed transaction whose signer cannot pay the fee from the confirmed balance is refused at admission, a fee that an earlier transaction in the block spent is aborted before its spend is counted, so it takes no room from paying transactions, and the vote needs funded submitters. Nodes drop proof-carrying transactions before deserializing them while disabled.
- **Validator failures.** A compromised key signs one vote and cannot reach the threshold alone; its signatures die with `expires` or the nonce. If more than a third of stake is unreachable, no vote passes in either direction, and AleoBFT does not finalize blocks either, so the rule loses nothing.
- **Signed votes.** A signature cannot be withdrawn: anyone holding it can submit it until `expires` or until the nonce moves. Validators should sign only messages they want counted, and should not pre-sign disables with a long expiry for a coordinator to hold: that would give one party a power the quorum does not have today.
- **Consensus-critical native code.** The native `fee_public` check re-implements program logic in Rust. It must match `credits.aleo` exactly (nonzero amount and ID, checked addition, the future's shape) and is tested against the circuit on random inputs. A signed execution re-implements nothing: the VM evaluates the body of the function and its interpreter runs the finalize, both as written in the program. What consensus trusts in place of the proof is that the native evaluation of a body agrees with its circuit. The VM already depends on that agreement to produce any proof, and the bodies of the six functions are a few comparisons. Tests compare each of the six with a proved call. The vote is node code alone, with no program to match.

### Alternatives considered

- **A new canonical-bytes fee signature** (as the signed transaction uses): a new signing domain, new SDK and Ledger code, and a new replay design, for no gain in binding over the request signature every wallet already produces.
- **Signature fees only at `V25`:** breaks every wallet on activation day.
- **A new `Fee` bytes version:** unnecessary; the variant byte already discriminates, and old readers fail closed on an unknown variant.
- **One switch for every proof:** simpler while there is one system, but it cannot express the migration this ARC exists for, in which the old system stays off and its replacement runs. A switch per named system costs one message member and one mapping key.
- **One vote for the whole accepted set:** one message could state every entry's state at once, and disable several entries atomically. A vote per entry is easier to read and to sign for, each entry keeps its own nonce, and the usual case is one entry. Votes for several entries can be signed together and can land in one block.
- **A numeric system ID in the vote message:** validators should read the name of what they disable in the text they sign.
- **A bounded disable window with renewals:** fails open on a broken proof system.
- **A 60-block delay, as ARC-48:** the window belongs to the attacker; a caught execution loses only its fee.
- **Abort every transaction while disabled:** gives up the charge where one is possible. A signed fee is checked without a proof.
- **Refuse the proof `fee_public` at a second version, and start the switch only then:** an earlier draft of this ARC. Every execution caught by the switch would be charged, but the network waits a version for the switch, the switch is tied to a deadline for wallets, and an execution with a `fee_private` is aborted either way. Retiring the proof `fee_public` is left to its own ARC.
- **Verify a proof-fee execution's fee proof to charge it:** defeats the purpose.
- **One transaction variant for both kinds:** an earlier draft of this ARC. It put the `credits.aleo` functions and the vote behind function tags of one `Builtin` transaction. A fixed tag per function cannot name a function of another program, and it hides whether a program or the node defines what the transaction does.
- **Per-validator on-chain votes:** rejected by ARC-48; validators would need public balances and a release.
- **Leaving ARC-48's freeze vote as an execution:** an earlier text of this ARC did, because a disable freezes deployments by implication and `submit_votes` works whenever proofs are enabled. But the vote then depends on the proof system that it may be cast against, its circuit is large, and the network would have two ways to vote on a protocol control. It is a built-in from `V25`; see *The deployment freeze vote*.

### Open questions

1. **Aborted transactions and the proof `fee_public`.** An aborted transaction pays nothing, today and while a system is disabled. Whether to limit or charge aborted transactions, and whether to retire the proof `fee_public` so that every public fee can be charged without a proof, are left to separate proposals.
2. **Pre-signed votes.** Whether any pre-signing is acceptable, for example with an expiry of a few hours.
3. **Removing `submit_votes`.** The node keeps the function and its verifying key for the blocks before `V25`. Whether a later release can remove them depends on whether any block holds a `submit_votes` transaction when `V25` activates.

### Changes on 2026-12-22

This ARC was updated after its vote opened. No stake had voted at that time. The signed fee, the proof switch vote and its `protocol_vote` transaction, the consensus rule while a system is disabled, the fee rule and the activation at `V25` are as before. The changes:

1. **Two transaction variants in place of one.** The earlier text had one transaction, `Builtin`, for the `credits.aleo` functions and for the vote, each behind a function tag. This text has two. A *signed execution* (variant `4`) is a call of a program function: it names the program, the function and the inputs, and the node runs the finalize of the function as the program defines it. A *built-in* (variant `3`) is an action that the node implements in its own code, which is `protocol_vote`. The difference is who defines what the transaction does: the program, or the node. The two have separate signing domains and confirmed tags. For the six `credits.aleo` functions the bytes change: a call is 34 to 38 bytes longer than before, and its minimum base fee is higher by the same number of microcredits. The `protocol_vote` transaction does not change.
2. **The node runs the program and copies none of it.** The earlier text had the node apply the transfer in its own code, as a copy of the finalize of `credits.aleo/transfer_public`, and make the checks of each staking function body in its own code. The node now evaluates the body of the function and runs its finalize, for all six functions. The finalize operations, the two rejections and the compute spend are the same. The review of the reference implementation led to this: the finalize interpreter is the path that every execution uses, and one implementation is easier to keep correct than two.
3. **Signed execution of other programs is not ruled out.** The mechanism is general, and the body names the program, its edition and the function. The six functions of `credits.aleo` are an allowed set, which a later ARC can widen. So the same mechanism can serve other programs, such as ARC-20 tokens, as the discussion of this ARC suggested. *Signed execution of other programs* says what the extension needs. This ARC still activates only the six `credits.aleo` functions.
4. **ARC-48's deployment freeze vote is a built-in from `V25`.** The earlier text listed this under the alternatives as not needed, and reserved two action values of the proof switch message for it. Now `protocol_vote` carries ARC-48's own vote message under control key `0u8`, the node applies ARC-48's rules to it, and a `submit_votes` execution is refused from `V25`. Validators sign what they sign today. *The deployment freeze vote* gives the rules and the reasons.

### Changes on 2026-12-23

This ARC was updated a second time while its vote was open. No stake had voted at that time. The update changes names and no rule:

1. **A signed execution, not a proof-less execution.** The name of the transaction now says what authorizes it. A *signed execution* (variant `4`) is what the text of 2026-12-22 called a proof-less execution. A *signed transaction* is either variant: a signed execution or a built-in. A review of the reference implementation asked for this.
2. **Three strings follow the name.** The transaction variant is `SignedExecution`, and its confirmed forms are `AcceptedSignedExecution` and `RejectedSignedExecution`. The intent of a signed execution is `"aleo/signed_execution/intent/v1"`. Its signature domain name is `aleo/signed_execution/v1`, so its domain field is `0x100000000000000031762f6e6f697475636578655f64656e6769732f6f656c61`. The strings of a built-in do not change.
3. **Nothing else changes.** The formats, the variant numbers, the confirmed tags, the transaction ID rule, the fees, the allowed functions, the vote and the activation at `V25` are as before. A signature made with the earlier strings does not authorize a transaction.

### Changes on 2026-12-28

This ARC was updated a third time while its vote was open. The update adds text and changes no rule:

1. **The bytes of the arguments of `protocol_vote`.** *The deployment freeze vote* now gives one layout for both controls. The earlier text gave the arguments in words.
2. **What a validator signs, in one table.** A voter of kind 0 signs the vote message of ARC-48 for the deployment freeze, and the vote message of this ARC for a proof switch. Both are as before.
3. **Other kinds of voter.** The text now says that an ARC which adds a kind of identity defines its entry and its signed bytes for both controls, and that ARC-54 does so for kind 1.

## References

- [ARC-48: Deployment Freeze by Validator Vote](../arc-0048)
- [ARC-50: Retire the Prover Puzzle](../arc-0050)
- [ARC-54: Post-quantum identities](https://github.com/aleo-labs-protocol/ARCs/pull/169), a proposal under review
- [ARC-52: Transparent Accounts (T-Addresses)](https://github.com/aleo-labs-protocol/ARCs/pull/164), a proposal under review
- [ARC-7: Stake-Weighted Governance on Aleo](../arc-0007)
