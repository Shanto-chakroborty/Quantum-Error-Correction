# Quantum error-correcting codes: encoding, syndromes, decoding and logical error rates

Small, self-contained implementations of standard quantum error-correcting codes in **Qiskit**, plus surface-code
decoding with **Stim** and **PyMatching**. For every code the repo contains a unitary encoder, a verification of the
encoded state, a table of single-qubit-error syndromes, and a logical-error-rate analysis with a plot.

The work grew out of an ICTP Physics Without Frontiers internship on quantum error correction and decoding. 

**Author:** Shanto Chakroborty. 

**Mentor:** Dr. Talal Ahmed Chowdhury.

<!--
## Results at a glance

Exact logical error probability, independent X and Z noise with probability `p` per qubit, optimal (maximum-likelihood)
decoder. Full figure: `results/summary_logical_error_rates.png`.

| Code | P_L (p = 0.001) | P_L (p = 0.01) | small-p slope | beats unencoded qubit below p ≈ |
|---|---|---|---|---|
| [[5,1,3]] perfect | 3.5e-05 | 3.3e-03 | 2.0 | 0.087 |
| [[7,1,3]] Steane | 4.2e-05 | 3.9e-03 | 2.0 | 0.065 |
| [[9,1,3]] Shor | 3.6e-05 | 3.4e-03 | 2.0 | 0.080 |
| [[13,1,3]] surface | 4.2e-05 | 4.0e-03 | 2.0 | 0.065 |
| [[5,1,2]] surface (correction) | 4.0e-03 | 3.9e-02 | 1.0 | never (distance 2) |
| [[5,1,2]] surface (detection, post-selected) | 4.0e-06 | – | 2.0 | – |
| [[4,2,2]] detection code (post-selected) | 1.2e-05 | 1.2e-03 | 2.0 | – |

A slope of 2 on a log-log plot means a distance-3 code needs two faults to fail. A slope of 1 means a distance-2 code cannot correct all single errors.


## Repository layout

| Folder | Contents |
|---|---|
| `01_repetition_code/` | 3-qubit bit-flip code: ancilla syndrome + feed-forward correction, noisy simulation, comparison with theory 3p²−2p³ |
| `02_shor_code/` | Shor [[9,1,3]]: encoder, manual syndrome test, noisy simulation, exact comparison (both logical channels) |
| `03_four_qubit_detection_code/` | [[4,2,2]] code: syndrome table, post-selected (error-detection) logical error rate |
| `04_five_qubit_code/` | [[5,1,3]] perfect code: unitary encoder, verification, syndrome table, logical error rate |
| `05_steane_code/` | Steane [[7,1,3]]: unitary encoder, verification, syndrome table, logical error rate |
| `06_surface_code_5_1_2/` | [[5,1,2]] planar surface code: encoder, syndrome table, correction vs detection |
| `07_surface_code_13_1_3/` | [[13,1,3]] planar surface code: encoder, PyMatching MWPM decoder, exact + Monte Carlo logical error rate |
| `08_surface_code_decoding/` | MWPM written from scratch (networkx); Stim circuit-level memory experiments decoded with PyMatching |
| `09_entanglement_entropy/` | Subsystem entropies of the encoded 3-qubit code, ideal and under noise |
| `common/` | Exact stabilizer-code calculator, Qiskit helpers (syndrome measurement, encoder verification), plotting |
| `original_notebooks/` | The Colab notebooks the code in this repo was organized from, unchanged |
| `tests/` | Sanity checks for the exact calculator |

Each code folder has `<code>.py` (encoder, verification, syndrome table) and `logical_error_rate.py`; figures go to
`figures/`.

## Running

```bash
pip install -r requirements.txt
python 05_steane_code/steane_code.py            # encoder check + syndrome table
python 05_steane_code/logical_error_rate.py     # logical error rate + figure
./run_all.sh                                    # everything (~5 min)
python -m pytest tests -q
```

## Methods

**Encoders.** Unitary encoders built with the pivot method: spread the logical X from the data qubit, put one
"pivot" qubit per X-type generator in |+>, then let each pivot control the rest of its generator. Each encoder is
checked on a generic input state: all stabilizers are +1 and the logical Bloch vector matches the input
(`common/qiskit_helpers.py: verify_encoder`).

**Syndromes.** Each generator is measured with its own ancilla. The tables list the ±1 outcome of every generator for
every single-qubit X, Y and Z error, and are cross-checked against an exact symplectic calculation.

**Logical error rates.** Exact enumeration of all error patterns with a maximum-likelihood decoder (for each
syndrome, correct in the logical class with the largest total probability). For CSS codes the X and Z sectors are
decoded separately, which is exact for independent X/Z noise and allows n = 13. Noise models:
`xz` (X and Z each with probability p, independently) and `depolarizing` (X, Y, Z each p/3). A circuit simulation
is shown next to the exact curve for the repetition and Shor codes.

## Notes and known limitations

- **Shor-code simulation measures one logical channel.** The circuit encodes |0_L> and reads the logical bit in
  the Z basis, so it counts only X_L failures (caused by Z-error patterns). Z_L failures (caused by X-error
  patterns) leave |0_L> unchanged and are invisible. The simulation agrees with the exact X_L-channel curve; the
  total logical error rate is higher (`02_shor_code/figures/logical_error_rate.png`). The same applies to the
  repetition code's bit-flip-only analysis.
- **Repetition code baseline.** "Without correction" in the first plot is the probability that all three qubits stay
  unflipped, ((1−p)³), not a single unencoded qubit; the logical-error figure uses the single-qubit baseline.
- **[[5,1,3]] encoder.** The data qubit is q4 (target of the controlled gates). The encoder maps the input Bloch
  vector (x, y, z) to (−x, −y, z), a logical-Z sign convention; |0_L>, |1_L> and all syndromes are unaffected.
- **Distance 2.** The [[5,1,2]] code cannot correct a general single-qubit error. It is useful for detection
  (post-selection), where its undetected error rate scales as p².
- **MWPM vs ML on [[13,1,3]].** PyMatching's minimum-weight matching breaks ties between equal-weight corrections
  arbitrarily, so it sits slightly above the optimal ML curve (e.g. 4.7e-3 vs 4.0e-3 at p = 0.01).
- **Noise models.** Code-capacity noise (perfect syndrome extraction) for the stabilizer-code analyses;
  circuit-level noise only in `08_surface_code_decoding/`.
- **`mwpm_from_scratch.py`** is a teaching implementation without boundary nodes (even number of defects only).
- **Entropy of noisy states.** For a noisy (mixed) global state the single-qubit entropy is subsystem entropy and
  includes classical noise, not just entanglement.

## Provenance

Encoders, syndrome measurement, the repetition- and Shor-code simulations, the [[13,1,3]] MWPM decoder, the
from-scratch MWPM, the Stim circuits and the entropy calculations come from the original notebooks in
`original_notebooks/`. The exact logical-error-rate calculator (`common/stabilizer.py`), the logical error rates for
the 4-, 5-, 7-qubit and [[5,1,2]] codes, the summary figure, the d = 3, 5, 7 Stim threshold sweep and the tests were
added while reorganizing the repository. One typo in the from-scratch decoder's X-stabilizer list was fixed
(`[7, 9, 10]` → `[7, 9, 12]`).

--->
