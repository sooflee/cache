# How Encryption Actually Works: From AES to ML-KEM

Nobody encrypts a message with "an algorithm" anymore. A browser opening a connection to a bank runs half a dozen primitives before your first byte of data moves: an elliptic-curve key exchange, a post-quantum key encapsulation, a key derivation function, a symmetric cipher, and a message authentication code. Each one solves a different problem, and most of them fail in a way that has nothing to do with the math being wrong.

This piece walks through the main families — symmetric ciphers, Diffie-Hellman, RSA, elliptic curves, and the new post-quantum schemes like ML-KEM — and explains what each one actually does to a message on the way out and on the way back in.

## The problem splits in two

Encryption has two jobs that pull in opposite directions. You want confidentiality, so only the intended recipient can read the message. You also want the recipient to be able to decrypt it at all, which means the two of them need to share something the attacker doesn't have.

That shared thing is a key. If both sides use the same key, you have **symmetric** encryption: fast, simple, and the workhorse for essentially all bulk data. If the two sides use different keys, one public and one private, you have **asymmetric** (public-key) encryption: slower and more mathematically delicate, but it solves the problem symmetric encryption can't, which is how two parties who have never met agree on a key in the first place.

Real systems use both. The asymmetric layer establishes or wraps a symmetric key, and the symmetric layer encrypts the actual data. This is called **hybrid encryption**, and it is what TLS, SSH, Signal, PGP, and every messenger you use are doing underneath.

## Symmetric encryption

### AES

The Advanced Encryption Standard has been the default block cipher since 2001. It takes a 128-bit block and a key of 128, 192, or 256 bits, and produces a 128-bit block of ciphertext. The same key reverses it.

AES is a **substitution-permutation network**. It runs the input through 10, 12, or 14 rounds depending on key size, and each round applies four operations:

- **SubBytes** replaces every byte using a fixed 256-entry lookup table (the S-box), the only non-linear step.
- **ShiftRows** rotates the rows of the 4×4 byte state by different offsets.
- **MixColumns** mixes each column using arithmetic in GF(2⁸).
- **AddRoundKey** XORs the state with a round key derived from the main key.

The last round skips MixColumns. Decryption applies the inverses in reverse order, using the round keys in reverse. Key expansion itself is a small program: it stretches 128 or 256 bits of key into eleven or fifteen 128-bit round keys, and the schedule is designed so that recovering the key from the round keys is as hard as breaking the cipher.

In practice you rarely call the block cipher directly. Most implementations use AES in a mode that turns it into a stream cipher, which means decryption is the same operation as encryption: generate a keystream and XOR it with the data. That symmetry is a big part of why AES is so fast — modern CPUs have dedicated `AES-NI` instructions that process a round in a couple of cycles.

### Modes and the AEAD era

A raw block cipher only encrypts fixed 16-byte blocks, and naively chaining blocks together has produced some of the most famous disasters in the field. ECB mode, which encrypts each block independently, preserves patterns; the classic demonstration is an image whose outline is still visible in the ciphertext.

The modern answer is an **AEAD** (authenticated encryption with associated data) mode, which gives you confidentiality and integrity in one primitive. Two dominate:

**AES-GCM** runs AES in counter mode for the data and computes a GHASH over the ciphertext and any associated data, then encrypts the result into a 128-bit authentication tag. Decryption recomputes the tag and refuses to release plaintext if it doesn't match. GCM is fast on hardware with AES instructions and is the default in TLS 1.3.

**ChaCha20-Poly1305** is the software-friendly alternative. ChaCha20 is a stream cipher built from 20 rounds of additions, rotations, and XORs on 32-bit words — no lookup tables, so it's naturally constant-time and quick on CPUs without AES acceleration, which is most phones and many embedded chips. Poly1305 provides the authentication tag. It's what TLS uses on devices where AES-GCM is slow or risky.

Both modes have the same fatal weakness: **nonce reuse**. The nonce is a per-message value that must never repeat under the same key. Reuse it in GCM and an attacker can XOR two ciphertexts to cancel the keystream, and can often recover the authentication subkey outright. This is not a theoretical concern; it has broken real systems, including some encrypted-database products and the occasional VPN.

## How two strangers agree on a key

Diffie-Hellman, published in 1976, was the first practical answer. Two parties pick a large prime *p* and a generator *g*. Alice picks a secret *a* and sends *gᵃ mod p*. Bob picks *b* and sends *gᵇ mod p*. Alice computes (*gᵇ*)ᵃ, Bob computes (*gᵃ*)ᵇ, and both land on *gᵃᵇ mod p*. An eavesdropper sees *gᵃ* and *gᵇ* but recovering *gᵃᵇ* requires solving the discrete logarithm problem.

