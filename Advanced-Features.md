# 🛠️ Advanced Features: Mathematical & Cryptographic Deep Dive

StegX v2.0 transitions from heuristic steganography to mathematically provable data concealment and distribution. This section provides the academic foundation for StegX's enterprise features.

---

## 1. Matrix Embedding (F5 Algorithm & Hamming Codes)

Classical Least Significant Bit (LSB) substitution replaces the LSB of a cover pixel with a message bit. This approach inherently yields a modification rate $R_m \approx 0.5$, meaning 50% of the altered pixels are changed, creating massive statistical anomalies.

StegX implements **Matrix Embedding** (inspired by the F5 algorithm) utilizing Hamming Codes $\mathcal{H}(n, k)$ to drastically minimize the modification density. 

### Mathematical Formulation
Let $x$ be a block of $n$ modifiable LSBs from the cover image. We wish to embed $k$ bits of the secret message $m$, where $n = 2^k - 1$. 

We define a parity-check matrix $H$ of dimensions $k \times n$. The syndrome of the block $x$ is calculated as:
$$ s = Hx \pmod 2 $$

To embed the message $m$, we want the new block $y$ to satisfy:
$$ Hy \equiv m \pmod 2 $$

We calculate the difference vector $d = m \oplus s$. If $d = 0$, the block already encodes the message, and zero modifications are required ($y = x$). If $d \neq 0$, $d$ corresponds to a specific column index in $H$. By flipping exactly **one single bit** at that index in $x$, we produce $y$ such that $Hy = m$.

### Academic Impact
For a block of $n=15$ pixels, we can embed $k=4$ bits of data by modifying a maximum of **1 bit**.
The expected modification rate drops from $0.5$ (classical LSB) to:
$$ R_m = \frac{1}{n+1} = \frac{1}{16} = 0.0625 \text{ (or 6.25\%)} $$

By activating Extreme Mode (`--extreme`), StegX leverages this coding theory to render its payload virtually invisible to first-order statistical attacks, ensuring high Information-Theoretic Security at the cost of reduced absolute capacity.

---

## 2. Shamir's Secret Sharing (Quorum Protocol)

To prevent a single point of compromise, StegX implements Shamir's Secret Sharing (SSS) to split a steganographic payload across $N$ images, requiring a threshold $K$ for reconstruction.

### Polynomial Interpolation over Finite Fields
StegX operates over the Galois Field $GF(2^8)$ to ensure byte-aligned operations without data expansion. Let the secret payload byte be $S$. 

During the encoding phase (Splitting), StegX generates a random polynomial of degree $K-1$:
$$ f(x) = S + a_1 x + a_2 x^2 + \dots + a_{K-1} x^{K-1} \pmod P $$
Where $P$ is an irreducible polynomial defining $GF(2^8)$ (commonly $x^8 + x^4 + x^3 + x + 1$), and the coefficients $a_i$ are cryptographically random bytes.

For each share $i$ (where $1 \le i \le N$), the corresponding payload chunk is evaluated as $y_i = f(i)$. Each share $(i, y_i)$ is embedded into a separate cover image.

### Reconstruction Proof
To decode the message, exactly $K$ images must be supplied. Using Lagrange interpolation, StegX reconstructs the polynomial $f(x)$ to recover the constant term $f(0) = S$:
$$ S = \sum_{j=1}^{K} y_j \prod_{\substack{m=1 \\ m \neq j}}^{K} \frac{x_m}{x_m - x_j} $$

**Security Proof:** This scheme is *Information-Theoretically Secure*. An adversary possessing $K-1$ images has absolutely zero mathematical advantage in determining $S$, as any possible secret remains equally probable.

---

## 3. Hardware-Bound 2FA (YubiKey HMAC-SHA1)

StegX bridges the airgap between digital payloads and physical hardware tokens using the HMAC-SHA1 Challenge-Response protocol.

When `--yubikey` is invoked:
1. StegX generates a 64-byte random challenge $C$.
2. The challenge is sent to the physical YubiKey over USB/NFC.
3. The YubiKey computes $R = \text{HMAC-SHA1}(K_y, C)$, where $K_y$ is a hardware-burned secret key that cannot be extracted.
4. The response $R$ is concatenated with the user's master password $P$.

The final Key Derivation Function takes $(P || R)$ as the input material. An attacker who compromises the host machine and keyloggers the password $P$ still cannot decrypt the stego-image, as the hardware response $R$ is mathematically required to satisfy the Argon2id derivation block.

---

## 4. Panic Mode: Entropy Destruction

In adverse operational environments, secure destruction of data is as critical as secure encryption. Panic mode implements a secure overwrite of the steganographic payload while preserving the visual integrity of the cover image.

Instead of zeroes (which are statistically obvious and detectable by `zsteg`), StegX overwrites the LSBs using a `/dev/urandom` seeded CSPRNG stream. This forces the LSB entropy back to $H \approx 8.0$, perfectly matching the noise profile of an encrypted image, thus giving the adversary no mathematical proof that data was destroyed rather than simply being an inert noise field.
