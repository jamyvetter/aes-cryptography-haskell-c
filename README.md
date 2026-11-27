# AES Cryptosystem – Implementations in Haskell & C

> **Complete AES-128/192/256 (NIST FIPS PUB 197) cryptosystem modeled from abstract algebraic structures in Haskell, paired with an experimental C engine featuring ECB/CBC block modes, Shannon entropy analysis, and Valgrind/GCC x86 performance optimization.**

---

## 📌 Context & Authors

- **Institution**: Grenoble INP – Esisar
- **Course**: PX222 Maths/Info (March – June 2026)
- **Authors**: [Jamyson Vetter](https://github.com/jamyvetter) & [Siméon Studer](https://github.com/hiiiiiiiiiboux)
- **Technical Report (PDF, 31 pages)**: [*PX222 Maths/Info – Implémentations d’AES en Haskell et en C*](./Projet_AES_Haskell_C.pdf) · [Project Overview on jamyvetter.net](https://jamyvetter.net/projects/aes-cryptography/)

---

## 🏛️ Architecture Overview

The project designs, validates, and profiles a complete encryption and decryption chain compliant with NIST FIPS 197 across two complementary paradigms:

### 1. Haskell Engine (Four-Layer Algebraic Modeling)

Structured into four strictly hierarchical, acyclic abstraction layers:

1. **Algebraic Foundations (`Anneau.hs`, `Z2.hs`, `Z3.hs`)**: Polymorphic typeclasses `Anneau` (with explicit algebraic subtraction `sub`) and `Corps` (`inv`). Instantiates prime fields $\mathbb{Z}/2\mathbb{Z}$ and $\mathbb{Z}/3\mathbb{Z}$ to validate characteristic-independent genericity.
2. **Generic Polynomial Arithmetic (`Polynome.hs`)**: Polynomial ring $K[X]$ (`Polynome a`) with canonical trailing-zero normalization (`nettoyer`), structural equality (`Eq`), discrete convolution, and generic Euclidean division (`de_pol`).
3. **Galois Field $\text{GF}(2^8)$ & Extended Euclid (`GF28.hs`, `Euclide.hs`)**: Constructs $\text{GF}(2^8) \simeq (\mathbb{Z}/2\mathbb{Z})[x]/(m(x))$ modulo $m(x) = x^8 + x^4 + x^3 + x + 1$, decoupled from `Euclide.hs` to prevent cyclic module imports. Implements tail-recursive Extended Euclid (`euclide`) and modular inversion with monic Bézout GCD normalization (`inv_p`).
4. **AES Engine & C Interoperability (`AES.hs`, `SBox.hs`, `Main.hs`)**:
   - Models 32-bit state columns in the non-integral quotient ring $\text{GF}(2^8)[X]/(X^4+1)$ (`GF28X`), expressing `mixColumns` and `invMixColumns` as single modular polynomial multiplications.
   - Computes `subBytes` and `invSubBytes` dynamically by composing $\text{GF}(2^8)$ inversion with affine polynomial multiplications in $\mathbb{F}_2[X]/(X^8+1)$ (alongside a static lookup alternative in `SBox.hs`).
   - Supports **AES-128** (10 rounds, 44 words), **AES-192** (12 rounds, 52 words), and **AES-256** (14 rounds, 60 words), plus automated 1D/2D C array code generation (`export_key`, `export_state`).

### 2. Experimental C Engine, Block Modes & Profiling (`AES_en_c/`)

- **Direct & Equivalent Inverse Ciphers (`AES.c`)**: Contiguous-memory C implementation using $\mathcal{O}(1)$ `sbox[256]`/`inv_sbox[256]` tables and `xtime()`, implementing both direct `InvCipher` and `EqInvCipher` (*Equivalent Inverse Cipher*, FIPS 197 §5.3.5, with transposed `InvMixColumns_eq` key schedule).
- **ECB & CBC Modes with PKCS#7 Padding (`ECB.c`, `CBC.c`, `bmp.c`)**: Encrypts arbitrary-length payloads with strict PKCS#7 padding integrity checks and preserves BMP headers to encrypt `Tux.bmp` (~890.7 KB) pixel arrays.
- **Shannon Entropy Analysis (`entropie.c`)**: Empirical first-order Shannon entropy increases from **$3.939$ bits/byte** ($3.938782$, raw `Tux.bmp`) to **$6.995$ bits/byte** ($6.994900$, ECB — silhouette remains visible) and **$7.9998$ bits/byte** ($7.999785$, CBC — full inter-block diffusion).
- **Valgrind/KCachegrind Profiling & GCC Optimization**:
  - Call-graph profiling (`Callgrind` / `KCachegrind`) identified $>213\text{M}$ redundant `xtime()` calls in `InvMixColumns` and costly per-block `KeyExpansion` recomputation.
  - Factorizing powers ($x \cdot s_i, x^2 \cdot s_i, x^3 \cdot s_i$) reduced `InvMixColumns` to 12 `xtime()` calls per column (**6×** reduction to $35.5\text{M}$ calls, **3.52×** decryption speedup).
  - Compiler optimization analysis across `GCC -O0` to `-O3` via `objdump -M intel -dS` (register allocation, inlining, $Nb=4$ loop unrolling, auto-vectorization) reached **25.85 MB/s** encryption ($0.036\text{ s}$) and **23.66 MB/s** decryption ($0.039\text{ s}$, **5.4×** speedup over `-O0`), verified clean under GCC Address/UndefinedBehavior sanitizers.

---

## 🧪 Verification & NIST FIPS 197 Test Suites

### Haskell GHCi Test Benches

- `tests_anneaux.ghci`: Ring/field laws on $\mathbb{Z}/2\mathbb{Z}$, polynomial convolution, Euclidean division, and $\text{GF}(2^8)$ multiplication.
- `tests_corps_quelconque.ghci`: Characteristic-independent genericity over $\mathbb{F}_2[X]$ and $\mathbb{F}_3[X]$ and formal Bézout identity verification (`A*U + B*V == pgcd`).
- `tests_fonctions_AES.ghci`: Unit tests for hexadecimal/matrix bijections, `rotWord`, `subWord`, `keyExpansion` lengths (44, 52, 60 words), and round transformations.
- `tests_chiffrement.ghci`: Full NIST FIPS 197 Appendices A, B (intermediate round states), and C (AES-128/192/256 + Round-Trip inversion).
- `tests_complets.ghci`: Global regression entrypoint running all four suites sequentially.

### C Unit Tests

- `AES_en_c/test_aes.c`, `test_ecb.c`, `test_cbc.c`: Validates NIST vectors across 128/192/256-bit keys and tests ECB/CBC + PKCS#7 padding on aligned (32 B) and unaligned (20 B, 43 B) payloads.

---

## 🚀 Quick Start

### Haskell (Complete NIST & Algebra Regression Suite)

```bash
ghci -ghci-script tests_complets.ghci
```

### C Engine (Tests, Tux BMP Encryption & Entropy)

```bash
cd AES_en_c
make
./test_aes && ./test_ecb && ./test_cbc
./chiffrement_tux_ecb pictures/Tux.bmp
./chiffrement_tux_cbc pictures/Tux.bmp
./entropie pictures/Tux.bmp
```

---

## 📄 Technical Report & Project Log

- **[Projet_AES_Haskell_C.pdf](./Projet_AES_Haskell_C.pdf)**: Complete 31-page LaTeX technical specification, mathematical proofs, KCachegrind call graphs, and x86 assembly benchmarks (also hosted at [jamyvetter.net/docs/Projet_AES_Haskell_C.pdf](https://jamyvetter.net/docs/Projet_AES_Haskell_C.pdf)).
- **[CDB.md](./CDB.md)**: Chronological engineering logbook across all Haskell and C development milestones.
