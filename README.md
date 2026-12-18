# Sewing a Loschmidt echo - a statevector patchwork simulation

**Zoë Holmes, EPFL**

This repository holds the note *Sewing a Loschmidt echo - a statevector patchwork simulation* and the data behind it. The note estimates the operator Loschmidt echo of the 56-qubit heavy-hex experiment of Barron et al., [arXiv:2607.25998](https://arxiv.org/abs/2607.25998). It simulates a large core patch exactly, simulates overlapping outer patches, and joins them by conditioning the hit-count distributions of the outer probes on the counts of the probes they share with the core.

**Note (latest version):** [`note/patchwork_ole.pdf`](note/patchwork_ole.pdf).

## Quantum Advantage Tracker values

The tracker instance [`operator_loschmidt_echo_56x1488`](https://github.com/quantum-advantage-tracker/quantum-advantage-tracker.github.io/tree/main/data/observable-estimations/circuit-models/operator_loschmidt_echo) is the circuit at L = 6, δ = 0.3 and α = 0.15, which is η/π = 9/40 in the note.

**Submitted value: 0.1692**, from a 28-qubit core and four outer patches of 21, 21, 21 and 25 qubits, all simulated on the EPFL SCITAS Jed cluster. The run would also fit on a laptop: the largest patch needs two 28-qubit double-precision statevectors, about 8 GiB.

As supporting data, the same outer patches with a 24-qubit core give 0.1717. That core ran on a laptop.

The values carry no certified error bars. The note (Section 4 and Appendix B) describes the convergence checks.

## Data

See [`data/README.md`](data/README.md). The data cover all five scattering strengths, the core sizes 17 to 30 at L = 6, the depths L = 2, 3, 6 and 7 with a 24-qubit core, the disconnected-cluster baseline, and the fitted hit-count histograms of every patch. The simulation code is not public.

## Citation

Zoë Holmes, *Sewing a Loschmidt echo - a statevector patchwork simulation*, note (2026), doi:[10.5281/zenodo.25396254](https://doi.org/10.5281/zenodo.25396254).

```bibtex
@misc{holmes2026sewing,
  author       = {Holmes, Zo{\"e}},
  title        = {Sewing a {L}oschmidt echo - a statevector patchwork simulation},
  year         = {2026},
  howpublished = {Note},
  doi          = {10.5281/zenodo.25396254},
  url          = {https://github.com/zoeholmes/patchwork-operator-loschmidt-echo}
}
```
