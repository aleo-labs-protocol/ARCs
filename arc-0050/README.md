---
arc: 50
title: Retire the Prover Puzzle
authors: Aleo Labs
discussion: https://github.com/aleo-labs-protocol/ARCs/discussions/157
topic: Protocol
status: Active
created: 2026-12-07
signature_domain: aleo-gov-50-v1
pass_threshold: 66
quorum_threshold: 66
voting_start: 24650000
voting_end: 25513000
snapshot: 24650000
---

## Abstract

Aleo pays roughly half of all new issuance to whoever solves the prover
puzzle: about 55 million credits in the six months to 2026-12-07. Over that
period, five addresses earned 99.7% of it, and three earned 94%. The puzzle has
no role in consensus: AleoBFT is proof of stake, and no solution affects who
proposes, certifies or commits a block. Checking a solution costs the node a
full puzzle attempt, roughly 25 to 240 times what it costs to reject a
transaction with a bad proof. Solutions are free, unsigned and
unauthenticated, so the puzzle is also a denial-of-service surface, and
several independent vectors are exploitable on mainnet today.

Aleo is also about to plan and carry out a migration to post-quantum
cryptography. The migration replaces the proof system and could change
circuit synthesis, and the puzzle is defined by circuit synthesis. Carrying
mining across the migration would add risk and complexity to a task that is
already complex and urgent, and the chain would gain nothing from it. It is
much better to retire the puzzle now, before that work starts.

This ARC retires the puzzle at consensus version V25 or a later version:
- Blocks carrying solutions become invalid.
- The coinbase is no longer minted. That covers the provers' two-thirds and
  also the third that today reaches stakers only when solutions arrive.
  Annual issuance falls from about 238M credits (11.2% of supply) to about
  75M (3.5%).
- Stakers keep the fixed staking base. Their nominal yield falls, but every
  holder, stakers included, ends up with a larger share of supply than
  today's rules leave them. See *The effect on stakers*.
- Nodes stop handling solution messages, and the solution REST routes and
  the prover node mode are removed.

## Motivation

### The puzzle does not secure the chain

Aleo mainnet has run AleoBFT, a proof-of-stake protocol derived from Narwhal
and Bullshark, since genesis on 2024-09-04. Proof of succinct work produced
blocks only on the pre-mainnet Testnet 2. Testnet 3 (2022–23) cut it back to
a reward-only puzzle: "Provers DO NOT produce blocks." Provable's CEO stated
the consequence in ARC discussion #98 on 2025-07-14:

> AleoBFT is a Proof-of-Stake network. As such, proving does not contribute to
> consensus and cannot be 51% attacked by provers.
>
> Today, validators can technically remove the puzzle with zero technical
> repercussions by provers, because provers have no stake

What remains is the puzzle's stated economic purpose. The section
*Rationale: the case for keeping the puzzle* tests it against today's chain.

### What the puzzle costs holders

Each block's coinbase is split by
`ledger/block/src/helpers/target.rs:96-102`:

> The puzzle reward is 2/3 of the total coinbase reward and paid out to the
> provers. The other 1/3 of the coinbase reward is included in the block reward
> and paid out to stakers.

Estimates for the six months to 2026-12-07 (5,521,029 blocks):

| | credits | method |
|---|---|---|
| Puzzle rewards to provers | ≈ 54.6M (95% CI 49–61M) | mean `PuzzleReward` over sampled blocks × blocks |
| Coinbase third paid to stakers | ≈ 27.3M | half the puzzle reward, by the 2:1 split |
| All block rewards to stakers | ≈ 65.1M | mean `BlockReward` × blocks |
| Puzzle share of all issuance | ≈ 46% | 54.6 / (54.6 + 65.1) |

An independent source agrees. aleo.info's daily puzzle-reward series sums
to about 53.6M over the period, and stands at about 288k credits a day now.

Annualized, total issuance is about 238M credits, 11.2% of the 2.12B
total supply. Of that, about 163M is coinbase, minted only because
solutions arrive. The rest is the fixed staking base (`STARTING_SUPPLY/20`,
75M a year). Priority fees, which users pay and validators receive, add
only about 10,000 credits a year. Base fees are burned and never returned,
so net issuance is lower than these gross figures by the amount burned.

All of this is new supply, which every holder pays for through dilution.
Stakers get back a third of the coinbase. Holders who don't stake get nothing
back, and stakers fund the provers' two-thirds out of their own dilution.

