# 🛠️ Advanced Features

StegX v2.0 includes several enterprise-grade features designed for high-stakes operational security, multi-party authorization, and extreme statistical resistance.

---

## 1. Extreme Mode (Matrix Embedding)

By default, StegX uses an adaptive Laplacian Edge-Detection algorithm to hide data in the "noisiest" parts of an image. However, standard LSB matching still modifies ~50% of the bits it touches.

**Extreme Mode (`--extreme`)** activates **F5 Matrix Embedding**. Using Hamming codes, StegX can embed a full byte of data while modifying only a single bit (or fewer) in a block of pixels. This mathematically reduces the total bit alterations to roughly **14%**.

```bash
stegx encode -i cover.png -f secret.zip -o stego.png --extreme
```

*Note: Extreme Mode massively decreases detectability against Chi-Square and Entropy analyses, but it reduces the maximum payload capacity of the cover image. Use this mode for small, highly sensitive payloads like encryption keys or credentials.*

---

## 2. Shamir Secret Sharing (Quorum)

StegX allows you to split a payload across multiple cover images using Shamir's Secret Sharing. This ensures that a single compromised image reveals absolutely nothing. The payload can only be reconstructed if a specific "quorum" (threshold) of images is combined.

### Encoding a Split Payload
```bash
stegx split -i cover1.png cover2.png cover3.png -f secret.txt -o out1.png out2.png out3.png --quorum 2
```
In this example, the secret is split across 3 images, but **any 2** of those images are required to decode it. If an attacker intercepts 1 image, they have 0% of the data.

### Decoding a Split Payload
```bash
stegx merge -i out1.png out3.png -o extracted.txt
```
Provide the minimum required images (2 in this case), enter the master password, and the secret is reconstructed.

---

## 3. Hardware 2FA (YubiKey)

StegX integrates directly with Yubico devices to bind a steganographic payload to a physical hardware token using the HMAC-SHA1 Challenge-Response protocol.

To use this feature, your YubiKey must be configured with a challenge-response slot (usually Slot 2).

```bash
stegx encode -i cover.png -f secret.txt -o stego.png --yubikey
```
During encoding, StegX will challenge the YubiKey. The YubiKey's hardware-generated response is mixed with your master password via HKDF to form the final encryption key. To extract the data, the exact same YubiKey must be physically plugged into the decoding computer.

---

## 4. Panic Mode (Self-Destruct)

In emergency situations, it may be necessary to quickly and irretrievably wipe all steganographic payloads from a directory without raising suspicion by deleting the actual image files.

**Panic Mode** overwrites the Least Significant Bits (LSBs) of all supported image files in a specified directory with cryptographically secure random noise, rendering any hidden data permanently destroyed while leaving the visible images intact.

```bash
stegx panic /path/to/images/
```

*Warning: This action is irreversible. The container headers, ciphertexts, and HMACs will be completely overwritten by `/dev/urandom` equivalents.*
