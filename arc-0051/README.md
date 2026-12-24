---
arc: 51
title: ML-DSA-65 and P-521 Signature Verification Opcodes
authors: Aleo Labs
discussion: https://github.com/aleo-labs-protocol/ARCs/discussions/161
topic: Protocol
status: Active
created: 2026-12-15
signature_domain: aleo-gov-51-v1
pass_threshold: 66
quorum_threshold: 66
voting_start: 24990000
voting_end: 25513000
snapshot: 24990000
---

## Abstract

Programs can check secp256k1 ECDSA signatures in finalize today. They cannot check post-quantum signatures, or ECDSA signatures on a curve above the 128-bit security level.

This ARC adds, from consensus version `V25`:

- **`mldsa65.verify`**, which verifies ML-DSA-65 signatures (FIPS 204), a post-quantum scheme. A second form, `mldsa65.verify.ctx`, also takes a context string.
- **`ecdsa.verify.p521.sha512`**, which verifies ECDSA signatures over NIST P-521 with SHA-512 (FIPS 186-5), a classical scheme.
- **A larger array limit**, 8,192 elements instead of 2,048, so that an ML-DSA-65 signature of 3,309 bytes is one flat byte array.

All three opcodes return a boolean and run only in finalize, constructors and views. Existing programs are not affected.

## Motivation

