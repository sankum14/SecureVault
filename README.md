# SecureVault

**Applied Cryptography · RSA Optimization · Enterprise Data Security**

SecureVault is an experimental cryptographic system built to explore the mathematics, computational performance, and security properties of public-key encryption.

The project investigates a fundamental engineering problem: **how to make cryptographic operations computationally efficient without changing their mathematical correctness.**

## Architecture

SecureVault implements a hybrid encryption architecture using:

- **RSA-OAEP (SHA-256)** for secure key transport.
- **AES-256-GCM** for authenticated data encryption.
- **Chinese Remainder Theorem (CRT)** for RSA private-operation optimization.

## Mathematical Foundations

The core RSA operations were independently implemented and verified using:

- Extended Euclidean Algorithm
- Modular multiplicative inverse
- Euler's totient function
- Carmichael's function
- Binary modular exponentiation
- Chinese Remainder Theorem

## Performance Benchmark

Experiments were conducted across three RSA key sizes, comparing standard modular exponentiation against CRT-optimized computation.

| Key Size | Standard RSA | CRT RSA | Speedup |
|---|---:|---:|---:|
| RSA-2048 | 24.089 ms | 6.894 ms | **3.49×** |
| RSA-3072 | 74.204 ms | 20.655 ms | **3.59×** |
| RSA-4096 | 170.555 ms | 47.710 ms | **3.57×** |

### Key Findings

- **3.55×** average computational speedup.
- **71.86%** average reduction in private-operation latency.
- Equivalent mathematical outputs across the tested implementations.
- Consistent optimization gains across all three RSA key sizes.

## Security Validation

| Experiment | Result |
|---|---|
| Unauthorized decryption rejection | PASS |
| Ciphertext tampering detection | PASS |
| Randomized RSA-OAEP encryption | PASS |

## Technical Stack

Python · Cryptography · NumPy · Pandas · Matplotlib

## Execution

Open the project notebook in Google Colab or Jupyter Notebook and execute the cells sequentially.

## Research Scope

SecureVault is an educational cryptographic research prototype, not a production security library. Performance improvements are measured against standard Python modular exponentiation. CRT is an established optimization; this project independently implements and empirically evaluates its effectiveness.

---

**Sanjith Kumar Santhosh**

Master's in Engineering Management, Purdue University

Exploring the intersection of artificial intelligence, enterprise systems, and computational engineering.
