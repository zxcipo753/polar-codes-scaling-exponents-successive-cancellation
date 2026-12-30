# Scaling Exponents of Binary Polar Codes under Successive Cancellation

Qian Peng and Peiwei Wu

Correspondence goes to Qian Peng ([qianpeng@student.unimelb.edu.au](mailto:qianpeng@student.unimelb.edu.au)).

First released December 28, 2026 · [Archived release](https://doi.org/10.5281/zenodo.25698135) · [All releases](https://doi.org/10.5281/zenodo.25698134)

**The revised text is in [main.tex](main.tex).** The enclosed [PDF](main.pdf) is the original release. It predates the stronger bounds below. The original verifier is available with the archived release.

## Results in the revised source

Fix an invertible ordered binary matrix of order $\ell$ and repeat it at every node. At depth $n$ put $N=\ell^n$. For an error target $0<e<1$, $\mu_e$ is the infimum of $u>0$ for which the optimized rate gap is eventually $O(N^{-1/u})$ under ordinary successive cancellation. The channel is binary-input, memoryless and output-symmetric with capacity strictly between zero and one. Information sets may depend on the channel.

* For Arıkan’s transform, $3.62674275<\mu_e<4.23947$ on every such channel. On the binary erasure channel, $3.62674275<\mu_e<3.62674322$.
* With depth tending to infinity first, the minimax exponent for order $\ell$ satisfies

$$
\inf_A \sup_W \mu_e(A,W)
= \frac{\ln\ell}{\frac12\ln\ell-\ln G} + O(\ell^{-1/4}\sqrt{\ln\ell}),
\qquad G=\int_{\mathbb R}\sqrt{\Phi(t)(1-\Phi(t))}\,dt .
$$

Here $\Phi$ is the standard normal distribution function. One matrix per order works for all channels. The first correction to two is $4\ln G/\ln\ell$. The same estimates apply at each fixed channel, in the limit $e\downarrow0$, and with a bound on the sum of genie-aided bit errors.

## What changed since the first release

The original source gives the block-error converse for sufficiently small targets. The revision covers every fixed target via a self-contained use of the observation-hiding argument of [Eriksson](https://airr.science/papers/ARR-2026-5MGBFNVDP88DF9XY/versions/v1/). A finer one-dimensional mesh and tighter comparisons on the same two-moment table improve the binary bounds. A quantitative estimate for the sum of the child varentropy excesses gives the large-order remainder above. The Gaussian integral also occurs in [Pfister and Urbanke](https://doi.org/10.1109/TIT.2019.2915595) for large-alphabet erasure channels.

## Reproduction

Run from this directory with Python 3.8 or later and the standard library. Keep assertions enabled.

```bash
shasum -a 256 -c SHA256SUMS.txt
OMP_NUM_THREADS=1 python3 -IB -W error verify.py
```

The proof of the binary bounds uses `entropy_and_erasure_checks` and `arikan_upper`, including the compressed integer table in [verify.py](verify.py). The routine `scalar_obstruction` proves a limitation of one-step potentials depending only on the Bhattacharyya parameter. Two exact binary symmetric channel examples in `fixed_height_tests` limit the improvement possible with the same heights. The enumeration in `finite_checks` is a diagnostic for dimensions through four. The large-kernel theorem has an analytic proof.

The source includes the bibliography and requires no external figures or certificate downloads. The checksums cover the other six files, including the first-release PDF and the hidden Zenodo metadata.
