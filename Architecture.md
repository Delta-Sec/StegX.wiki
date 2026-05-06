# 🏗️ Architecture: Pipeline and Cost Function Heuristics

This section mathematically defines the StegX v2.0 pipeline, tracing a payload from its plaintext origin through compression, cryptographic containerization, and ultimately into the Laplacian-filtered matrix of the cover image.

---

## 1. Multiplexed Compression Heuristics

To maximize payload density while minimizing the necessary pixel modification rate ($R_m$), StegX employs an adaptive, multi-codec compression pipeline. 

Before encryption, the raw payload $M$ is passed through several asynchronous compression threads:
1. **Zstandard (zstd):** Uses dictionary matching and Finite State Entropy (FSE).
2. **Brotli:** Uses 2nd-order context modeling and a static dictionary.
3. **Zlib/LZMA:** Fallback classical algorithms.

The engine selects the compressed output $M_c$ such that the output length $L(M_c)$ is globally minimized:
$$ M_{opt} = \arg\min_{c \in C} L(c(M)) $$

This step drastically reduces the amount of bits that need to be hidden, further shrinking the statistical footprint of the steganography.

---

## 2. Adaptive Laplacian Edge-Detection

In natural imagery, embedding data into uniform, low-frequency regions (such as a clear sky) introduces catastrophic statistical anomalies. StegX utilizes **Laplacian Convolution** to calculate the 2nd-order spatial derivative of the image, assigning an embedding "Cost Map" to every pixel.

### Convolution Mathematics
The image $I$ is convolved with a discrete Laplacian kernel $K$:

$$
K = \begin{bmatrix} 
0 & 1 & 0 \\
1 & -4 & 1 \\
0 & 1 & 0 
\end{bmatrix}
$$

The convolution $L(x,y) = I * K$ highlights regions of rapid intensity change (edges, texture, noise). 

StegX calculates the absolute variance for each block of pixels. If the variance falls below a critical threshold $\theta$, the pixel is mapped as "High Cost" and mathematically excluded from the embedding candidate pool. 
Conversely, pixels with high variance (chaotic textures like tree leaves or sensor noise) are marked as "Low Cost" and prioritized.

By strictly limiting the CSPRNG embedding path to Low Cost regions, the injected entropy perfectly correlates with the naturally occurring high-frequency noise of the camera sensor.

---

## 3. Binary Container Structure

Once the optimal compression $M_{opt}$ is selected, the data is encapsulated in a rigid binary container to ensure forward-compatibility and strict integrity verification.

```text
+-----------------------+------------------------------------------------+
| Segment               | Technical Definition                           |
+-----------------------+------------------------------------------------+
| Magic Sentinel (4B)   | HKDF-Derived 32-bit signature to prevent       |
|                       | accidental decoding of non-StegX images.       |
| Version (1B)          | Protocol version (0x02 for v2.0).              |
| Flags (1B)            | Bitmask defining the compression codec used    |
|                       | and the presence of Shamir Split headers.      |
| Length (4B)           | Unsigned 32-bit integer (Max Payload: 4GB).    |
| Ciphertext (var)      | AEAD encrypted payload (AES-GCM / ChaCha20).   |
| HMAC Tag (16B)        | 128-bit authentication tag validating the      |
|                       | entire container geometry against forgery.     |
+-----------------------+------------------------------------------------+
```

### Decoupling and Extraction
During the decoding phase, StegX uses the user-provided password to regenerate the HKDF PRNG sequence. It traces the sequence through the Laplacian Cost Map to sequentially extract LSBs until it recovers the Magic Sentinel.

Once the sentinel is hit, StegX reads exactly `6 bytes` (Version, Flags, Length) to determine the size of the ciphertext. It extracts exactly that amount of bits, decrypts the ciphertext, and validates the 16-byte HMAC. If the HMAC mathematically aligns with the derived MAC Key, the payload is verified as 100% authentic and decompressed back to plaintext.
