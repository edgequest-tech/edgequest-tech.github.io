# BN254: the curve that ran ZK on Ethereum, and why it's time to leave

Dec 8, 2026 · @EdgeQuest

On December 6, 2026, the Ethereum Foundation told everyone using BN254 to treat it as insecure, even against attackers with ordinary computers. That matters because for almost ten years BN254 has been the curve most zero-knowledge proofs on Ethereum are checked against.

This is the short version: what it is, why it got picked, why it stuck, and why it's now on the way out.

## What BN254 is

BN254 is an elliptic curve from the Barreto–Naehrig (BN) family, published in 2005. The "254" is the bit size of the prime its coordinates live in. Ethereum calls it alt\_bn128, where "128" was the security level people believed it had when the name stuck.

What makes it useful is that it's pairing-friendly. A pairing is a function e(P, Q) that takes two curve points and maps them into a bigger group, with one key property: e(a·P, b·Q) = e(P, Q)^(a·b). In practice that lets a verifier check that hidden values multiply correctly without ever seeing them.

That one trick is what makes SNARKs cheap to verify. Today BN254 sits under:

- Groth16 and PLONK proof verification on Ethereum (Tornado Cash, RAILGUN, Privacy Pools, Semaphore)
- The final proof most zk rollups post to L1, because BN254 is what Ethereum could verify cheaply
- KZG polynomial commitments used by PLONK-style provers
- Solana's alt\_bn128 syscalls and the Groth16 verifiers built on them

## Why it was adopted

It started with libsnark, the C++ library from the SCIPR Lab researchers who built the first practical SNARKs. They needed a pairing curve that was fast and had a large prime-order group. A 254-bit BN curve fit, and at the time it was believed to give about 128 bits of security.

Zcash launched in 2016 on libsnark, so its first version (Sprout) inherited the curve. Then Ethereum made it official.

The Byzantium upgrade in October 2017 added three precompiles: point addition at 0x06, scalar multiplication at 0x07 ([EIP-196](https://eips.ethereum.org/EIPS/eip-196)), and a pairing check at 0x08 ([EIP-197](https://eips.ethereum.org/EIPS/eip-197)). A precompile is a contract at a fixed address that runs as native client code instead of EVM bytecode. Without it, a pairing in plain EVM would cost far more gas than a block allows.

Istanbul (December 2019, [EIP-1108](https://eips.ethereum.org/EIPS/eip-1108)) cut the prices again: a pairing check became 45,000 gas plus 34,000 per pair of points. For years these were the only pairing precompiles on Ethereum. If you wanted to verify a proof on-chain, you used BN254. There was no second option.

## Why it worked

BN254 didn't just win by default. It was genuinely good at the job, for four reasons.

**It's fast.** The base field fits in four 64-bit machine words with two bits to spare, so arithmetic can skip some carry handling. Its embedding degree is 12, meaning the pairing output lives in a field of size p^12. That was big enough to be considered safe, and small enough to keep pairings cheap.

**Provers like it.** The group order r has r − 1 divisible by 2^28. Provers multiply huge polynomials with FFTs, and a large power of two in r − 1 lets them use simple radix-2 FFTs for circuits up to 2^28 constraints.

**It's cheap on-chain.** A Groth16 check is a few pairings plus some point math, roughly 200k–300k gas after Istanbul. That made private transfers and rollup proofs affordable on L1.

**Everyone else used it.** circom, snarkjs, gnark, arkworks and the PSE fork of halo2 all support it. Large shared trusted setups, such as Perpetual Powers of Tau, were run on it. Each new project picked BN254 because the tools, audits and setups already existed, which made the next project pick it too.

## Why it's in danger

The pressure came in three waves, from slow to sudden.

**2016: the margin shrank.** Kim and Barbulescu published exTNFS, a faster way to solve discrete logarithms in fields like p^12. A pairing moves curve problems into that field, so a faster attack there weakens the whole curve. The [IETF pairing-friendly curves draft](https://datatracker.ietf.org/doc/html/draft-irtf-cfrg-pairing-friendly-curves) now puts BN254 at about 100 bits instead of 128.

100 bits was still far out of reach, so most projects stayed. Zcash moved to BLS12-381 in 2018, and Ethereum added BLS12-381 precompiles in May 2025 ([EIP-2537](https://eips.ethereum.org/EIPS/eip-2537)). But BN254 kept its users.

**Always: quantum.** BN254 is an elliptic curve, and Shor's algorithm solves elliptic-curve discrete logs on a large enough quantum computer. That was never BN254's problem alone, but it meant the curve always had an expiry date.

**December 2026: the warning.** On December 2, US agencies said AI companies had disclosed findings affecting some cryptography in use. On December 5, [OpenAI and Anthropic](https://openai.com/index/joint-statement-recent-advances-cryptography/) said their unreleased models had found weaknesses in the underlying math, and that they are withholding the methods. On December 6, the [Ethereum Foundation](https://blog.ethereum.org/en/2026/12/06/bn254-security-warning) said BN254 should be treated as insecure against classical attackers. The EF post describes no attack, gives no cost estimate, and doesn't link the two announcements.

So what exactly broke isn't public. What a break would mean is clear, though.

Groth16 and KZG both depend on a trusted setup. The setup picks a secret number τ and publishes it only hidden inside curve points (τ·G, τ²·G, …). Anyone who can compute discrete logs on BN254 can recover τ from those points. With τ, they can build a valid-looking proof for a false statement.

For Tornado Cash, that is a withdrawal proof for a deposit that never happened, which drains the pool. For a rollup or bridge, it is a proof of a state transition that never happened. The urgent risk is forged proofs, which means stolen funds.

## What now

Ethereum L1 itself is not affected. Its consensus signatures and blob commitments use BLS12-381, and ordinary ETH and tokens need no action.

The systems at risk are those that verify BN254 proofs: Tornado Cash, RAILGUN, Privacy Pools, and rollups, bridges, and apps on any chain that use them. The EF asks Tornado Cash users to withdraw calmly over the coming weeks, never share their note, and expect fake "recovery" sites. Operators are asked to re-examine their defense in depth.

Where to move is less clear. BLS12-381 is the obvious short-term target, with about 120 bits of classical security and precompiles already live. But nobody outside the labs knows whether the new findings affect it too, and it isn't quantum-safe either. The longer road is hash-based proof systems like STARKs, whose security rests on hash functions instead of curves.

BN254 was a reasonable pick in 2014. It became permanent because it was fast, cheap and everywhere, not because anyone re-checked it each year. The lesson is about migration: a curve baked into a base layer outlives its safety margin, so the exit plan has to exist before the warning, not after.

## Sources

- [BN254 security warning](https://blog.ethereum.org/en/2026/12/06/bn254-security-warning), Ethereum Foundation
- [Joint statement on recent advances in cryptography](https://openai.com/index/joint-statement-recent-advances-cryptography/), OpenAI and Anthropic
- [Ethereum Foundation declares BN254 insecure](https://crypto.news/ethereum-foundation-bn254-security-warning-tornado/), crypto.news
- [Pairing-Friendly Curves draft](https://datatracker.ietf.org/doc/html/draft-irtf-cfrg-pairing-friendly-curves), IRTF CFRG
- [EIP-196](https://eips.ethereum.org/EIPS/eip-196), [EIP-197](https://eips.ethereum.org/EIPS/eip-197), [EIP-1108](https://eips.ethereum.org/EIPS/eip-1108), [EIP-2537](https://eips.ethereum.org/EIPS/eip-2537)