The elliptic-curve version, ECDH, replaces the multiplicative group with a curve over a finite field. The shared secret becomes a point on the curve derived from multiplying a public point by a private scalar twice. The security is much higher per bit: a 256-bit curve gives roughly the same strength as a 3072-bit finite-field group, which is why ECDH is everywhere.

**X25519** is the specific construction you'll see most often. It uses Curve25519, a Montgomery curve designed by Daniel Bernstein to be fast and to avoid the usual implementation traps. Scalars are clamped (three low bits cleared, the top two adjusted) so that small-subgroup attacks don't apply, and the implementation can be written without secret-dependent branches.

The output of a key exchange is not usually used as a key directly. It goes through a KDF, typically HKDF, which extracts entropy and expands it into separate keys for each direction. That separation matters: reusing one key for both directions in a protocol invites reflection attacks.

## RSA

RSA, from Rivest, Shamir, and Adleman in 1977, is the scheme most people picture when they hear "encryption." Its security rests on the difficulty of factoring the product of two large primes.

### Key generation

1. Pick two large random primes *p* and *q*.
2. Compute *n = p·q* and *λ(n) = lcm(p−1, q−1)*.
3. Choose a public exponent *e*, almost always 65537.
4. Compute *d = e⁻¹ mod λ(n)*.

The public key is *(n, e)*. The private key is *(n, d)*, usually stored with *p*, *q*, and the CRT coefficients so decryption can run faster.

### The raw operation

Encryption is *c = mᵉ mod n*. Decryption is *m = cᵈ mod n*. That's it, and it's why RSA is easy to explain and hard to use safely. A tiny example: with *p = 61*, *q = 53*, *n = 3233*, *e = 17*, and *d = 2753*, the message 65 encrypts to 2790:

```
65^17 mod 3233 = 2790
2790^2753 mod 3233 = 65
```

Real keys are 2048 or 4096 bits, and nobody computes the exponentiation directly. Implementations use the Chinese Remainder Theorem, computing modulo *p* and *q* separately and recombining, which cuts the work by roughly a factor of four.

### Why padding is mandatory

Textbook RSA is deterministic: the same message always produces the same ciphertext. It is also multiplicatively malleable — given *c₁ = m₁ᵉ* and *c₂ = m₂ᵉ*, an attacker can compute *(c₁c₂)ᵉ*, which decrypts to *m₁m₂*. And it leaks structure for small messages.

So nobody encrypts with raw RSA. They use **RSA-OAEP** (Optimal Asymmetric Encryption Padding). OAEP takes the message, hashes it, pads it with a random seed, and masks both halves with MGF1, a hash-based mask generator. The result is randomized (encrypting the same message twice gives different ciphertexts) and the padding is checked on decryption.

That check is itself a hazard. If the implementation distinguishes "padding invalid" from "padding valid but plaintext wrong" in its error messages or timing, you get a **padding oracle**, and Bleichenbacher's 1998 attack turns that into full decryption. Modern code verifies padding in constant time and fails with one generic error.

### RSA signatures

RSA also signs, using the private exponent in the other direction. The signer hashes the message and raises the hash to *d*; the verifier raises the signature to *e* and compares. As with encryption, raw RSA signatures need padding — **PSS** is the modern choice, PKCS#1 v1.5 the older one still found in certificates.

Signatures are how RSA is used most today. Encrypting bulk data with RSA is rare outside of wrapping a symmetric key, because it's slow and the padding is fragile. A 2048-bit RSA key gives roughly 112 bits of classical security, which is fine for now but is exactly the kind of thing a quantum computer would erase.

## Elliptic curves

Elliptic-curve cryptography replaces modular exponentiation with point multiplication on a curve. The security assumption is the elliptic-curve discrete logarithm problem: given *Q = dG*, find *d*.

**ECDSA** is the signing standard. To sign a hash *z* with private key *d*: pick a random *k*, compute *R = kG*, set *r = R.x mod n*, and *s = k⁻¹(z + rd) mod n*. The signature is *(r, s)*. Verification reconstructs the point from *r*, *s*, and the public key and checks it matches. The nonce *k* must be secret and never reused. Reuse it once and anyone who sees two signatures can solve for the private key — the failure that broke the PlayStation 3's signing key.

