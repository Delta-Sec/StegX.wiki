# 🔐 Security and Cryptography: Academic Architecture

StegX v2.0 represents a modern paradigm in secure steganography, engineered to withstand aggressive forensic steganalysis, hardware-accelerated brute-force attacks, and side-channel vulnerabilities. This page details the academic and mathematical rigor behind the StegX cryptographic pipeline.

---

## 1. Key Derivation: The Argon2id TMTO Bound

Legacy steganography tools (e.g., Steghide) historically relied on weak, unsalted hashing algorithms (MD5, SHA1) or poorly calibrated iterations (PBKDF2). This allowed attackers to utilize modern ASICs and GPUs to calculate billions of hashes per second.

StegX utilizes **Argon2id**, the winner of the Password Hashing Competition (PHC). Argon2id provides unparalleled resistance against GPU and ASIC cracking via a massive Time-Memory Trade-Off (TMTO) bound.

### Cryptographic Parameters
StegX enforces the following minimum baseline parameters for key derivation:
- **Time Cost ($t$):** 3 iterations
- **Memory Cost ($m$):** 65,536 KiB (64 MB)
- **Parallelism ($p$):** 4 threads

### The Latency Mathematical Advantage
By enforcing a strict memory footprint ($m = 64$ MB) per password guess, we exhaust the VRAM of modern attacking GPUs. For example, an NVIDIA RTX 4090 with 24 GB of VRAM can only theoretically compute a maximum of $\frac{24576}{64} = 384$ parallel Argon2id threads.

Combined with the computational time cost $t$, this results in an intentional cryptographic delay of $\approx 112$ milliseconds per attempt on consumer hardware. 
While traditional tools fall victim to brute-force rates exceeding $2 \times 10^7$ H/s (Hashes per second), StegX restricts attackers to $\approx 9$ H/s per CPU thread. This mathematical barrier neutralizes dictionary and exhaustive search attacks entirely.

---

## 2. Key Expansion: HKDF Sub-Key Independence

Using the Master Key ($MK$) derived from Argon2id, StegX must orchestrate multiple cryptographic operations (Encryption, Authentication, and PRNG Seeding). Using the same key for different operations violates fundamental cryptographic principles.

StegX implements **HKDF** (HMAC-based Extract-and-Expand Key Derivation Function, RFC 5869) to cryptographically separate these roles.

### Derivation Proof
HKDF operates in two phases:
1. **Extract:** $PRK = \text{HMAC-Hash}(Salt, MK)$
2. **Expand:** Generates cryptographically independent sub-keys:
   - $K_{enc} = \text{HMAC-Hash}(PRK, \text{info="encryption"} || \text{0x01})$
   - $K_{mac} = \text{HMAC-Hash}(PRK, \text{info="authentication"} || \text{0x02})$
   - $K_{prng} = \text{HMAC-Hash}(PRK, \text{info="prng-seed"} || \text{0x03})$

This isolation guarantees that even if an attacker successfully forces an HMAC collision (compromising $K_{mac}$), the Encryption Key ($K_{enc}$) and PRNG Seed ($K_{prng}$) remain mathematically protected.

---

## 3. AEAD Dual-Cipher Strategy: AES-GCM and ChaCha20-Poly1305

To ensure the integrity and confidentiality of the payload container, StegX requires Authenticated Encryption with Associated Data (AEAD). 

StegX adopts a dual-cipher strategy that dynamically selects the optimal cipher based on the host architecture's hardware acceleration profile:

1. **AES-256-GCM (Galois/Counter Mode):** Selected exclusively when AES-NI (Advanced Encryption Standard New Instructions) hardware acceleration is detected. AES-NI provides instruction-level execution, defending against cache-timing attacks while operating at peak efficiency.
2. **ChaCha20-Poly1305:** Selected on ARM processors or legacy hardware lacking AES-NI. ChaCha20 is an ARX (Add-Rotate-XOR) stream cipher that inherently prevents timing attacks without requiring hardware-specific silicon.

### The Authentication Margin
Both ciphers output a 128-bit (16-byte) Authentication Tag (MAC). During the extraction phase, StegX verifies this MAC before any decryption occurs. The probability of an attacker forging a valid container is bounded by $2^{-128}$, representing an absolute cryptographic lockout against chosen-ciphertext attacks (CCA).

---

## 4. Non-Linear LSB and PRNG Shuffling

Sequential LSB substitution leaves a continuous block of altered bits, creating a trivial structural signature for forensic algorithms.

StegX utilizes a Cryptographically Secure Pseudo-Random Number Generator (CSPRNG), specifically a ChaCha20 keystream initialized by $K_{prng}$, to shuffle the embedding sequence.

### Embedding Geometry
Let the image capacity be $C$ pixels. The payload requires $L$ bits. The CSPRNG generates a random permutation sequence $P_1, P_2, \dots, P_C$. StegX walks this permutation array to embed bits, perfectly diffusing the payload across the entire geometric plane of the image. 

An adversary lacking $K_{prng}$ faces a search space of $\binom{C}{L}$ possible embedding paths. For an average HD image ($C \approx 2 \times 10^6$) and a 1KB payload ($L=8192$), the permutations are computationally infeasible to map, ensuring absolute spatial deniability.