**Post-quantum signatures are arriving on other networks.** [The Hardy Index](https://hardyindex.com/algorithms/ml-dsa) lists ML-DSA-65 as live for account signatures on NEAR, Dilithion and Quantus, and as a contract function on Stellar. Aleo programs need to check such signatures to bridge to these networks, to accept attestations from issuers that have moved to ML-DSA, and to build vaults that a post-quantum key controls.

**Finalize is the practical place to verify them.** Inside a proof, we estimate about 24 million constraints with the current Keccak circuit, almost all of it hashing. A deployment may hold at most 4,194,304. In finalize, verification takes about 0.12 ms.

**ML-DSA-65 is the one level proposed.** It is NIST security category 3, and every network named above supports it.

**P-521 is the classical option beside it.** It is the largest NIST prime curve, with about 256 bits of classical security, for issuers and custodians that already hold P-521 keys. It does not resist a quantum computer.

**The array limit has to rise with the opcode.** An ML-DSA-65 signature has 3,309 bytes, and an array holds at most 2,048 elements today. With the limit at 8,192, the signature is one flat `[u8; 3309u32]`. An opcode's operand types are fixed once it is live, so the limit and the opcode should activate together.

## Specification

### Opcodes

The opcodes take their operands in the order of the existing `ecdsa.verify` opcodes, and write a `boolean`:

```
mldsa65.verify r0 r1 r2 into r3;
mldsa65.verify.ctx r0 r1 r2 r3 into r4;
ecdsa.verify.p521.sha512 r0 r1 r2 into r3;
```

|  | `mldsa65.verify` | `ecdsa.verify.p521.sha512` |
| --- | --- | --- |
| Algorithm | `ML-DSA.Verify`, FIPS 204 Algorithm 3, parameter set ML-DSA-65 | ECDSA over NIST P-521 with SHA-512, FIPS 186-5 |
| `r0`, signature | `[u8; 3309u32]`, the FIPS 204 encoding | `[u8; 132u32]`, `r` then `s`, 66 bytes each, big-endian |
| `r1`, public key | `[u8; 1952u32]`, the FIPS 204 encoding | `[u8; 67u32]`, a compressed SEC1 point |
| `r2`, message | Any plaintext whose raw bits are a whole number of bytes | The same |
| Base cost, before the ARC-5 discount | 115,000 | 540,000 |
| Added cost per message or context byte, before the discount | 30 | 30 |

Rules for all three opcodes:

- **Message bytes.** The opcode reads the raw bits of the message, as the `.raw` variants of `ecdsa.verify` do. A `[u8; N]` message is its N bytes.
- **Exact operand types.** Any other signature or key type is refused when the program is type-checked.
- **Malformed bytes give `false`.** A signature or key that does not parse gives `false`, not an error. The existing secp256k1 opcodes return an error in this case, which fails finalize. A program that must abort can use `assert.eq` on the result.
- **Scope.** The opcodes are allowed in finalize, constructors and views, and refused in functions and closures.

Rules for one scheme:

- **`mldsa65.verify` uses pure ML-DSA with an empty context string.** For a signature made with a context, `mldsa65.verify.ctx` takes the context as a fourth operand, an array of 1 to 255 `u8` elements. Its other operands and its base cost are the same. It is a separate opcode because an array cannot be empty. Neither opcode verifies HashML-DSA signatures.
- **`ecdsa.verify.p521.sha512` hashes the message itself**, and requires `0 < r < n` and `0 < s < n`. It has no low-s rule, so `(r, s)` and `(r, n - s)` are both valid.

### Example

A program that accepts a message signed by one ML-DSA-65 key:

```
finalize claim:
    input r0 as [u8; 3309u32].public;
    input r1 as [u8; 64u32].public;
    get issuer[0u8] into r2;
    mldsa65.verify r0 r2 r1 into r3;
    assert.eq r3 true;
    contains claimed[r1] into r4;
    assert.eq r4 false;
    set true into claimed[r1];
```

`issuer` maps `u8` to the `[u8; 1952u32]` key. `claimed` is keyed by the message, not by the signature.

### Cost

The base cost is that of the existing secp256k1 opcode, 60,000, scaled by measured finalize time and rounded to the nearest 5,000. ARC-5 divides finalize costs by 25, so the base fees are 4,600 microcredits for ML-DSA-65 and 21,600 for P-521. The times are the mean of two runs on an AWS c7i.4xlarge (Xeon Platinum 8488C) with the default snarkVM build, and include loading the operands.

| Opcode | Time | Ratio | Base cost |
| --- | --- | --- | --- |
| `ecdsa.verify.digest` (secp256k1) | 65.8 µs | 1 | 60,000 |
| `mldsa65.verify`, 32-byte message | 124.6 µs | 1.89 | 115,000 |
| `ecdsa.verify.p521.sha512`, 32-byte message | 592.4 µs | 9.00 | 540,000 |

### Array Limit

`MAX_ARRAY_ELEMENTS` becomes 8,192 at `V25`. It was 32 at first, 512 from `V11` and 2,048 from `V14`.

- **Why 8,192.** An ML-DSA-65 signature needs 3,309 elements. ML-DSA-87, which may be proposed later, needs 4,627, so 4,096 would be too small.
- **The size limit on types does not change.** A type may hold about 1,048,576 bits, so an array of large elements is still limited below 8,192. For example, an array of `field` elements stays below about 4,100.
- **Values inside structs and arrays do not change.** A struct member or an array element may take at most 65,535 bits when encoded, about 1,310 `u8` elements. A signature is therefore passed as its own input, not as a struct member.

### Activation

The opcodes and the limit activate at consensus version `V25`. Before `V25`, a deployment that uses any of the opcodes, or declares an array of more than 2,048 elements anywhere, is refused. `V25` is also the version at which ARC-50 activates.

### Test Cases

**ML-DSA-65**

- A NIST ACVP signature with an empty context and a 3,310-byte message verifies. One with a 5-byte context verifies with that context and with no other.
- The NIST invalid vector "modified signature - hint" gives `false`.
- A changed bit in the message, the signature or the key gives `false`. So do all-zero and all-`0xff` keys and signatures.

**P-521**

- All 542 tests in the Wycheproof file `ecdsa_secp521r1_sha512_test.json` give their listed result: 232 valid and 310 invalid.
- A signature with a high `s` verifies.
- `r` or `s` equal to zero or at least `n`, the identity, an uncompressed key, and a point that is not on the curve give `false`.

**Activation**

- A deployment that uses any of the opcodes is refused in the block before `V25` and accepted at `V25`.
- An array of 8,192 `u8` elements is refused before `V25`. At `V25` it deploys, executes and is stored in a mapping. An array of 8,193 elements never parses.
- A deployment whose only array above 2,048 elements is declared inside finalize, by `get.dynamic` or `hash.keccak256.native.raw`, is refused before `V25`.

## Reference Implementations

Four snarkVM pull requests, stacked in this order:

1. [aleo-labs-protocol/snarkVM#4033](https://github.com/aleo-labs-protocol/snarkVM/pull/4033) loads finalize operands without copying them. The costs above depend on it.
2. [aleo-labs-protocol/snarkVM#4030](https://github.com/aleo-labs-protocol/snarkVM/pull/4030) adds `ecdsa.verify.p521.sha512` and `V25`.
3. [aleo-labs-protocol/snarkVM#4035](https://github.com/aleo-labs-protocol/snarkVM/pull/4035) raises the array limit.
4. [aleo-labs-protocol/snarkVM#4031](https://github.com/aleo-labs-protocol/snarkVM/pull/4031) adds `mldsa65.verify` and `mldsa65.verify.ctx`.

## Dependencies

- **snarkVM** holds all of the protocol changes. It gains two libraries, RustCrypto `p521` (0.14.1) and `ml-dsa` (0.1.3), both pinned to an exact version.
- **snarkOS** needs a release with the new snarkVM and the `V25` activation heights.
- **Leo** needs syntax for the three opcodes. It reads the array limit from snarkVM, so the new limit arrives with its next snarkVM update.
- **Explorers and SDKs** that parse Aleo instructions need the new snarkVM to read programs that use the opcodes.

### Backwards Compatibility

This is a consensus change, so nodes must upgrade before `V25`. A node that has not upgraded cannot parse a program that uses an opcode or a larger array.

- **Existing programs and transactions do not change.** The instructions are added after all existing ones, and no existing opcode, price or check changes.
- **The limit only goes up**, so every program that is valid today stays valid.
- **The check before `V25` had to be completed.** It decides whether a deployment declares an array that is still too large. It missed the types declared by `cast.lossy`, `call.dynamic`, `get.record.dynamic`, `get.dynamic`, `get.or_use.dynamic` and `hash.*.native`. This has no effect at today's limit. Without the fix, an upgraded node would accept such a program before `V25` and an older node would not, which could split the chain.

## Security & Compliance

- **Signature bytes must not be replay keys.** One message can have many valid signatures under one key. With ECDSA, anyone can turn `(r, s)` into `(r, n - s)`. With ML-DSA, the signer can make many. A program should record the message, or a nonce inside it.
- **The message must say what it is for.** The opcodes check only the signature. A program should put its program ID, the network and a nonce or expiry in the signed message.
- **`false` does not stop a program.** A program that ignores the result accepts every signature. It must assert the result or branch on it.
- **All validators must accept exactly the same signatures.** Both libraries are pinned to an exact version. A version change that accepts or refuses different signatures needs a new consensus version.
- **Neither library has had an independent audit**, according to its own README. The test vectors above cover valid, invalid and malformed signatures.
- **P-521 does not resist a quantum computer.** Assets that need post-quantum protection should use `mldsa65.verify`.
- **Larger arrays do not allow larger values.** The limits on the bits in a type and on transaction size do not change, and nested arrays can already reach them.

## Future Work

- **ML-DSA-87** may be proposed later, for example to verify signatures from QoreChain, which requires it on mainnet. Its 2,592-byte key and 4,627-byte signature fit the new array limit, and it needs no new library. Leaving it out now is not a statement that ML-DSA-65 is weak.
- **ML-DSA-44** is not proposed. The networks that The Hardy Index lists with only this level do not use it on mainnet yet.
- **Long arrays inside structs** need a change to how values are encoded, so that a signature can be a struct member.

## References

- [FIPS 204, Module-Lattice-Based Digital Signature Standard](https://csrc.nist.gov/pubs/fips/204/final), August 2024
- [FIPS 186-5, Digital Signature Standard](https://csrc.nist.gov/pubs/fips/186-5/final), February 2023
- [ARC-5: Reduce Execution Fees by 90% and Introduce Priority Fees](../arc-0005), which divides finalize costs by 25
- [ARC-8: Support Snark Verification in Aleo Programs](../arc-0008), which raised the array limit from 512 to 2,048
- [The Hardy Index: ML-DSA](https://hardyindex.com/algorithms/ml-dsa), networks that use or plan ML-DSA, read in December 2026
- [Project Wycheproof](https://github.com/C2SP/wycheproof) and [NIST ACVP](https://github.com/usnistgov/ACVP-Server), the sources of the test vectors
