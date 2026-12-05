# Quantum chaos and eigenstate thermalization in the mixed-field Ising chain

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sncklbetl/ising-quantum-chaos/blob/main/quspin_eth.ipynb)

An exact-diagonalization study of quantum chaos in a spin-1/2 Ising chain with transverse and longitudinal fields, using [QuSpin](https://quspin.github.io/QuSpin/). The notebook resolves the lattice symmetries, computes level-spacing statistics and eigenstate participation entropies, and compares both with random-matrix (GOE) predictions.

*Betül Sancaklı, Physics & Mathematics, Boğaziçi University. Work in progress.*

## Model

$$
H = J\sum_{j=1}^{L} \sigma^z_j \sigma^z_{j+1} + h_x \sum_{j=1}^{L} \sigma^x_j + h_z \sum_{j=1}^{L} \sigma^z_j, \qquad \sigma_{L+1} \equiv \sigma_1
$$

- For $h_z = 0$ this is the transverse-field Ising model, which is integrable: a Jordan–Wigner transformation maps it to free fermions.
- A nonzero longitudinal field $h_z$ breaks integrability.
- Parameters: $L = 15$, $J = 1$, $h_x = 0.9045$, $h_z = 0.8090$, a parameter point commonly used in the literature as strongly chaotic [3].

## Method

**Symmetry resolution.** Levels from different symmetry sectors do not repel each other, so level statistics are only meaningful within a single sector. With periodic boundary conditions the Hamiltonian conserves momentum $k = 2\pi m / L$. The sectors $k$ and $-k$ have identical spectra, so only $m = 0, 1, \dots, 7$ are diagonalized. For odd $L$, reflection (parity) commutes with momentum only at $k = 0$, so that sector is further split into $p = \pm 1$. This gives 9 sectors in total. Spin-inversion symmetry is not used, because $h_z \neq 0$ breaks it.

**Level-spacing ratio.** For the sorted energies $E_n$ of a sector, with spacings $\delta_n = E_{n+1} - E_n$,

$$
\tilde r_n = \frac{\min(\delta_n, \delta_{n+1})}{\max(\delta_n, \delta_{n+1})} \in [0, 1].
$$

Unlike the spacing distribution itself, this ratio needs no spectral unfolding [1]. Only the middle half of each sector's spectrum is used, to avoid the spectral edges, and the ratios from all sectors are combined. Reference values of the mean:

| | $\langle \tilde r \rangle$ |
|---|---|
| Poisson (integrable) | $2\ln 2 - 1 \approx 0.386$ |
| GOE, large matrices | $\approx 0.531$ |
| GOE, Wigner-like surmise | $4 - 2\sqrt{3} \approx 0.536$ |

**Eigenstate delocalization.** For each eigenstate $|n\rangle$, with weights $p_i = |\langle i | n \rangle|^2$ in the symmetry-adapted $\sigma^z$ basis of a sector of dimension $\mathcal{D}$:

- Shannon (information) entropy: $S^{\rm inf} = -\sum_i p_i \ln p_i$. For GOE random vectors, $S^{\rm inf} \approx \ln(0.48\,\mathcal{D})$.
- Participation ratio: $\xi = 1 / \sum_i p_i^2$. For GOE random vectors, $\xi \approx \mathcal{D}/3$.
- Structural entropy: $S^{\rm str} = S^{\rm inf} - \ln \xi$. For GOE random vectors, $S^{\rm str} \approx \ln 1.44 \approx 0.365$.

## Results

### Level statistics

![Distribution of level-spacing ratios compared with the GOE and Poisson predictions](figures/r_distribution.png)

The mean ratio is $\langle \tilde r \rangle = 0.5308$, in agreement with the GOE value and far from the Poisson value. The histogram follows the GOE curve, including the suppression at $\tilde r \to 0$ that signals level repulsion.

### Eigenstate entropies

![Normalized Shannon entropy of eigenstates versus energy](figures/shannon_entropy.png)

In the middle of the spectrum ($E \approx 0$), $S^{\rm inf} / \ln(0.48\,\mathcal{D})$ approaches 1: these eigenstates are as delocalized as random GOE vectors. Toward the edges of the spectrum the entropy decreases, as expected for low- and high-energy states.

![Structural entropy of eigenstates versus energy](figures/structural_entropy.png)

The structural entropy approaches the GOE value $\ln 1.44$ in the same energy window.

## Next steps

- **Integrable baseline:** repeat the analysis at $h_z = 0$, additionally resolving spin-inversion symmetry, and check for Poisson statistics.
- **Direct test of ETH:** compute eigenstate expectation values of local observables (e.g. $\sigma^z_j$) as functions of energy, and check that their eigenstate-to-eigenstate fluctuations decrease with $L$ [2].
- **Finite-size scaling:** repeat for several system sizes, and scan $h_z$ to follow the crossover from Poisson to GOE statistics.

## Running the notebook

Click the **Open in Colab** badge above and run all cells, or run it locally:

```bash
pip install quspin numpy scipy matplotlib
jupyter notebook quspin_eth.ipynb
```

## Repository contents

```
quspin_eth.ipynb    # main notebook
figures/            # plots shown in this README
```

## References

1. Y. Y. Atas, E. Bogomolny, O. Giraud, G. Roux, *Distribution of the ratio of consecutive level spacings in random matrix ensembles*, Phys. Rev. Lett. **110**, 084101 (2013).
2. L. D'Alessio, Y. Kafri, A. Polkovnikov, M. Rigol, *From quantum chaos and eigenstate thermalization to statistical mechanics and thermodynamics*, Adv. Phys. **65**, 239 (2016).
3. H. Kim, D. A. Huse, *Ballistic spreading of entanglement in a diffusive nonintegrable system*, Phys. Rev. Lett. **111**, 127205 (2013).
4. P. Weinberg, M. Bukov, *QuSpin: a Python package for dynamics and exact diagonalisation of quantum many body systems*, SciPost Phys. **2**, 003 (2017).