The coinbase is not winding down. It falls linearly to year 10 (2034-09) and
then holds at the year-9 rate of about 19 credits per anchor period. ARC-0047
ends it only at height 263,527,685. That is around 2042 at the current
block time of about 2.1 s, and around 2048 at the six-month average of
2.9 s. If nothing changes, the transfer continues for another 16 to 22
years.

### The effect on stakers

Without the coinbase, stakers keep the fixed staking base: `STARTING_SUPPLY/20`
a year, 75M credits, paid every block whether or not anyone mines, plus
priority fees. That is about 8.5% a year on today's 0.88B credits staked,
against about 14.6% now. The difference is the stakers' third of the
coinbase.

But that third is paid out of the same dilution that funds the provers'
two-thirds. What a staker owns is a share of supply, and that share grows
faster without the puzzle. Figures annualized from the six-month census,
with supply 2.12B and stake 0.88B:

| | today | after this ARC |
|---|---|---|
| Gross issuance (credits a year) | ≈ 238M (11.2% of supply) | ≈ 75M (3.5%) |
| Staking yield | ≈ 14.6% | ≈ 8.5% |
| A staker's share of supply, change per year | **≈ +3.1%** | **≈ +4.8%** |
| A non-staking holder's share of supply, change per year | ≈ −10.1% | ≈ −3.4% |

This holds whenever more than a third of supply is staked. Stakers receive
a third of the coinbase but are diluted by all of it, and today about 42% of
supply is staked. The yields move with the amount staked, which fell from
1.07B to 0.88B credits between 2026-10-31 and 2026-12-07.

Most of today's 14.6% is an offset to 11.2% dilution. After this ARC, 8.5%
is set against 3.5% dilution. The only participants made worse off are the
provers, and only as provers: their bonded stake keeps earning the staking
yield.

### Who receives it

The census sampled 320 windows over the six months to 2026-12-07: 16,320
blocks and 2,634 solutions. The last column is a full count from the
explorer's prover table.

| prover | share of solutions | share of puzzle reward | share of reward since 2026-11-01 | bonded stake (credits) |
|---|---|---|---|---|
| `aleo1uakpch…` | 43.4% | 44.7% | 39.3% | 33.43M |
| `aleo14muf…` | 31.4% | 30.8% | 27.6% | 26.15M |
| `aleo1dwlf…` | 18.5% | 18.4% | 28.6% | 30.73M |
| `aleo1wdmc…` | 4.5% | 4.1% | 3.3% | 9.31M |
| `aleo16ylz…` | 1.9% | 1.7% | 1.2% | 5.13M |
| `aleo16qcpl…` | 0.4% | 0.3% | none | 1.91M |

- Only five addresses have solved a block since 2026-10-31, and aleo.info's
  1-day and 7-day leaderboards both list the same five. `aleo16qcpl…` last
  appears in the sample in early August.
- The top three took 94% of the reward over the six months and about 96%
  since 2026-11-01.
- The trend is consolidation:
  - roughly 21 addresses in late 2024;
  - 8 in April–May 2025;
  - 5 at a time since October 2025.
  - 174 addresses have ever solved a block.

The six addresses are run by three or four operators:
- Three of them are on-chain staking programs named after the public mining
  pools WhalePool and ZKWork: `whalepool_easystaking_v3.aleo`
  (`aleo1uakpch…`), `whalepool_easystaking_v2.aleo` (`aleo16qcpl…`) and
  `zkwork_staker_v1.aleo` (`aleo1wdmc…`).
- The two WhalePool programs and `aleo1dwlf…` all sweep their rewards to
  the same address, which also funded both programs' owners before the
  programs were initialized. That one operator holds about 62% of the
  provers' bonded stake. It took about 63% of the puzzle reward over the
  six months and about 68% since 2026-11-01.

Pools pass rewards on to their miners and depositors, so more people are
paid than the operators. But which hardware earns the network's issuance is
decided by three or four operators.

ARC-0046 requires stake per solution: 1.25M credits per solution per epoch
today, rising in steps to 2.5M on 2027-07-31. Pools meet it with their
depositors' credits:
- The WhalePool v3 program's deposits came from 796 senders.
- ZKWork's stake came through a staking program with 2,010 deposits from
  252 senders.

The requirement therefore does not tie a prover's own capital to its
solutions. It decides which pools can collect rewards. In early November,
after the step to 1.25M, the three largest provers were landing about as
many solutions per epoch as their stake allowed, and on 2026-11-20 one of
them bonded another 10M credits. The total paid to provers did not change. As the next section
shows, it does not decide who can make a node verify a solution, because
solutions are unsigned.

