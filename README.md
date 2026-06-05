# KEAS — Kyber-Enhanced Adaptive Steganography

> This is a novel post-quantum secure text-in-image steganography framework combining Kyber-768 key encapsulation with AES-256 encryption, and uses filter based image texture analysis to guide adaptive payload embedding using the LSB (Least Significant Bit) embedding technique.

**Published at COMSIA 2025** | Post-Quantum Cryptography | Steganography | Computer Vision

---

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Key Features](#key-features)
- [Results](#results)
- [Installation](#installation)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Dependencies](#dependencies)
- [Citation](#citation)
- [License](#license)

---

## Overview

KEAS is a secure communication framework that hides encrypted messages inside images with imperceptible quality loss. It addresses two critical limitations of traditional LSB steganography: lack of encryption and uniform embedding regardless of image texture.

The system operates in three stages:
1. **Cryptographic Layer** — Kyber-768 key exchange + AES-256 message encryption
2. **Adaptive Embedding** — Texture-aware LSB steganography guided by Sobel + Canny filter analysis
3. **Extraction & Decryption** — Deterministic reversal using the same Kyber public key hash

KEAS achieves **100% extraction accuracy** on 10,000 images with a mean PSNR of **75.50 dB** — well above the 42 dB imperceptibility threshold — while being approximately **58% faster** than standard LSB methods.

---

## Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                     KEAS PIPELINE                                │
├──────────────────┬──────────────────────┬────────────────────────┤
│  STAGE 1         │  STAGE 2             │  STAGE 3               │
│  Cryptographic   │  Adaptive Embedding  │  Extraction &          │
│  Layer           │                      │  Decryption            │
│                  │                      │                        │
│  Kyber-1024      │  Cover Image         │  Recreate Texture Map  │
│  Key Exchange    │  Texture Analysis    │  (Sobel + Canny)       │
│       ↓          │  (Sobel + Canny)     │         ↓              │
│  Shared Secret   │       ↓              │  Recreate Embedding    │
│       ↓          │  Texture Map T(x,y)  │  Params from Kyber Key │
│  AES-256         │       ↓              │         ↓              │
│  Encryption      │  Kyber-Derived       │  Extract LSBs          │
│       ↓          │  Embedding Params    │         ↓              │
│  Ciphertext      │       ↓              │  AES-256               │
│                  │  Adaptive LSB        │  Decryption            │
│                  │  (1–3 bpp)           │         ↓              │
│                  │       ↓              │  Recovered Message     │
│                  │  Stego Image         │                        │
└──────────────────┴──────────────────────┴────────────────────────┘
```

### Texture Map Generation

The texture map T(x, y) is computed as a weighted combination of Sobel gradient magnitude and Canny edge response:

```
T(x, y) = α · G_sobel(x, y) + β · E_canny(x, y)
```

Normalized to [0, 1], this map drives adaptive bit allocation:

| Texture Region | Threshold | Embedding Capacity |
|---|---|---|
| Low (smooth) | T < 0.3 | 1 bit per pixel |
| Medium | 0.3 ≤ T ≤ 0.6 | 2 bits per pixel |
| High (complex) | T > 0.6 | 3 bits per pixel |

---

## Key Features

- **Post-quantum security** via Kyber-1024 (NIST PQC standard) — resistant to quantum attacks
- **AES-256 encryption** ensures message confidentiality even if steganography is detected
- **Kyber key-derived embedding** — pixel traversal order and bit positions are pseudo-randomly seeded from the Kyber public key hash, making embedding pattern unpredictable
- **Texture-adaptive capacity** — high-texture regions absorb more bits without perceptual distortion
- **100% extraction fidelity** — deterministic reconstruction on the receiver's end
- **Computationally efficient** — mean processing time of 0.29 seconds/image; linear scaling

---

## Results

All metrics evaluated on 10,000 images from the dataset.

### Imperceptibility

| Metric | KEAS | Standard LSB | LSB + AES |
|---|---|---|---|
| **PSNR (dB)** | 73.87–76.60 | 78.21–78.72 | 76.48–76.93 |
| **SSIM** | 1.0000 ± 0.0000 | 1.0000 ± 0.0000 | 1.0000 ± 0.0000 |

> All methods far exceed the 42 dB imperceptibility threshold. The ~3 dB difference in PSNR for KEAS is a direct consequence of higher payload in textured regions and is considered negligible.

### Embedding Capacity

| Metric | Value |
|---|---|
| Mean BPP | 1.08 bpp |
| Average payload capacity | ~34.5 KB |
| Extraction accuracy | **100%** on 10,000 images |

### Processing Time

| Method | Total Time (ms) | Variance |
|---|---|---|
| **KEAS** | **125.82 ± 43.50** | Lowest |
| Standard LSB | 301.49 ± 136.26 | High |
| LSB + AES | 298.87 ± 126.95 | High |

KEAS is approximately **58% faster** than both baselines, with the lowest variance and a maximum observed time of 309.59 ms (vs. 1027.59 ms for Standard LSB).

---

## Installation

### Prerequisites

- Python 3.8+
- `liboqs` (Open Quantum Safe library)
- CUDA-capable GPU (optional, for faster processing)

### Clone and Install

```bash
git clone https://github.com/<your-username>/KEAS.git
cd KEAS
pip install -r requirements.txt
```

### Install `liboqs-python`

```bash
pip install liboqs-python
```

> For platform-specific `liboqs` build instructions, refer to the [Open Quantum Safe documentation](https://openquantumsafe.org/).

---

## Usage

### Embedding a Message

```python
from keas import KEAS

keas = KEAS()

# Generate Kyber key pair (receiver shares public key)
public_key, private_key = keas.generate_keypair()

# Embed message into cover image
stego_image = keas.embed(
    cover_image_path="cover.png",
    message="Your secret message here",
    receiver_public_key=public_key,
    output_path="stego.png"
)
```

### Extracting a Message

```python
# Extract and decrypt message from stego image
message = keas.extract(
    stego_image_path="stego.png",
    receiver_public_key=public_key,
    receiver_private_key=private_key
)

print(message)  # "Your secret message here"
```

### Running the Full Pipeline

```bash
python main.py \
  --mode embed \
  --cover cover.png \
  --message "Hello, World!" \
  --output stego.png

python main.py \
  --mode extract \
  --stego stego.png \
  --output extracted.txt
```

---

## Project Structure

```
KEAS/
├── keas/
│   ├── __init__.py
│   ├── crypto/
│   │   ├── kyber.py          # Kyber-1024 key generation and encapsulation
│   │   └── aes.py            # AES-256 encryption/decryption
│   ├── stego/
│   │   ├── texture.py        # Sobel + Canny texture map generation
│   │   ├── embedding.py      # Adaptive LSB embedding
│   │   └── extraction.py     # LSB extraction and reconstruction
│   └── pipeline.py           # End-to-end KEAS pipeline
├── experiments/
│   ├── evaluate.py           # Metrics: PSNR, SSIM, BPP, timing
│   └── compare_baselines.py  # Comparison vs Standard LSB and LSB+AES
├── data/
│   └── README.md             # Dataset setup instructions
├── results/
│   └── figures/              # Performance plots (PSNR, SSIM, BPP, etc.)
├── main.py
├── requirements.txt
└── README.md
```

---

## Dependencies

```
numpy
opencv-python
Pillow
pycryptodome        # AES-256
liboqs-python       # Kyber-1024
scipy
matplotlib
tqdm
```

Install all at once:
```bash
pip install -r requirements.txt
```

---

## Citation

If you use KEAS in your research, please cite:

```bibtex
@inproceedings{keas2025,
  title     = {KEAS: Kyber-Enhanced Adaptive Steganography},
  author    = {Vaishnavi Saxena, Udetta Jain, Priya Gulati},
  booktitle = {Proceedings of COMSIA 2025},
  year      = {2025}
}
```

---

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.

---

## Acknowledgements

- [Open Quantum Safe (liboqs)](https://openquantumsafe.org/) for the Kyber-1024 implementation
- COMSIA 2025 reviewers for their feedback
