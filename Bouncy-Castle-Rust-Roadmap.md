# Roadmap

Bouncy Castle Rust is at 0.1.4alpha (see [[0.1.4alpha Is Released]]). The alpha releases focus on the design of the
public trait and error type system in the `core` crate (`bouncycastle-core`): algorithms are reached through key
objects that hand out workers, every sensitive buffer is typed `KeyMaterial`, and what is only safe when composed
correctly lives under `hazmat`.

Released so far (0.1.4alpha):

* Hex and Base64 (constant-time)
* SHA-1 (interoperation only), SHA-2, SHA-3 and SHAKE, the SP 800-185 functions cSHAKE, KMAC, TupleHash and
  ParallelHash, SM3, RIPEMD, BLAKE2b, BLAKE2s and BLAKE3
* HMAC and HKDF, generic over the hash; PBKDF2, scrypt, the SP 800-108 KDFs, the X9.63 KDF and the SP 800-56C
  one-step KDF
* Block ciphers, bit-sliced and constant-time: AES, ARIA, Camellia, SM4 and Triple-DES, in ECB, CBC, CFB, CFB8, OFB,
  CTR, CCM and GCM, with CMAC, GMAC and key wrap (KW, KWP, TKW); AES-XTS and AES-GCM-SIV
* Ascon-AEAD128, Ascon-Hash256, Ascon-XOF128 and Ascon-CXOF128; ChaCha20, Poly1305 and ChaCha20-Poly1305
* Signatures: ML-DSA and HashML-DSA (each in a standard and a low-memory form), ECDSA over P-256, P-384, P-521,
  secp256k1 and the brainpool curves, SM2, Ed25519 and Ed448 (with their pre-hash forms), RSASSA-PKCS1-v1_5 and
  RSASSA-PSS
* Key establishment: ML-KEM (standard and low-memory, raw or through HKDF), ECC CDH over the same seven curves,
  X25519 and X448, DHKEM, HPKE, RSASVE and RSAES-OAEP; SM2 public key encryption
* The NIST HashDRBG random number generator
* `no_std` for every library crate, with `std` and `alloc` features
* A command-line interface for all of the above but HPKE

Next up:

* Argon2
* Hybrids / composites of the above
* An HPKE command in the CLI
* Feature granularity

Stretch goals for 1.0 release:
* SLH-DSA
* LMS/HSS, XMSS -- implementing the verifier is probably higher priority than a signer since signers should probably use HSMs)
* Merkle Tree Certificates
* HQC, FrodoKEM



After that, we'll tackle in some kind of order (depending on public interest and funding):

* PKIX (DER, X.509, CMS, CMP)
* integration with openssl and rustls for TLS 1.3
* PKCS#11 passthrough -- ie high-level APIs work the same regardless of whether it's using local software keys and crypto, or hardware-backed crypto.
* Softening the `#[forbid(unsafe)` stance to be able to make use of hardware acceleration such as AVX, AESNI, SHA2. Will require some formal methods work.
* JWT & CWT
* Refining the library's build system (build and release packaging, etc)

## FIPS Certification

Bouncy Castle Rust is built to be FIPS certified, so as soon as we have a stable set of cryptographic algorithms, we will be first obtaining an ACVP certificate and then beginning the (long) process of obtaining a CMVP certificate. Hopefully we will be in a position to begin this by the end of 2026, but it will depend on our progress at completing the cryptographic algorithms.

# Community feedback is most welcome!

As this is an alpha release, we're eagerly looking for feedback from the community. We would especially like feedback on the following areas:

* Public API ergonomics and granularity of exposed functionality.
* Certification / compliance concerns.
* Prioritization of roadmap items above.

You can reach us at [office@bouncycastle.org](mailto:office@bouncycastle.org) or [mike@bouncycastle.org](mailto:mike@bouncycastle.org).

Sincerely,
Mike Ounsworth 
Lead Maintainer of BC-Rust,
on behalf of the Legion of the Bouncy Castle and the entire Bouncy Castle community