### The puzzle is a denial-of-service surface by construction

A solution is `(epoch_hash, address, counter, target)`. It carries no
signature and pays no fee.

To check one, a node must:
- synthesize the epoch program's R1CS, both the circuit and its witness
  assignment;
- build a SHA3 Merkle tree over every variable;
- only then compare the resulting proof target with the threshold
  (`ledger/puzzle/src/lib.rs:266-280`, `ledger/puzzle/epoch/src/synthesis/`).

Verification is therefore exactly one prover attempt. snarkOS budgets
"worst case memory to verify a solution is 0.5 GiB"
(`node/src/client/mod.rs:79`).

Measured with snarkVM 4.12.0 and the mainnet `SynthesisPuzzle`, pinned to
one core of a Xeon w9-3475X:
- The cost depends on the epoch. The epoch program's padded leaf count is
  either 8^5 or 8^6.
- In about 57% of epochs, rejecting one junk solution costs **~100 ms of
  CPU**.
- In the other 43%, it costs **~470 ms**.
- This is the same as one honest proving attempt.
- Running every core at once, the 36-core machine rejects on the order of
  **100 junk solutions a second in a cheap epoch, and 20 in an expensive
  one**. All-core clocks and shared memory bandwidth, not the node's thread
  pool, set that ceiling.

Producing the input is a different matter. A junk solution is 80 bytes and
takes about 5 µs to make. That is a work ratio of roughly 1 : 20,000 to
1 : 90,000 in the attacker's favour.

The fair comparison is with what a node already accepts from strangers:
transactions.
- A transaction with a bad proof is also free to send, because a fee is
  paid only when the transaction is accepted. It is about as cheap to make
  as a junk solution. So the attacker has an advantage there too, and
  solutions are not the only free input a node must check.
- Rejecting it costs the node a proof verification. On one core, checking a
  fee proof takes about **2 ms** for `fee_public` and about **4 ms** for
  `fee_private`.
- Rejecting a junk solution therefore costs roughly **25 to 240 times** as
  much as rejecting a junk transaction.
- The solution is also smaller: 80 bytes, where a simple transfer is about
  3 kB.

The puzzle is therefore not a new kind of exposure. It is the same
exposure as transactions, one to two orders of magnitude more expensive
per message.

The other side of the comparison is what other chains spend at the same
step. What a node spends on one unsolicited message before it can accept or
reject it:

| | what the node checks | CPU per message |
|---|---|---|
| Chains that gate on a fee-paying signature | one signature | hundreds of microseconds |
| Zcash shielded transaction | one or more SNARKs, batched when several arrive together | about 10 to 25 ms alone, 4 to 5 times less in a batch of 64 |
| Aleo transaction | a fee proof, not batched | about 2 to 4 ms |
| Aleo puzzle solution | a full puzzle attempt | about 100 to 470 ms |

Aleo's transactions cost tens of times what a signature check costs, and
about what a Zcash transaction costs. The puzzle solution is the outlier in
every comparison.

Aleo nodes are also already costly to run. snarkOS asks for 24 cores and
128 GiB of memory for a client and 64 cores and 256 GiB for a validator.
Zebra, a Zcash full node, recommends 4 cores and 16 GB. Aleo does not batch
verification across transactions today.

Proof of work is normally costly to produce and cheap to check: a Bitcoin
node rejects an invalid header after three SHA-256 compressions. Aleo's
puzzle costs as much to check as to attempt: a random counter falls below
target almost every time, but the node must pay for a full attempt before
it can tell.

#### The stake requirement does not gate submission

ARC-0046 makes a prover bond stake for every solution it lands in an epoch:
1.25M credits per solution today. It is natural to conclude that only
heavily bonded provers can submit solutions, so that solution spam is not
something a stranger can do. That holds for earning rewards. It does not
hold for submitting:
- A solution names an address but is not signed by it
  (`ledger/puzzle/src/partial_solution/mod.rs`).
- A node checks the bonded stake of the address the solution names, not of
  whoever sent it (`is_solution_limit_reached`).
- Bonded balances are public. Every prover's address is in the blocks it
  solved, and large stakers that never mine qualify too.
- The per-epoch limit counts only solutions that earned rewards, so junk
  that names an address never uses up that address's allowance.

