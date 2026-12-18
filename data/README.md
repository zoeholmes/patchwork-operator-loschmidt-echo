# Data

All values are for the 56-qubit operator Loschmidt echo circuit of Barron et al. (arXiv:2607.25998) at δ = 0.3, so x = cos(2δ) = cos(0.6). Scattering strengths are given as η/π. The tracker instance `operator_loschmidt_echo_56x1488` (α = 0.15) is η/π = 9/40 at L = 6.

| File | Contents |
| --- | --- |
| `tracker_values.csv` | The submitted value (28-qubit core), with where the core and outer patches ran and the summed wall time of their evaluations in seconds. |
| `echo_L6_core_ladder.csv` | The 56-qubit reconstruction at L = 6 for every core size from 17 to 30 qubits and every η (Fig. 3(b, c) of the note). `site_added` is the qubit added at that step. `echo_core_alone` is the echo of the core patch on its own. |
| `echo_depth_scan.csv` | The reconstruction with the 24-qubit core at L = 2, 3, 6 and 7 (Fig. 3(a)). |
| `echo_cut_not_sewn.csv` | The disconnected-cluster baseline of Fig. 1 (purple) and Appendix C. |
| `histograms/L<L>/<piece>_eta<k>.json` | The fitted joint hit-count histograms, one per patch, depth and η (k = 1 to 5 for η/π = 3/40 to 3/8). |

## Histogram files

Each histogram file describes one patch simulation.

- **`P[s][g]`** is the fitted probability of s hits on the probe set `shared` and g hits on the probe set `group`. Qubit labels are those of the tracker's QASM file.
- **`m`** is the patch size in qubits. `cut_edges` lists the two-qubit gates removed at the patch boundary.
- **`S_direct`** is the patch echo evaluated directly, and `S_from_P` is the same echo recomputed from `P`.
- **`fit_residual`** and `sumP` record the quality of the fit.
- **`seed`** is the seed of the single random state used for the trace estimate.
- **`ran_on`** says whether the patch ran on a laptop or on the EPFL cluster. `seconds_summed_evaluations` is the summed wall time of its evaluations.

The core pieces at L = 6 are named as follows.
- `C3` (21 qubits) is the reference core. `C3m17` to `C3m20` (17 to 20 qubits) remove sites from face 5.
- `C3c22` to `C3c29` add one face-7 site at a time.
- `CORE` is the 30-qubit core.

For a core, `shared` is the hub set H and `group` is the face-3 set F.

The outer pieces are `C2`, `C4` and `C6` (21 qubits each), which share H with the core, and `C1` (25 qubits), which shares F.

Equation (23) of the note assembles the 56-qubit echo from one core histogram and the four outer histograms at the same L and η, and reproduces every value in the CSV tables to six decimals (apart from the cut-only baseline). At L = 2 a few outer histograms have empty rows at the largest shared counts. These rows carry at most 2 × 10⁻⁴ of the core weight and borrow the conditional of the nearest populated row.