**Ed25519** is a newer, more foolproof design. It uses a twisted Edwards curve, hashes the private key to derive both the scalar and a per-message nonce, and produces 64-byte signatures. Because the nonce is deterministic, the catastrophic *k*-reuse bug mostly disappears. It's the default in SSH, Signal, and many modern protocols.

Compared with RSA, elliptic curves give the same security with far smaller keys and much faster operations. A 256-bit ECDSA key matches a 3072-bit RSA key. That's why the industry moved, and why the post-quantum transition is more disruptive for ECC than for AES.

## The supporting cast

Three primitives do quiet but essential work in every protocol.

**Hash functions** (SHA-256, SHA-3) compress arbitrary input into a fixed digest. They're used for integrity checks, for deriving keys, and inside signatures. Collision resistance matters for signatures; preimage resistance matters for passwords.

**MACs** authenticate data with a shared key. HMAC-SHA256 is the standard construction. A MAC proves a message came from someone holding the key, without encrypting it. Encrypt-then-MAC is the safe composition order, and AEAD modes bake it in.

**KDFs** turn one secret into many. HKDF is the usual choice in protocols: it extracts a uniform key from a possibly non-uniform input, then expands it with a context label. For passwords you want a deliberately slow KDF — PBKDF2, scrypt, or Argon2 — because the input has low entropy and you're trying to make guessing expensive.

## The quantum problem

Two quantum algorithms change the picture. **Shor's algorithm** solves integer factorization and discrete logarithms in polynomial time, which breaks RSA, finite-field Diffie-Hellman, and elliptic-curve cryptography outright. **Grover's algorithm** gives a quadratic speedup on brute-force search, which halves the effective security of a symmetric key: AES-128 drops to roughly 64 bits, AES-256 to 128.

Grover's speedup is less alarming than it sounds. A useful attack needs billions of coherent operations, and the parallelism doesn't help as much as people assume. AES-256 is considered safe. Shor's algorithm is the real problem, and it applies to every public-key scheme in current deployment.

The other half of the threat is **harvest now, decrypt later**. An adversary can record encrypted traffic today and wait. If the data still matters in ten years, forward secrecy doesn't save you — the session keys are ephemeral, but the key exchange that produced them is recorded too, and a future quantum computer can recover it. That's why the migration is happening now rather than when a machine exists.

## ML-KEM

In August 2024, NIST published FIPS 203, which standardized **ML-KEM** (Module-Lattice-Based Key Encapsulation Mechanism), derived from the CRYSTALS-Kyber submission. It is the first post-quantum primitive most systems will deploy, and it's already in Chrome and Cloudflare's TLS stacks.

ML-KEM is a **KEM**, not a general-purpose cipher. You don't encrypt a message with it. You use it to establish a 32-byte shared secret, which then keys AES or ChaCha20. That distinction matters: a KEM has three algorithms — KeyGen, Encapsulate, Decapsulate — and no "encrypt this arbitrary data" operation.

### The hard problem

ML-KEM's security rests on **Module-Learning With Errors** (Module-LWE). You're given a matrix *A* and a vector *t = A·s + e*, where *s* and *e* are small random vectors, and asked to recover *s*. Without the noise *e* it's linear algebra. With it, the problem is believed hard even for quantum computers, because there's no known efficient quantum algorithm for lattice problems of this shape.

The arithmetic happens in the ring *R_q = Z_q[X]/(X²⁵⁶ + 1)* with *q = 3329*. Polynomials are 256 coefficients, each modulo 3329. Multiplication in this ring is done with a Number Theoretic Transform, which is a finite-field analogue of the FFT. The modulus was chosen so that 3329 − 1 is divisible by 256, which makes the NTT exact and fast.

### Key generation

The scheme works with *k* polynomials at a time, where *k* is 2, 3, or 4 depending on the security level. The public matrix *A* is generated pseudo-randomly from a 32-byte seed ρ, so it doesn't need to be transmitted.

1. Sample a random seed and expand it into *A*.
2. Sample small secret and error polynomials *s* and *e* from a centered binomial distribution.
3. Compute *t = A·s + e* in the NTT domain.
4. The public key is the encoding of *t* plus the seed ρ.
5. The private key is the encoding of *s* (plus the public key and a hash of it).

Notice that the private key is just the small vector *s*. The security comes from the noise: *t* looks uniform, and recovering *s* from *(A, t)* is the LWE problem.

### Encapsulation