The requirement therefore stops only the laziest junk: a solution naming an
address without enough stake is rejected before synthesis. A sender who
copies a bonded address from the chain needs no stake and pays no fee.

The asymmetry is not hypothetical:
- snarkOS issue #3290 (2024) reported fake solutions filling validators'
  queues.
- Issue #4288 (May 2026) reported "solution spam increases and CPU
  utilization increases to 30%-50%".
- Patches since have added per-peer rate limits, stake checks and
  propagation guards.

The authors have identified multiple further vectors that are exploitable
on mainnet today. Details are withheld. The vectors differ in mechanism but
share one cause: a free, unauthenticated input whose rejection costs a
full puzzle attempt, relayed between nodes that each pay that cost again.

The normal response to a vulnerability like this is to patch it and ship
the release quickly, before an attacker has time to use it. Here the patch
is to remove the puzzle, and that changes Aleo's token economics
substantially. We decided that a change of that size needs an ARC and a
public discussion first. Mitigations are ready for validators to apply if
the network is attacked in the meantime; see *Interim mitigation*.

### The post-quantum migration should not have to carry the puzzle

Aleo is about to plan and carry out a migration to post-quantum
cryptography, on a short schedule. The migration replaces the proof system,
whose commitments rest on pairings. It could change circuit synthesis as
well: the field, the constraint system, and the gadgets for the hashes and
commitments that rest on elliptic-curve discrete log.

The puzzle is not separate from any of that. It is built on the same
circuit code as program execution:
- An epoch program is a random sequence of Aleo instructions. A solution's
  proof target comes from a Merkle tree whose leaves are the values of
  every public and private variable in the R1CS assignment that snarkVM
  produces when it executes that program
  (`ledger/puzzle/epoch/src/synthesis/program/to_r1cs.rs`, `to_leaves.rs`).
- The puzzle's consensus rule is therefore the exact witness assignment:
  the field, and the number, order and value of the variables that each
  instruction's gadget allocates.
- The instructions it samples include BHP and Pedersen hashes and native
  `field` multiplication and inversion
  (`ledger/puzzle/epoch/src/synthesis/helpers/instruction_set.rs`). BHP and
  Pedersen are discrete-log constructions, the kind the migration exists to
  replace.

Any change to synthesis is therefore a change to the puzzle. If mining
continued across the migration, there would be two ways to handle that:
- **Freeze the old synthesis.** Every node keeps today's circuit code, with
  its field and its discrete-log gadgets, only to check solutions, long
  after no transaction uses it. That code stays consensus-critical and
  reachable by free, unauthenticated input (see the previous section). It
  must also stay bit-for-bit stable while everything around it is rewritten.
- **Re-specify the puzzle on the new system.** That is a new consensus
  rule designed alongside the migration. It needs its own verification
  cost, its own denial-of-service analysis and new mining software from
  every prover, and it lands in the same hard fork as the new proof system.
  ARC-0043, the last proposal to change what the puzzle computes, was never
  implemented. A re-specified puzzle would also very likely make the
  existing mining ASICs useless, because they are built for today's
  synthesis. Provers would lose their hardware just the same.

Either way, the migration takes on design work, review and a failure mode
that do nothing for the migration, and the people who would do that work
are the people the migration needs. The migration is already complex and
urgent. Retiring the puzzle first is a small, well-understood change, and
it shrinks what the migration has to reason about. With the puzzle out of
consensus, the new proof system and any change to synthesis can be
designed for transactions alone.

### Why retire it rather than fix it

Any real fix changes consensus or the wire format, and costs about as much
as removal:
- **Authentication.** Make a solution carry the prover's signature, so the
  stake requirement binds the sender. This changes the solution format and
  adds a signature check to every block.
- **Fees.** Make submission cost something. This needs a fee-bearing
  solution type and a rule for who keeps the fee from a rejected solution.
- **Cheaper verification.** ARC-0043 proposed replacing synthesis with a
  succinct SNARK. It was never implemented, and its own text says "the
  current puzzle has an artificially constrained number of instructions due
  to limitations in consensus verification."

Each of these keeps the ~108M credits a year of transfer described above.
Each would also be built on today's synthesis, so the post-quantum
migration would have to carry it across or redo it. Hardening the relay
paths one by one has already been tried, as the patch history shows, and
each patch covers one path. Removing the puzzle removes the surface, the
transfer and the migration burden together, through one consensus change
of the kind Aleo already ships routinely.

## Specification

The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are to be
interpreted as described in [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119).

