# Post-Quantum Cryptography in TLS — Research Notes

A learning and research collection by **Muhammad Sohail Abbas**, MS IT student at the University of Sargodha, focusing on quantum-safe cybersecurity.

## Purpose

To organise study notes and literature summaries on post-quantum cryptography (PQC), with a focus on how post-quantum algorithms can be integrated into TLS and other secure communication protocols — clearly, honestly, and with sources cited.

## Why this matters

- A large-scale quantum computer running Shor's algorithm would break widely used public-key systems such as RSA and elliptic-curve Diffie–Hellman, which protect TLS key exchange today.
- **Harvest now, decrypt later:** traffic recorded today could be decrypted in the future, so long-lived secrets need quantum-safe protection early.
- Migration is a multi-year engineering effort: algorithms, libraries, certificates, and protocols all need updating and testing.

## Key standards and algorithms

| Standard | Algorithm | Purpose |
|---|---|---|
| FIPS 203 | ML-KEM (based on CRYSTALS-Kyber) | Key encapsulation — establishing shared secrets |
| FIPS 204 | ML-DSA (based on CRYSTALS-Dilithium) | Digital signatures |
| FIPS 205 | SLH-DSA (based on SPHINCS+) | Hash-based digital signatures |

These NIST standards are the foundation for most current PQC migration work. Algorithm choice must always be checked against the latest standards and implementation guidance.

## PQC in TLS 1.3 — concepts to study

1. **Hybrid key exchange:** combine a classical method (e.g. X25519) with a post-quantum KEM (e.g. ML-KEM) so security holds if either component remains sound.
2. **Handshake size and latency:** PQC public keys and ciphertexts are larger than classical ones, which affects handshake messages, packet fragmentation, and connection setup time.
3. **Certificates and signatures:** larger PQC signatures affect certificate chains and validation.
4. **Crypto-agility:** systems should be able to swap algorithms without redesigning the whole protocol stack.
5. **Downgrade and interoperability risks:** negotiation must not let an attacker force weaker options.

## Research questions

- How do hybrid X25519 + ML-KEM handshakes compare with classical-only TLS 1.3 in latency and message size on typical networks?
- What breaks first in real deployments: middleboxes, certificate size limits, or client support?
- How should schools, small organisations, and developers in Pakistan plan a practical PQC migration timeline?
- Which performance measurements are reproducible and comparable across studies?

## Reading log template

```markdown
### <Paper / standard title> — <authors, year>
- Source / link:
- Main contribution (2–3 lines):
- Method:
- Key findings:
- Limitations:
- Relevance to my research:
- Questions to follow up:
```

## Comparison table template

| Approach | Key / ciphertext size | Handshake impact | Standard status | Notes |
|---|---|---|---|---|
| Classical (X25519) | Small | Baseline | Current TLS 1.3 | Not quantum-safe |
| Hybrid (X25519 + ML-KEM) | Larger | To be measured from literature | IETF work in progress | Defence in depth |
| PQC-only (ML-KEM) | Larger | To be measured from literature | Emerging | Long-term direction |

Values will be filled in only from cited sources or my own documented experiments — never guessed.

## Glossary

- **KEM (Key Encapsulation Mechanism):** method for establishing a shared secret using a public key.
- **PQC:** cryptography designed to resist attacks from both classical and quantum computers.
- **TLS:** Transport Layer Security, the protocol behind HTTPS.
- **Crypto-agility:** ability to replace cryptographic algorithms efficiently.
- **Harvest now, decrypt later:** recording encrypted traffic now to decrypt with future quantum capability.

## Sources to follow

- NIST Post-Quantum Cryptography project and FIPS 203 / 204 / 205
- IETF TLS working group documents on hybrid key exchange and ML-KEM in TLS
- Peer-reviewed papers on PQC performance in TLS (cited in reading notes as added)

## Related work and interests

Computer Science teacher (Classes 6–12), Flutter/Dart developer building apps for schools and small businesses, and manual software testing (SQA) practitioner. See my [profile](https://github.com/DevSohail26) and [projects showcase](https://github.com/DevSohail26/flutter-dart-projects-showcase).

> Status: Active research-notes collection. This repository contains study notes and literature summaries only — no experimental results are claimed here. Findings will be added, with methods and sources, as the research develops.

## Author

Muhammad Sohail Abbas — Sargodha, Punjab, Pakistan

- Email: muhammad.sohail.abbas.kalyar@gmail.com
- LinkedIn: https://www.linkedin.com/in/msohailabbaskalyar/
- Medium: https://medium.com/@sohailabbaskalyar
- GitHub: https://github.com/DevSohail26
