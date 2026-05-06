# 🛡️ Welcome to the StegX v2.0 Wiki

**StegX** is an enterprise-grade, cryptographically authenticated, and statistically invisible data concealment framework. It represents a paradigm shift in modern digital steganography, moving far beyond legacy algorithms like `steghide` by integrating advanced cryptographic primitives and pioneering steganographic techniques.

This wiki is the central hub for learning how to use StegX, understanding its internal architecture, and validating its security claims.

---

## 📖 Table of Contents

1. **[Getting Started](Getting-Started)**
   * Basic installation and setup.
   * Your first `encode` and `decode` operations.
   * Checking cover capacity using the `info` command.

2. **[Advanced Features](Advanced-Features)**
   * **Shamir Secret Sharing**: Distribute payloads across a quorum of images.
   * **Extreme Mode**: Utilize F5 Matrix Embedding for ultimate statistical invisibility.
   * **Hardware 2FA**: Bind payloads to YubiKey challenge-response tokens.
   * **Panic Mode**: Instantly wipe hidden payloads during emergencies.

3. **[Security and Cryptography](Security-and-Cryptography)**
   * Details on `Argon2id` key derivation, cryptographic delays, and brute-force resistance.
   * The Dual-Cipher encryption strategy (`AES-256-GCM` + `ChaCha20-Poly1305`).
   * How StegX achieves statistical invisibility against tools like `stegseek` and `zsteg`.

4. **[Architecture & Payload Container](Architecture)**
   * How multiplexed compression (zstd/brotli) prepares data.
   * The binary container structure (Headers, Padding, HMACs).
   * Laplacian Edge-Detection filtering.

5. **[Test Cases and Validation](Test-Cases-and-Validation)**
   * How to run the internal pytest suite.
   * Statistical benchmarks: Chi-Square, Entropy, and Structural Similarity Index (SSIM).

---

## 🚀 Quick Installation

StegX 2.0 can be installed via your preferred package manager. For detailed instructions, see the [Getting Started](Getting-Started) page.

**PyPI (Python 3.8+)**
```bash
pip install stegx-cli[compression,strength]
```

**Arch Linux (AUR)**
```bash
yay -S stegx
```

**Docker**
```bash
docker pull ayhamasfoor/stegx:latest
```

**Snap**
```bash
sudo snap install stegx
```