This ARC activates at `ConsensusVersion::V25` or a later consensus version.
The rest of this document writes V25 for whichever version that is.

### Consensus

From V25 onward:

1. Batches MUST NOT carry solutions:
   - A validator MUST NOT include a `Transmission::Solution` in a batch it
     proposes.
   - A validator MUST NOT sign a batch proposal from another validator that
     includes one. It rejects the proposal in the same way it rejects any
     other invalid batch.

   With a quorum of honest validators, no certificate created after V25
   carries a solution. Validators stop proposing solutions 100 blocks
   before V25; see *Nodes*.
2. A block MUST NOT contain accepted solutions: its `solutions` field MUST
   be `None`. `check_next_block` and the block-content checks MUST reject
   any other block, and block construction (`advance.rs`) MUST NOT produce
   one. Every solution transmission in the committed subdag that is not
   already in the ledger MUST be listed in `aborted_solution_ids` and earns
   nothing. One that is already in the ledger is left out, as it is today.
   Block construction MUST abort every candidate solution without running
   the puzzle verifier on it, and validation MUST reject a populated
   `solutions` field before verifying any solution in it.

   The proposer does not choose `aborted_solution_ids`: it follows from the
   committed subdag (`check_subdag_transmissions`, `ledger/block/src/verify.rs`).
   Honest validators stop proposing solutions 100 blocks before V25, so in
   normal operation no batch that carries a solution is outstanding at
   V25. A validator that ignores that cutoff can still have a batch
   certified just before V25, and that batch can commit after it, up to
   the BFT garbage-collection window later. Treating its solutions as
   aborted keeps the block valid without special-casing the boundary.
   Rule 1 ensures no new ones appear.

Nothing else in consensus changes. With `solutions = None`, the existing code
produces the intended result:

- **Rewards.** `combined_proof_target` is 0, so `coinbase_reward_v2` returns
  0. The puzzle reward is therefore 0, and `block_reward_v2` reduces to the
  staking base plus priority fees:

  `block_reward = STARTING_SUPPLY/20 × Δt/year + priority_fees`

  This is what every solution-less block already produces. Blocks keep
  ratifying `Ratify::PuzzleReward(0)`: `verify_ratifications`
  (`ledger/block/src/verify.rs:296-319`) requires it as the second
  ratification, and removing it would mean changing validity rules for no
  benefit. The base still ends at height 263,527,685, as ARC-0047 provides.
- **Header fields.**
  - `cumulative_weight` stops changing.
  - `cumulative_proof_target` keeps the value it carries into V25 until
    the coinbase threshold, half of the decaying `coinbase_target`, falls
    to that value. `to_next_targets` then resets it to zero, as it does
    today when the threshold is reached, and moves `last_coinbase_target`
    and `last_coinbase_timestamp` to that block. This happens at most once:
    from zero the threshold is never reached again. If the carried value
    is below half the genesis floor, it never happens.
  - `coinbase_target` and `proof_target` keep being retargeted by
    `to_next_targets` (`ledger/block/src/helpers/target.rs:453`) from
    `last_coinbase_target` and `last_coinbase_timestamp`, so they decay to
    the genesis floor and stay there. The decay and the one reset are
    expected and harmless: no reward depends on these fields once
    solutions are barred, and header validity holds throughout. This ARC
    changes no rule for these fields. Block construction and verification
    both keep using `to_next_targets` as it is.
  - The solutions root is `Field::zero()` (`to_solutions_root`).
- **Randomness.** `cumulative_weight` and `cumulative_proof_target` are inputs
  to the finalize random seed (`FinalizeGlobalState::new`,
  `synthesizer/program/src/logic/finalize_global_state/mod.rs:59-90`). The
  seed still changes every block through `previous_block_hash`,
  `block_round` and `block_height`.
- **Solution limits.** The ARC-0046 solution-limit machinery
  (`is_solution_limit_reached`, `epoch_provers_cache`) becomes unreachable
  for blocks from V25 on. It remains part of validating earlier blocks
  (`check_next_block`) for as long as a release validates them.

### Nodes

Releases that support V25:

1. MUST ignore `UnconfirmedSolution` messages and the puzzle
   request/response messages once the next block on the node's own ledger
   is at height V25 − 100 or later: they are not verified, queued or
   relayed. This is the height at which validators stop proposing
   solutions (item 2). The message types stay in the router's wire format.
   Ignoring them is node behaviour, not protocol validity, so it needs no
   message-version change.

   From the same height, a validator's workers MUST drop every solution ID
   that another validator's worker advertises in a `WorkerPing`, without
   fetching or queueing the solution. This does not affect fetching the
   solutions of a certified batch (item 2).