To send a shared secret to the holder of the public key:

1. Generate a random 32-byte value *m*.
2. Hash *m* together with the public key to derive a seed, and expand that into the encryption randomness.
3. Sample small vectors *r*, *e₁*, *e₂*.
4. Compute *u = Aᵀ·r + e₁* and *v = tᵀ·r + e₂ + encode(m)*.
5. Compress *u* and *v* and send them as the ciphertext.

The shared secret *K* is a hash of *m* and the ciphertext. The receiver never sees *m* directly; it's hidden inside *v* under a layer of noise.

### Decapsulation

The receiver has *s* and the ciphertext *(u, v)*:

1. Compute *v − sᵀ·u*. Because *t = As + e*, the *A* terms cancel and you're left with *encode(m) + small noise*.
2. Decode *m* by rounding each coefficient to the nearest of the two message levels.
3. Recompute the shared secret from *m* and the ciphertext.

The noise is the whole trick, and also the whole difficulty. The message is encoded by mapping each bit to 0 or *q*/2 ≈ 1664.5, and each bit is spread across many coefficients, so the accumulated error has to stay well below *q*/4 ≈ 832 for the rounding to come out right. The parameters are chosen so the decryption failure probability is around 2⁻¹³⁹ for ML-KEM-768 — negligible, but not zero, which is why the standard specifies exactly how to handle a failure.

That handling is **implicit rejection**. After decoding, the receiver re-encrypts *m* and checks whether the result matches the ciphertext it received. If it does, the shared secret is the real one. If not, it derives a pseudorandom key from a secret value stored in the private key and the ciphertext, and returns that instead. The caller gets 32 bytes either way and has no way to tell which happened, which closes off the chosen-ciphertext attacks that a plain "decryption failed" error would enable. This is the Fujisaki-Okamoto transform, and it's what makes the scheme CCA-secure rather than merely CPA-secure.

### Parameters

| Variant | *k* | Public key | Ciphertext | NIST level | Rough classical security |
|---|---|---|---|---|---|
| ML-KEM-512 | 2 | 800 B | 768 B | 1 | ~AES-128 |
| ML-KEM-768 | 3 | 1184 B | 1088 B | 3 | ~AES-192 |
| ML-KEM-1024 | 4 | 1568 B | 1568 B | 5 | ~AES-256 |

The sizes are the cost of the migration. An X25519 public key is 32 bytes; an ML-KEM-768 public key is 1184, and the ciphertext is another 1088. TLS handshakes get bigger, some networks with small MTUs notice, and anything storing keys in fixed-size fields needs to change.

### Hybrids

Nobody deploys ML-KEM alone yet, and that's deliberate. Lattice cryptography is younger than RSA and ECC, and a break in ML-KEM would be catastrophic. The standard practice is to run a classical exchange and a post-quantum KEM together and combine the shared secrets through the KDF.

**X25519MLKEM768** does exactly that: X25519 plus ML-KEM-768, concatenated and fed into the TLS key schedule. The connection is secure if *either* primitive holds. That protects against a quantum break of X25519 and against an unexpected classical break of ML-KEM. Chrome has shipped it by default, and it now accounts for a large share of TLS 1.3 traffic.

The combination is not a formal proof of security, but it's a pragmatic hedge, and it's the right one while the lattice schemes accumulate cryptanalysis.

## The post-quantum signatures

Encryption isn't the only thing Shor's algorithm breaks. Signatures need replacing too, and NIST standardized two families in the same batch.

**ML-DSA** (FIPS 204), from Dilithium, is lattice-based and uses a Fiat-Shamir-with-aborts construction: the signer produces a candidate signature, checks whether it leaks information about the secret, and if so throws it away and tries again. Signatures are 2.4–4.6 KB, public keys 1.3–2.6 KB. It's the general-purpose replacement for ECDSA and RSA signatures.

**SLH-DSA** (FIPS 205), from SPHINCS+, is hash-based and makes no lattice assumptions at all — its security rests only on the hash function. The tradeoff is size: signatures run from about 7.8 KB to nearly 50 KB, and signing is slow. It's the conservative backup, used where you want a signature scheme that would survive even a break in lattice cryptography.

## Putting it together

### A TLS 1.3 handshake

Here's what the pieces look like in one real protocol.

The client sends a ClientHello listing supported cipher suites and a **key share** — for X25519MLKEM768, that's a 32-byte X25519 public key plus a 1184-byte ML-KEM encapsulation key. The server picks the suite, generates its own key share, and encapsulates against the client's ML-KEM key while doing its own X25519 exchange.

