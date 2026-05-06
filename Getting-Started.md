# 🚀 Getting Started with StegX

This guide covers the basics of installing and using StegX to securely conceal and extract files within images.

## 1. Installation

You can install StegX through several different package managers:

### Using pip (Recommended)
Requires Python 3.8 or higher.
```bash
pip install stegx-cli
```
To include optional multi-codec compression (`brotli`, `zstandard`) and password strength checking:
```bash
pip install stegx-cli[compression,strength]
```

### Using Arch Linux (AUR)
```bash
yay -S stegx
```

### Using Docker
```bash
docker pull ayhamasfoor/stegx:latest
```

---

## 2. Checking Image Capacity

Before hiding a file, you can check how much data a specific image can hold securely. StegX's Laplacian Edge-Detection means that highly textured images can hold more data than smooth/flat images.

```bash
stegx info cover_image.png
```

This will output the image dimensions, texture density, and the maximum safe payload capacity (e.g., `Capacity: 450.5 KB`).

---

## 3. Hiding Data (Encoding)

To hide a secret file inside a cover image:

```bash
stegx encode -i cover_image.png -f secret_document.pdf -o stego_output.png
```
You will be prompted to enter a strong password interactively. 

### Supplying Passwords in Automation
For scripts or automated environments, you can pass the password securely via standard input:
```bash
echo "MySuperSecretPassword" | stegx encode -i cover.png -f secret.txt -o out.png --password-stdin
```
*Note: Do NOT pass passwords as plain command-line arguments to avoid leaking them to your bash history.*

---

## 4. Extracting Data (Decoding)

To retrieve your secret file from a steganographic image:

```bash
stegx decode -i stego_output.png -o extracted_document.pdf
```
You will be prompted to enter the same password used during encoding. If the password is correct, StegX will decrypt, decompress, and verify the internal HMAC to ensure the data has not been tampered with.

If you don't specify the output file name (`-o`), StegX will automatically use the original filename of the embedded secret!

---

## Next Steps
Now that you know the basics, check out the [Advanced Features](Advanced-Features) page to learn about Shamir Secret Sharing, Extreme Mode, and Hardware 2FA!
