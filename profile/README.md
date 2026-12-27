# Classical cryptography proofs in Lean 4

Formal proofs of classical results on cryptographic protocols and ciphers, written in Lean 4 with
Mathlib. Each repository follows one paper, and its README starts with the gaps that formalizing the
paper exposed.

| Repository | Paper | Main gap |
|---|---|---|
| [secrecy-systems-lean](https://github.com/lean-crypto-proofs/secrecy-systems-lean) | Shannon, *Communication Theory of Secrecy Systems* (1949) | Theorem 2 is false as stated: the product of two pure ciphers that commute need not be pure. |
| [ping-pong-lean](https://github.com/lean-crypto-proofs/ping-pong-lean) | Dolev, Even and Karp, *On the security of ping-pong protocols* (1982) | The results are correct, but the algorithm does not handle an empty first word. |
| [dolev-yao-lean](https://github.com/lean-crypto-proofs/dolev-yao-lean) | Dolev and Yao, *On the security of public key protocols* (1983) | The theorems are correct, but Theorem 1 needs the words in reduced form, which the paper assumes only "for convenience". |
| [protocol-insecurity-lean](https://github.com/lean-crypto-proofs/protocol-insecurity-lean) | Rusinowitch and Turuani, *Protocol insecurity with a finite number of sessions and composed keys is NP-complete* (2003) | Theorem 1 fails as printed when a variable occurs only in replies. |

Some of these gaps were reported before; each README gives the credit and lists what is not
formalized.