2. MUST NOT include a `TransmissionID::Solution` in a batch it proposes
   once the next block on its own ledger is at height V25 − 100 or later,
   and MUST refuse to sign a batch proposal that references one once the
   next block on its own ledger is at V25 or later. The second half is
   rule 1 under *Consensus*.
   - A batch carries a round, not a block height, so each validator decides
     from its own committed tip. That is how the primary already picks the
     consensus version when it proposes.
   - The two cutoffs are 100 blocks apart to keep the transition live. A
     proposal that cannot gather a quorum of signatures is not withdrawn:
     the primary keeps it until its round advances, a round advances only
     with a quorum of certificates, and a validator does not sign a second
     batch from the same author in the same round. If signers began
     refusing at the height where proposers stop, validators a block apart
     could leave a round short of a quorum of certificates.
   - 100 blocks is the margin at which a build without V25 already stops
     building blocks, so every validator running in that window follows
     this rule.
   - It is longer than the BFT garbage-collection window (100 rounds, about
     50 blocks), so by V25 every honest batch that carries a solution has
     committed or been collected. A validator would have to be 100 blocks
     behind the quorum to have one outstanding.
   - In effect the last solutions are accepted about five minutes before
     V25, which forgoes about 1,500 credits of coinbase.
   - A validator that declines to sign does not disconnect the proposer,
     unlike the existing ratification check. The proposer may be far behind
     and not malicious.
   - The check reads transmission IDs that the proposal already carries, so
     the BFT event format does not change.
   - Certificates that are already certified are still accepted as today,
     and the node still fetches and stores the solutions they carry. The
     commit path needs them to build the block that aborts them. This
     handling MUST stay for at least one BFT garbage-collection window
     after V25.
3. MUST remove `POST /{network}/solution/broadcast` and
   `GET /{network}/solution/limits`, or have them refuse every request:
   `410 Gone` on the v2 API, and the 500 that the v1 API returns for every
   error. This applies as soon as the release runs and does not wait for
   the cutoff in item 1, because of the denial-of-service risk the route
   carries. Until the cutoff, solutions still reach validators over the
   peer network.
4. MUST remove the prover node mode (`snarkos start --prover`, `node/src/prover`).
   At v4.12.0 the prover node only runs the puzzle: its `puzzle_loop`
   proves solutions and broadcasts them, and it ignores
   `UnconfirmedTransaction` messages. It is unrelated to delegated proving of
   user transactions, which this ARC does not touch. Like the message types,
   the `NodeType::Prover` value stays in the handshake wire format.

### Activation

This ARC follows the normal process:
1. It is posted as a discussion.
2. Validators vote.
3. If it is approved, the implementing release fixes V25's mainnet
   activation height. V24 is the deployment freeze of ARC-0048, which ships
   in release 5.1. This ARC targets release 5.2 and V25, the next version,
   but it may ship in a later release at a later version. Consensus
   versions activate in order, so its height comes after V24's.

Because of the DoS risks identified in the existing implementation, and
because the post-quantum migration should be designed for a chain without
the puzzle (see *Motivation*), we encourage validators to reach consensus
and approve this ARC as soon as possible. The discussion period is one week.
If a majority of validators supports the ARC before the week is out, the
vote need not wait for the week to end.

Short notice is reasonable here:
- The DoS surface stays exposed every day the puzzle runs.
- The post-quantum migration is being planned now. Until this is decided,
  its design has to allow for the puzzle.
- Each week costs holders about 3.1M credits of coinbase.
- Provers' GPUs can be redeployed at once. ASICs built for the puzzle
  cannot be redeployed at any length of notice; see *Rationale*.
- Nothing provers hold is locked by this change: there is no change to
  stake or balances. Bonded stake that provers placed to satisfy ARC-0046
  remains ordinary stake and keeps earning staking rewards.

### Interim mitigation

If the network experiences a DoS through solution spam before this ARC is
approved, we recommend that node operators proactively block every HTTP
route for submitting solutions, such as `POST /{network}/solution/broadcast`,
without waiting for the vote. We also recommend other emergency measures,
which will be rolled out as needed. Blocking these routes is a node-local
operational measure, not a consensus change: it does not affect block
validity, and a node that blocks them stays in consensus.

### Test cases

