# Scaling Exponents of Binary Polar Codes under Successive Cancellation

Authors: Qian Peng, Peiwei Wu

Corresponding author: Qian Peng (`qianpeng@student.unimelb.edu.au`)

## Overview

This repository contains the manuscript (`main.tex`, `main.pdf`) and exact integer verification script (`verify.py`) establishing two results on the finite-length scaling exponent $\mu_0$ of fixed-kernel binary polar codes under ordinary successive cancellation (SC) decoding across all nontrivial binary-input memoryless output-symmetric (BMS) channels:

1. **Arıkan's $2 \times 2$ kernel**: $3.62674 < d_2(0.82603241) \le \mu_0(A, W) \le d_2(0.84918) < 4.24$ uniformly for every nontrivial BMS channel $W$, and $3.62674 < \mu_0(A, \mathrm{BEC}) < 3.62675$ on the binary erasure channel, certified via exact integer bounds for an entropy comparison and a two-moment posterior potential.
2. **Large binary kernels of order $\ell$**: Exact second-order minimax scaling expansion
   $$\inf_{A \in \mathrm{GL}_\ell(\mathbb{F}_2)} \sup_{W \in \mathcal{W}} \mu_0(A, W) = 2 + \frac{4 \ln G}{\ln \ell} + o\!\left(\frac{1}{\ln \ell}\right),$$
   where $G = \int_{\mathbb{R}} \sqrt{\Phi(t)(1 - \Phi(t))}\,dt$, proved via binomial majorization for the converse and a single channel-independent flag of binary subspaces for achievability.

## Files

- `main.tex`, `main.pdf`: Full manuscript.
- `verify.py`: Standalone exact integer verification script for the one-dimensional entropy bounds, the two-moment 4096-row BMS contraction certificate, and dimension-$\le 4$ binary flag diagnostics.
- `CITATION.cff`, `SHA256SUMS.txt`: Citation metadata and file checksums.

## Running Verification

```bash
OMP_NUM_THREADS=1 python3 -IB -W error verify.py
```
