# Classical cryptography proofs in Lean 4

Formal proofs of classical results on cryptographic protocols and ciphers, written in Lean 4 with
Mathlib. Each repository follows one paper or thesis, and its README starts with the gaps that formalizing it
exposed.

| Repository | Paper | Main gap |
|---|---|---|
| [secrecy-systems-lean](https://github.com/lean-crypto-proofs/secrecy-systems-lean) | Shannon, *Communication Theory of Secrecy Systems* (1949) | Theorem 2 is false as stated: the product of two pure ciphers that commute need not be pure. |
| [ping-pong-lean](https://github.com/lean-crypto-proofs/ping-pong-lean) | Dolev, Even and Karp, *On the security of ping-pong protocols* (1982) | The results are correct, but the algorithm does not handle an empty first word. |
| [dolev-yao-lean](https://github.com/lean-crypto-proofs/dolev-yao-lean) | Dolev and Yao, *On the security of public key protocols* (1983) | The theorems are correct, but Theorem 1 needs the words in reduced form, which the paper assumes only "for convenience". |
| [ideal-secret-sharing-lean](https://github.com/lean-crypto-proofs/ideal-secret-sharing-lean) | Brickell and Davenport, *On the classification of ideal secret sharing schemes* (1989 extended abstract) | Theorem 1 is correct, but Theorem 2 is stated for nearfields without a proof, and there the obvious construction fails. |
| [perfect-privacy-lean](https://github.com/lean-crypto-proofs/perfect-privacy-lean) | Beaver, *Security, Fault Tolerance, and Communication Complexity in Distributed Systems* (1990), chapter 8, on a result of Kushilevitz (1989) and Beaver (1989) | The theorems are correct, but the thesis's replacement for the flawed 1989 proofs has a gap too (Lemma 8.3). |
| [protocol-insecurity-lean](https://github.com/lean-crypto-proofs/protocol-insecurity-lean) | Rusinowitch and Turuani, *Protocol insecurity with a finite number of sessions and composed keys is NP-complete* (2003) | Theorem 1 fails as printed when a variable occurs only in replies. |

Some of these gaps were reported before; each README gives the credit and lists what is not
formalized.