Implementations should test at least the following, each on both sides of
the V25 height:

1. A block whose `solutions` field is not `None` is rejected from V25 on,
   and block construction never produces one.
2. A batch certified before V25 that carries a solution and commits after
   V25: the solution is listed in `aborted_solution_ids`, earns nothing,
   and the block is valid.
3. The block reward from V25 on equals the staking base plus priority
   fees, and the block ratifies `Ratify::PuzzleReward(0)`.
4. A validator whose next block is at V25 − 100 or later proposes no
   solution. One whose next block is at V25 or later declines to sign a
   batch proposal that references a `TransmissionID::Solution` and does
   not disconnect the proposer.
5. A committee whose validators are a block apart keeps committing blocks
   across both cutoffs, V25 − 100 and V25, with proposals that carry
   solutions in flight at the first.
6. `coinbase_target` and `proof_target` decay to the genesis floor over
   many solution-less blocks, and every header on the way is valid. This
   includes the block where a non-zero `cumulative_proof_target` carried
   into V25 resets to zero.
7. From V25 − 100 on, a node ignores `UnconfirmedSolution` and puzzle
   request and response messages without verifying, queueing or relaying
   them, and a validator's workers drop solution IDs advertised in a
   `WorkerPing` without fetching them. The solution REST routes are gone
   or refuse every request at any height.
8. Blocks from before V25 that contain solutions and puzzle rewards still
   verify, including during a sync from genesis.

## Rationale: the case for keeping the puzzle

**"It funds ZK hardware acceleration."** The puzzle rewards fast synthesis of
random circuits plus SHA3 hashing. It rewards neither the multi-scalar
multiplication and NTT work of a real Varuna proof nor the proving of user
transactions. ARC-0043 makes the same observation. It proposed changing the
puzzle precisely so that it would "incentivize the acceleration of a full
SNARK on dedicated hardware". Hardware that wins today's puzzle is not
hardware that proves Aleo transactions faster. Delegated proving services
for real transactions already exist without this subsidy. What the subsidy
did buy is ASICs that their makers list under one algorithm and one coin.
The post-quantum migration also removes the target: the pairing-based proof system that
ARC-0043 wanted to accelerate is the part being replaced.

**"It distributes credits fairly."** It did in late 2024. Today five
addresses, run by three or four operators, receive all of it, and one
operator takes about 63%. The puzzle now distributes new credits through a
few pool operators.

**"Removing it breaks faith with provers who invested."** Provers have had
public notice that the puzzle's continuation is a governance question. The
discussion #98 comment quoted above says so. ARC-0046 set out to give
provers "at least 33%" of stake weight as "an availability guarantee for the
puzzle itself". Provers today hold about 12%. This ARC gives notice
through its discussion period and vote. It leaves every
credit already earned in place, and leaves prover stake earning ordinary
staking rewards. Deciding now is also fairer to provers than deciding
later. The ARC-0046 stake requirement doubles by 2027-07-31, and the
post-quantum migration would at best re-specify the puzzle they are
investing in.

**"Provers who built custom hardware are left with hardware they cannot
use."** That is true, and it is very unfortunate. The hardware is real.
Goldshell and IceRiver have sold ASIC miners built for the puzzle since
February 2025, and both describe their machines as dedicated to mining one
coin. IceRiver's parent company reports selling several thousand Aleo
machines in 2025. Three things should be said about it:
- Keeping the puzzle would not save this hardware for long. A puzzle
  re-specified for the post-quantum system would very likely make it
  useless anyway. The only way to keep it working is to freeze today's
  synthesis in every node, at the cost described in *The post-quantum
  migration should not have to carry the puzzle*.
- It is an inherent risk of building custom computational hardware, and it
  is not special to Aleo. Hardware built for elliptic-curve computation
  faces the same risk across the industry as proof systems move to
  post-quantum designs. Provers have been paid since mainnet launched, and
  that pay was in part compensation for this risk.
- The puzzle should have been designed so that the hardware it paid provers
  to build was useful for something other than mining. That would also
  have aligned provers with the protocol more strongly. It is unfortunate
  that it was not designed that way, and not only because provers lose
  what they invested. Hardware that can do nothing else is thrown away.
  The puzzle paid for that hardware to be built, so it is responsible for
  the ecological damage of making it and of discarding it.

**"Stakers lose income."** This is answered in *The effect on stakers*
above. In short: stakers receive fewer new credits but own a larger share of
supply, because they stop paying for the provers' two-thirds.

