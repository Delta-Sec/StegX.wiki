# 🧪 Test Cases and Validation

StegX maintains a rigorous, continuous integration testing suite to ensure that every update remains mathematically secure and functionally robust.

## 1. Running the Automated Test Suite

If you are a developer or security researcher who has cloned the repository, you can run the entire test suite locally using `pytest`.

```bash
pip install -r requirements/dev.txt
python -m pytest tests/unit tests/integration tests/security tests/system -v
```

The test suite covers:
- **Unit Tests:** Ensuring Argon2id, HKDF, and AES-GCM are generating correct byte outputs.
- **Integration Tests:** Verifying the full encode/decode pipeline across different image formats (PNG, BMP, TIFF, WebP).
- **Security Tests:** Brute-force resistance, HMAC corruption detection, and Panic Mode entropy verification.

---

## 2. Statistical Steganalysis Validation

To prove that StegX v2.0 is statistically invisible, we continuously benchmark stego-images against industry-standard forensic tools.

### Chi-Square Analysis
The Chi-Square test looks for Pairs of Values (PoVs) in the Least Significant Bits. A high Chi-Square value indicates the presence of LSB steganography.
- **Steghide Benchmark:** `119,531.0` (Highly Suspicious)
- **StegX Benchmark:** `1,187.78` (Indistinguishable from natural noise)

### Entropy Analysis (Information Density)
Unencrypted images have fluctuating entropy (randomness) across different color channels. Encrypted data has a perfect entropy of `8.0 bits/byte`. Forensic analysts look for regions of an image with suspiciously perfect entropy.
- StegX leverages Matrix Embedding to embed data sparsely, keeping the overall image entropy around `7.75 bits/byte`, which blends naturally with high-texture camera sensor noise.

### Structural Similarity Index (SSIM)
SSIM measures the visual degradation of an image. A score of `1.0` means the image is identical to the original.
- StegX consistently achieves an SSIM of `> 0.9999` on standard HD images, meaning the modifications are strictly imperceptible to the human eye.

---

## 3. Manual Verification with `stegseek`
We encourage users to test StegX against cracking tools.

1. Create a stego image using `steghide` and a simple password (`123456`). Run `stegseek` against it. It will crack in milliseconds.
2. Create a stego image using `stegx` and the *exact same password*. Run `stegseek` or a custom brute-force script. You will observe that the `~112ms` cryptographic delay forces the cracking speed down to <10 passwords per second, rendering dictionary attacks mathematically useless.
