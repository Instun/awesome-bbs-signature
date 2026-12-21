# awesome-bbs-signature
A curated list of awesome BBS signature specifications, libraries, software and resources

## Abstract
BBS is a short signature scheme built from pairing-based cryptography. A single constant-size BBS signature can sign multiple messages, and the signature holder can derive zero-knowledge proofs that selectively disclose any subset of those messages while preserving their authenticity and integrity. These proofs reveal nothing about the hidden messages or the underlying signature, and multiple proofs derived from the same signature are unlinkable. BBS is standardized by the IRTF CFRG, with companion drafts for blind issuance and per-verifier linkability, and is used to build privacy-preserving verifiable credentials.

## Specifications

### IETF / CFRG
- **The BBS Signature Scheme** — current draft: [draft-irtf-cfrg-bbs-signatures-16](https://datatracker.ietf.org/doc/draft-irtf-cfrg-bbs-signatures/16/) (15 December 2026)
    - [Editor's copy](https://identity.foundation/bbs-signature/draft-irtf-cfrg-bbs-signatures.html)
    - [Datatracker document history (draft-00 to draft-16)](https://datatracker.ietf.org/doc/draft-irtf-cfrg-bbs-signatures/)
    - [Source and issue tracker](https://github.com/decentralized-identity/bbs-signature)
- **Blind BBS Signatures** — current draft: [draft-irtf-cfrg-bbs-blind-signatures-07](https://datatracker.ietf.org/doc/draft-irtf-cfrg-bbs-blind-signatures/07/) (15 December 2026)
    - [Datatracker page](https://datatracker.ietf.org/doc/draft-irtf-cfrg-bbs-blind-signatures/)
    - [Source](https://github.com/cfrg/draft-irtf-cfrg-bbs-blind-signatures)
- **BBS per Verifier Linkability (Pseudonyms)** — current draft: [draft-irtf-cfrg-bbs-per-verifier-linkability-07](https://datatracker.ietf.org/doc/draft-irtf-cfrg-bbs-per-verifier-linkability/07/) (15 December 2026)
    - [Datatracker page](https://datatracker.ietf.org/doc/draft-irtf-cfrg-bbs-per-verifier-linkability/)
    - [Source](https://github.com/cfrg/draft-irtf-cfrg-bbs-pseudonyms)

### W3C
- **Data Integrity BBS Cryptosuites v1.0** — [W3C Candidate Recommendation Draft, 16 December 2026](https://www.w3.org/TR/vc-di-bbs/); defines the `bbs-2023` Data Integrity cryptosuite.
    - [Source and issue tracker](https://github.com/w3c/vc-di-bbs)
    - [Interoperability test suite](https://github.com/w3c/vc-di-bbs-test-suite)

### Draft compatibility notes
- Drafts 06–15 share the same cryptographic core and test vectors for `BLS12-381-SHA-256`. Drafts 07–13 contain no cryptographic changes, draft 14 contains editorial/description fixes, and draft 15 requires verifying the signature before proof generation.
- Draft 16 removes the `BLS12-381-SHAKE-256` ciphersuite and keeps `BLS12-381-SHA-256`.
- The current W3C Candidate Recommendation Draft cites BBS draft-05, Blind BBS draft-02, and per-verifier linkability draft-kalos-00.

## Libraries

Libraries are grouped by the draft revision they conform to. The grouping is based on reading each implementation (ciphersuites, digest/transcript layout, and test vectors), not only on project descriptions.

### Draft 16 (latest)
- **C++**
    - [fibjs/fibjs](https://github.com/fibjs/fibjs/tree/dev/fibjs/src/crypto/bbs) — C++ implementation in fibjs; matches draft-16 test vectors (`BLS12-381-SHA-256` only, rejects the removed `BLS12-381-SHAKE-256` suite); deterministic `CoreSign`, point/scalar validation, and signature verification before proof generation.
- **JavaScript**
    - [Wind4Greg/grotto-bbs-signatures](https://github.com/Wind4Greg/grotto-bbs-signatures) — pure JavaScript implementation using `@noble/curves`; passes the draft-16 test vectors (`BLS12-381-SHA-256` only) and implements Blind BBS draft-07 and Per-Verifier Linkability draft-07 with compact Sigma proofs.

### Draft 14
- **TypeScript / Node.js**
    - [microsoft/bbs-node-reference](https://github.com/microsoft/bbs-node-reference) — reference implementation matching the 29 October 2026 specification (draft-14); supports `BLS12-381-SHA-256` and `BLS12-381-SHAKE-256`. Not intended for production use.

### Draft 13
- **C**
    - [Fraunhofer-AISEC/libbbs](https://github.com/Fraunhofer-AISEC/libbbs) — spec-compliant C implementation of draft-13; supports `BLS12-381-SHA-256` and `BLS12-381-SHAKE-256`; built on `blst`; includes draft fixtures.

### Draft 12
- **TypeScript / WebAssembly (C++)**
    - [herumi/bbs-wasm](https://github.com/herumi/bbs-wasm) — WebAssembly wrapper around the C++ BBS implementation in `mcl`; follows draft-12 (`BLS12-381-SHA-256`) and adds an experimental range-predicate extension.

### Draft 09
- **Rust**
    - [ilumary/libbbs-rs](https://github.com/ilumary/libbbs-rs) — pure Rust implementation (no `unsafe`), following draft-09; supports both ciphersuites and is validated against the draft fixtures.
- **Go**
    - [DouJiangGroup/go-bbs-plus](https://github.com/DouJiangGroup/go-bbs-plus) — Go implementation (gnark-crypto) following the 7 July 2025 specification (draft-09); implements the `BLS12-381-SHAKE-256` ciphersuite; described as incomplete (use at your own risk).

### Draft 08
- **Rust / WebAssembly / JavaScript/TypeScript (Deno)**
    - [herculas/bbs-signature](https://github.com/herculas/bbs-signature) — Rust implementation compiled to WASM with JS/TS bindings; implements BBS draft-08, Blind BBS draft-01, and Per-Verifier Linkability draft-01; supports both ciphersuites.

### Draft 06 (core unchanged in drafts 06–15)
- **JavaScript**
    - [digitalbazaar/bbs-signatures](https://github.com/digitalbazaar/bbs-signatures) — JavaScript implementation; core BBS follows draft-06 (both ciphersuites; test vectors unchanged through draft-15); also provides Blind BBS ([draft-kalos-bbs-blind-signatures-03](https://datatracker.ietf.org/doc/draft-kalos-bbs-blind-signatures/03/)) and BBS Pseudonyms ([draft-kalos-bbs-per-verifier-linkability-00](https://datatracker.ietf.org/doc/draft-kalos-bbs-per-verifier-linkability/00/)) interfaces.
- **Lua / C**
    - [dyne/Zenroom](https://github.com/dyne/Zenroom/blob/master/src/lua/crypto_bbs.lua) — BBS implementation in Zenroom's Lua crypto VM (backed by C); signing and challenge transcript match draft-06; supports both ciphersuites.
- **Rust**
    - [hashcloak/bbs_sign](https://github.com/hashcloak/bbs_sign) — arkworks implementation verified against draft-06 test vectors; supports `BLS12-381-SHA-256` and a non-standard BN254 ciphersuite; includes a [Solidity verifier](https://github.com/hashcloak/bbs_verifier). Unaudited.

### Draft 05
- **Java**
    - [roblesjoel/P2_BBS_Signature](https://github.com/roblesjoel/P2_BBS_Signature) — Java university project; passes all draft-05 test vectors.

### Draft 03
- **Rust (with C, Java, Objective-C, React Native, and WASM wrappers)**
    - [mattrglobal/pairing_crypto](https://github.com/mattrglobal/pairing_crypto) — pairing-based cryptography library implementing BBS draft-03; supports both ciphersuites.

### Legacy BBS+ (pre-IETF; CDL16 / Hyperledger Ursa)
These implement BBS+ from [CDL16](https://eprint.iacr.org/2016/663) (using the BLAKE2B hash-to-curve DST) rather than the CFRG BBS drafts, and are not test-vector compatible with drafts 03+.
- [hyperledger-archives/ursa](https://github.com/hyperledger-archives/ursa) — Rust BBS+ implementation (`libzmix/bbs`); Hyperledger Ursa is end-of-life and archived.
- [hyperledger-aries/aries-bbs-go](https://github.com/hyperledger-aries/aries-bbs-go) — Go BBS+ implementation extracted from Aries Framework Go; archived.
- [hyperledger-aries/aries-framework-go](https://github.com/hyperledger-aries/aries-framework-go/tree/main/component/kmscrypto/crypto/primitive/bbs12381g2pub) — archived; contains the original `bbs12381g2pub` package extracted to `aries-bbs-go`.
- [trustbloc/bbs-signature-go](https://github.com/trustbloc/bbs-signature-go) — Go BBS+ implementation following CDL16 section 4.3.
- [suutaku/go-bbs](https://github.com/suutaku/go-bbs) — Go BBS+ implementation based on Ursa and Aries Framework Go, with blind signing support.
- [mikaelaTar/go-bbs-signatures](https://github.com/mikaelaTar/go-bbs-signatures) — Go port of Hyperledger Ursa BBS+.
- [andrewwhitehead/ursa-bbs-py](https://github.com/andrewwhitehead/ursa-bbs-py) — Python bindings for Ursa BBS+.
- [StevenTCramer/bbs-signatures-dotnet](https://github.com/StevenTCramer/bbs-signatures-dotnet) — .NET wrapper for the C-callable `ffi-bbs-signatures` (Ursa-based).
- [anupsv/BBSplus-signatures](https://github.com/anupsv/BBSplus-signatures) — Go implementation of legacy BBS+ (`Q1`/`Q2` signature with random `e`, `s`); its README cites draft-03, but the implementation is pre-draft-03 and not draft-03 compatible. Educational/unaudited.
- [bolihuacha/bbs-signature-python](https://github.com/bolihuacha/bbs-signature-python) — minimalist educational Python BBS+ implementation; not draft test-vector compatible.
- [haardikk21/bbs-signatures](https://github.com/haardikk21/bbs-signatures) — copy of the former MATTR JavaScript BBS+ library (Ursa/WASM based).
- [tmarkovski/ffi-bbs-signatures](https://github.com/tmarkovski/ffi-bbs-signatures) — copy of the former MATTR FFI wrapper around Ursa BBS+.
- [animo/react-native-bbs-signatures](https://github.com/animo/react-native-bbs-signatures) — archived React Native wrapper around `ffi-bbs-signatures`.
- [FlexFinTx/bbs-signatures-react-native](https://github.com/FlexFinTx/bbs-signatures-react-native) — React Native wrapper for `ffi-bbs-signatures`.

> The former MATTR repositories `mattrglobal/bbs-signatures`, `mattrglobal/node-bbs-signatures`, and `mattrglobal/ffi-bbs-signatures`, as well as `trinsic-id/bbs` (previously listed as a draft-03 reference implementation), are no longer available on GitHub.

### Paper-based / modified implementations
- [docknetwork/crypto](https://github.com/docknetwork/crypto) — Rust library implementing BBS ([TZ23](https://eprint.iacr.org/2023/275)) and BBS+ ([CDL16](https://eprint.iacr.org/2016/663)), threshold variants, and a composite proof system. Its `proof_23_ietf` module is inspired by the IETF draft but modified (it does not assume the `signature domain` message); the library uses its own proof/parameter conventions and is not interoperable with CFRG draft test vectors.
- [docknetwork/crypto-wasm-ts](https://github.com/docknetwork/crypto-wasm-ts) — TypeScript abstractions over `docknetwork/crypto-wasm` (BBS/BBS+ credentials, composite proofs, accumulators, blind requests, pseudonyms); uses the same conventions as the underlying Rust library.

### Experimental / derived schemes
- [sirosfoundation/zk-cred-bbs](https://github.com/sirosfoundation/zk-cred-bbs) — Rust blind BBS with hardware key binding; base BBS draft-08 plus a key-binding extension (CFRG PR #48, "Add native key binding"); pre-standard profile with documented deviations; UniFFI/Go/WASM bindings; not for production.

## Tooling & Software
- [digitalbazaar/bbs-2023-cryptosuite](https://github.com/digitalbazaar/bbs-2023-cryptosuite) — JavaScript implementation of the W3C `bbs-2023` Data Integrity cryptosuite for `jsonld-signatures`, backed by `@digitalbazaar/bbs-signatures` (draft-06 core).
- [digitalbazaar/bls12-381-multikey](https://github.com/digitalbazaar/bls12-381-multikey) — BLS12-381/BBS key pair utilities used by the `bbs-2023` cryptosuite.
- [w3c/vc-di-bbs-test-suite](https://github.com/w3c/vc-di-bbs-test-suite) — interoperability test suite for Data Integrity BBS cryptosuites.
- [Wind4Greg/BBS-Draft-Checks](https://github.com/Wind4Greg/BBS-Draft-Checks) — educational Python/JavaScript examples for checking BBS draft procedures, including a single-file `BBSAllinOne.js`; reflects an earlier draft revision (last updated 2023).

## Resources
- [Revisiting BBS Signatures (TZ23)](https://eprint.iacr.org/2023/275) — academic paper behind the draft-03 redesign.
- [Anonymous Attestation Using the Strong Diffie Hellman Assumption Revisited (CDL16)](https://eprint.iacr.org/2016/663) — BBS+ paper behind legacy implementations.
- [Draft fixtures / test vectors](https://github.com/decentralized-identity/bbs-signature/tree/main/tooling/fixtures) — machine-readable test fixtures used by the specification and implementations.
- [Grotto Networking BBS Signature Demo](https://www.grotto-networking.com/BBSDemo/) — interactive browser demo.