**"Just fix the DoS."** See *Why retire it rather than fix it* above.

## Alternatives considered

- **Keep the stakers' third as a fixed rate.** Replace `coinbase_reward / 3`
  with a per-second rate equal to its recent average, about 1.72 credits a
  second. Issuance would fall to about 129M a year, and staking yield would
  stay near 14.6%. Not chosen, for three reasons:
  - It adds a new reward term.
  - It needs a reference window and a decay schedule, both of which would
    have to be argued over.
  - It keeps about 54M credits a year of issuance that exists today only
    because of the puzzle.

  Stakers already gain share of supply without it (see the table above).
- **Redirect the whole coinbase to stakers.** Keep issuance at today's
  level. Rejected: it keeps about 163M credits a year of dilution that funds
  nothing the network needs, and non-staking holders keep paying for it.
- **Retire the puzzle in the post-quantum migration's own hard fork.**
  Rejected, for three reasons:
  - The migration would still have to be designed and tested against a
    chain that has the puzzle, which is the cost this ARC avoids.
  - It adds an economic change and a node-type removal to a fork that is
    already complex and urgent.
  - The DoS surface and the coinbase would run until then.

## Reference implementations

Draft pull requests, both tentative and written against release 5.2 and
`V25`:

- snarkVM: https://github.com/aleo-labs-protocol/snarkVM/pull/4032 defines
  `ConsensusVersion::V25`, aborts candidate solutions without verifying them
  when building a block, and rejects a block whose `solutions` field is
  populated.
- snarkOS: https://github.com/aleo-labs-protocol/snarkOS/pull/4906 adds the two
  cutoffs for proposing and signing solutions, drops the solution and puzzle
  messages and the `WorkerPing` solution IDs, and refuses the solution REST
  routes.

The drafts do not yet remove the prover node mode: a prover node exits once
the chain reaches `V25`. Each pull request description lists what is still
open.

## Dependencies

- snarkVM: a new `ConsensusVersion`, plus changes to `ledger/block` (rewards,
  header), `ledger` (`advance`, `check_next_block`,
  `is_solution_limit_reached`) and `synthesizer` (`finalize` ratifications).
- snarkOS: changes to `node/router` messages, `node/consensus`, `node/bft`
  (solution transmissions), `node/rest` routes and `node/src/prover`.
- Explorers, SDKs and pool software that read `solutions` or `PuzzleReward`.

### Backwards compatibility

This is a hard fork at V25, of the kind every `ConsensusVersion` already
is. Historical blocks keep their solutions and puzzle ratifications, and
this ARC does not change how they are verified. Only new blocks lose them.
Whether later releases keep validating history from before the
post-quantum migration is a question for that migration, not for this ARC.

## Security & compliance

Removal deletes a message type that any peer can send and that costs every
receiving node a full puzzle attempt to reject. No consensus property
depends on the puzzle. The per-epoch solution queue clearing and the
worker paths that take solutions from gossip become dead paths and should
be removed rather than left reachable. The handling of solutions inside
certified batches stays for one BFT garbage-collection window after V25,
as *Nodes* requires, and can be removed after that.

Removal also means that, from V25 on, no consensus rule depends on the exact
output of circuit synthesis. The post-quantum migration can then change
that code without a legacy path kept alive for the puzzle.

## References

- ARC-0042, ARC-0043 (discussion #77), ARC-0046, ARC-0047, ARC-0048; ARC discussion #98
  (2025-07-14).
- snarkOS issues #3290 and #4288; PRs #3225, #3694, #4289 and #4584.
- snarkVM `ledger/block/src/helpers/target.rs`, `ledger/puzzle/`,
  `ledger/src/is_solution_limit_reached.rs` at v4.12.0.
- Aleo mining hardware: Intchains Group (Goldshell) Q1 2025 results,
  <https://www.sec.gov/Archives/edgar/data/1895597/000119312525125028/d948448dex991.htm>;
  BGIN Blockchain (IceRiver) annual report for 2025,
  <https://www.sec.gov/Archives/edgar/data/1945565/000121390026048532/ea0287441-20f_bgin.htm>;
  F2Pool, "How to mine Aleo",
  <https://f2pool.io/mining/guides/how-to-mine-aleo/>.
- Zcash verification: Zebra benchmark dashboard,
  <https://zebra.zfnd.org/dev/bench/>; zcash/halo2 PR #929; Zebra system
  requirements, <https://zebra.zfnd.org/user/requirements.html>.
