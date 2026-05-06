# 🏗️ Architecture & Payload Container

This page details the internal data pipeline of StegX v2.0, from the moment a file is provided to the moment it is embedded into the Least Significant Bits of the cover image.

## The StegX Pipeline

When you run the `encode` command, the data passes through several distinct layers before touching the image:

1. **Multiplexed Compression Layer**
   StegX attempts to compress the secret file to maximize the available capacity of the cover image. It dynamically tests multiple compression codecs (`zstd`, `brotli`, `lzma`, `zlib`) and selects the one that provides the smallest output.

2. **Containerization Layer**
   The compressed data is packed into a proprietary StegX v2 Binary Container. This container includes:
   - **Magic Sentinel:** A deterministic but password-derived 4-byte header identifying the presence of a StegX payload.
   - **Version Byte:** Ensures forward compatibility.
   - **Flags:** Bitmask indicating compression type, split-shares, etc.
   - **Length:** The exact size of the payload.
   - **Payload:** The actual secret data.

3. **Encryption Layer**
   The entire binary container is encrypted using AEAD (AES-256-GCM or ChaCha20-Poly1305). A 16-byte MAC (Message Authentication Code) is appended to the end of the ciphertext.

4. **Laplacian Edge-Detection Layer**
   StegX analyzes the cover image using a Laplacian convolution matrix. It generates a "Cost Map" that assigns a high cost to modifying flat, smooth areas (like a clear blue sky) and a low cost to chaotic, highly-textured areas (like a forest canopy or static noise).

5. **Embedding Layer (Non-Linear PRNG)**
   Using the CSPRNG seeded by the user's password, StegX selects pixels at random. It checks the Cost Map; if the pixel is in a low-cost (textured) area, StegX embeds the ciphertext bits using either standard LSB Replacement or F5 Matrix Embedding (if `--extreme` is used).

---

## The Binary Container Structure

```text
+-----------------------+
| Magic Sentinel (4B)   | -> Derived via HKDF(Password)
+-----------------------+
| Version (1B)          | -> 0x02 for StegX v2
+-----------------------+
| Flags (1B)            | -> Compression type, YubiKey flag, etc.
+-----------------------+
| Payload Length (4B)   | -> 32-bit unsigned integer
+-----------------------+
| CIPHERTEXT            | -> AEAD Encrypted Data
| ...                   |
+-----------------------+
| HMAC / Auth Tag (16B) | -> Ensures integrity of the container
+-----------------------+
```

During decoding, StegX extracts the LSBs using the same PRNG sequence, searches for the Sentinel, reads the Length, and decrypts the Ciphertext. If the HMAC fails verification, StegX will instantly abort and report that the password is wrong or the image was tampered with.