Both sides now have two shared secrets. They concatenate them and run HKDF-Extract, then HKDF-Expand-Label with labels like `"c hs traffic"` and `"s hs traffic"` to derive separate handshake keys for each direction. Everything after the ServerHello is encrypted under those keys, including the server's certificate and its signature over the handshake transcript. The Finished messages are MACs over that transcript, so any tampering with the early messages breaks the handshake.

Once the handshake completes, new labels derive the application traffic secrets. The ephemeral keys are discarded, which gives **forward secrecy**: compromising the server's long-term signing key later doesn't decrypt past sessions.

The signature in the CertificateVerify message is where ML-DSA will eventually replace ECDSA. Encryption has a working post-quantum option today; signatures are further behind, which is one reason the transition will take years.

### The Signal protocol

Messaging apps solve a harder problem: the server shouldn't be able to read anything, and messages should stay secure even if a device is compromised later.

Signal's **X3DH** (and its post-quantum successor PQXDH) establishes an initial shared secret from the sender's identity key, an ephemeral key, and the recipient's signed prekey and one-time prekey. PQXDH adds an ML-KEM encapsulation to that mix.

After the initial handshake, the **Double Ratchet** takes over. Every message advances a symmetric chain key, deriving a fresh message key that is deleted after use. Periodically, a new Diffie-Hellman exchange ratchets the root key forward. The result is that a stolen key decrypts at most the messages around the moment of compromise, not the conversation before or after it.

That property — **post-compromise security** — is something TLS doesn't provide within a connection, and it's why the messenger protocols look so much more complicated than a web handshake.

## Side by side

| Scheme | Type | Hard problem | Key/ciphertext size | Status |
|---|---|---|---|---|
| AES-256-GCM | Symmetric AEAD | No known practical break | 32 B key | Ubiquitous |
| ChaCha20-Poly1305 | Symmetric AEAD | No known practical break | 32 B key | Ubiquitous |
| X25519 | Key exchange | ECDLP on Curve25519 | 32 B | Ubiquitous |
| RSA-2048 | Encryption / signature | Integer factorization | 256 B | Legacy, being retired |
| ECDSA P-256 | Signature | ECDLP | 64 B sig | Ubiquitous, quantum-vulnerable |
| Ed25519 | Signature | ECDLP | 64 B sig | Ubiquitous, quantum-vulnerable |
| ML-KEM-768 | KEM | Module-LWE | 1184 B pk, 1088 B ct | Standardized, deploying |
| ML-DSA-65 | Signature | Module-LWE/SIS | 1952 B pk, 3309 B sig | Standardized, deploying |
| SLH-DSA-128s | Signature | Hash preimage | 32 B pk, 7856 B sig | Standardized, niche |

## How these systems actually fail

Almost no one breaks AES or RSA by solving the underlying math. The failures are implementation and composition:

- **Nonce reuse** in GCM or ChaCha20-Poly1305. Catastrophic and easy to do accidentally when a counter resets after a reboot.
- **Textbook RSA**, or RSA with a broken padding check. Bleichenbacher's attack still works against systems written this decade.
- **Timing side channels.** Comparing MACs with `==` instead of a constant-time comparison leaks the correct prefix byte by byte.
- **Weak randomness.** Keys generated with a predictable PRNG, or nonces derived from timestamps, have broken real products.
- **Downgrade attacks.** A protocol that lets an attacker strip the post-quantum key share and fall back to X25519 has gained nothing.
- **Missing authentication.** Encryption without a MAC lets an attacker flip bits in the ciphertext, which in some formats is enough to change meaning.
- **Key management.** The hardest part. Keys in environment variables, keys committed to git, keys that never rotate, and one key reused across every service.

The pattern is consistent: the cryptography is usually fine, and the code around it isn't. That's why the practical advice is to use a well-reviewed library, a high-level protocol like TLS or Noise, and as few custom constructions as possible.

## What to read next

For the standards, FIPS 203, 204, and 205 are readable and definitive on the post-quantum schemes. For the classical side, *Serious Cryptography* by Jean-Philippe Aumasson is the best single book, and the Boneh-Shoup draft is free online if you want the proofs. For protocol design, the Noise Protocol Framework specification is short and shows how the primitives get composed.

The field is in the middle of its biggest transition since the 1990s. The algorithms are settled; the deployment, the key sizes, and the signature migration are the work of the next decade.
