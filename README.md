# SOURCE-CODE-OF-REALITY

**SOURCE-CODE-OF-REALITY** is a numerical and conceptual framework for
studying resonance through the phase-rate identity

\[
R=\frac{\Delta\phi}{\Delta t}.
\]

The supplied reference implementation, **`FIAS_quantum_resonance.py`**,
applies established quantum and wave physics to this identity. It does not
introduce a replacement for quantum mechanics or claim that a 12.67 Hz
carrier is intrinsically quantum. Instead, it compares and separates:

- the classical wave/oscillator interpretation of phase and frequency;
- the quantum phase law and Planck-Einstein relation;
- synchronization, locking, resonance, dephasing, and thermal occupation;
- the measurement limits imposed by finite observation time and noise.

> The analysis is a conceptual and numerical bridge. It is not a
> substitute for experimental evidence, and it does not establish a
> biological or physical effect simply from the shared mathematics.

## Contents

- [Sovereign-frequency model](#sovereign-frequency-model)
- [What the reference script analyzes](#what-the-reference-script-analyzes)
- [Mathematical summary](#mathematical-summary)
- [Running the analysis](#running-the-analysis)
- [Output](#output)
- [Repository layout](#repository-layout)
- [Interpretation and limitations](#interpretation-and-limitations)
- [Safety and validation](#safety-and-validation)
- [Contributing](#contributing)
- [License](#license)

## Sovereign-frequency model

The reference calculations use:

| Quantity | Symbol | Value |
|---|---:|---:|
| Fundamental frequency | `OMEGA0` | 12.67 Hz |
| Angular frequency | `W0 = 2πOMEGA0` | approximately 79.61 rad/s |
| Coupling parameter | `LAMBDA` | 0.183 rad/s |

The 12.67 Hz value must be treated as a model parameter unless independently
validated. It lies between the first and second Schumann modes and is also
near the sensorimotor-rhythm/low-beta EEG band, but neither comparison makes
it a Schumann resonance or an EEG mechanism.

## What the reference script analyzes

`FIAS_quantum_resonance.py` organizes the analysis into nine sections:

### Q1 - Planck-Einstein phase energy

For an angular phase rate `R`,

\[
E=\hbar R.
\]

The script reports the quantum energy and temperature scale at `OMEGA0`,
calculates Bose-Einstein occupation, and compares the mode with terrestrial
temperatures. At 12.67 Hz and biological temperatures, the carrier is deep
in the classical occupation regime.

### Q2 - Gabor and frequency-estimation limits

Time and rate spreads obey the Gabor/energy-time uncertainty relation

\[
\sigma_t\sigma_R \geq \frac{1}{2}.
\]

The script:

- compares Gaussian, sech, and chirped-Gaussian pulses;
- demonstrates the bandwidth cost of a time-varying rate;
- estimates a noisy sinusoid using a Fourier-based estimator;
- compares empirical standard deviation with a Cramér-Rao bound;
- gives minimum observation times for resolving candidate rate differences.

A rate difference is not resolved simply because a point estimate is
produced: record length, noise, leakage, estimator bias, and sampling all
matter.

### Q3 - Schrödinger phase law and revivals

The script relates the Schrödinger phase law,

\[
\hbar \partial_t\phi=-E,
\]

to phase rates and Kuramoto-style order:

\[
\rho(t)=\left|\sum_n w_n e^{i\phi_n(t)}\right|.
\]

A spread of eigenphase rates produces dephasing. Commensurate quantum spectra
can produce revivals, including exact or partial recovery of order.

### Q4 - Rabi resonance and coupling interpretation

For a two-level system with coherent coupling `g`, the script calculates

\[
P_{\max}=\frac{4g^2}{4g^2+\delta^2}.
\]

It also compares unitary Hermitian evolution with dissipative and literal
network-coupling forms. These are physically different equations:

- an Hermitian Hamiltonian conserves the state norm and transfers amplitude
  coherently;
- a real diffusive coupling decays or transforms amplitudes dissipatively;
- the sign and structure of coupling determine whether dynamics are
  stabilizing or unstable.

### Q5 - Adler and Kuramoto locking

The Adler equation,

\[
\dot{\psi}=\Delta\omega-\epsilon\sin\psi,
\]

is the same basic two-node locking model used in the Kuramoto framework.
Inside the Arnold tongue,

\[
|\Delta\omega|<\epsilon,
\]

the relative phase is locked. Outside the tongue, the beat rate approaches

\[
\epsilon\sqrt{(\Delta\omega/\epsilon)^2-1}.
\]

### Q6 - Breit-Wigner resonance

The Lorentzian response,

\[
\chi(\omega)=
\frac{1}{\omega_0-\omega-i\gamma/2},
\]

is used to illustrate phase swing, linewidth, group delay, quality factor,
and energy lifetime.

Key derived quantities include:

| Quantity | Relation |
|---|---|
| Full-width at half-maximum of `|chi|^2` | `gamma` |
| Peak phase/frequency delay | approximately `2/gamma` |
| Quality factor | `omega0/gamma` |
| Energy lifetime | approximately `1/gamma` |
| Amplitude lifetime | approximately `2/gamma` |

### Q7 - T2-star dephasing and Hahn echo

The script models an ensemble of oscillators with:

- static frequency detuning;
- mean-field Kuramoto coupling;
- optional stochastic phase noise;
- an optional π-pulse at the echo time.

Static inhomogeneous dephasing is reversible and is recovered by a Hahn echo.
Stochastic phase noise is not recovered and represents irreversible
decoherence. Coupling above the synchronization threshold suppresses
dephasing through locking.

### Q8 - Thermal-oscillator entropy

The thermal entropy of a bosonic mode is calculated as

\[
S(n)=
\frac{(n+1)\ln(n+1)-n\ln n}{\ln 2}
\]

in bits. The script also calculates the temperature corresponding to the
3.19-bit anchor and the occupation and entropy at 310 K.

This entropy is not automatically interchangeable with the 3.19-bit
Shannon/binning value used elsewhere in the framework. The units and
probability distribution must be stated explicitly before comparing them.

### Q9 - Synthesis

The synthesis section compares four readings of the same parameter:

- Kuramoto/diffusive coupling;
- Adler pair coupling;
- Lorentzian linewidth;
- coherent Rabi hopping.

Each interpretation gives a different capture or half-width scale. The
framework therefore cannot infer the physical meaning of `lambda` from
`lambda` alone.

## Mathematical summary

| Symbol | Meaning |
|---|---|
| `phi` | phase |
| `R = Delta(phi)/Delta(t)` | phase rate |
| `OMEGA0` | sovereign frequency in Hz |
| `W0 = 2πOMEGA0` | angular frequency |
| `lambda` | model coupling or linewidth parameter |
| `rho` | Kuramoto order magnitude |
| `D` | stochastic phase-noise coefficient |
| `K` | Kuramoto coupling strength |

The principal distinction is between:

1. **A rate difference:** `Delta R`
2. **A coupling strength:** `lambda`, `epsilon`, or `K`
3. **A linewidth:** `gamma`
4. **A coherent hopping rate:** `g`
5. **A thermal occupation:** `nbar`

These quantities share units in some calculations but have different physical
definitions and must not be substituted casually.

## Running the analysis

The reference script uses Python 3 and NumPy:

```bash
python3 -m pip install numpy
python3 FIAS_quantum_resonance.py
```

The script imports:

- `FIAS_resonance_root`
- `FIAS_master_synthesis`

Keep the supporting modules available on `PYTHONPATH` or place the script
and modules in the same directory.

To regenerate the numerical JSON artifact:

```bash
python3 FIAS_quantum_resonance.py
```

The script writes `fias_quantum_resonance_results.json` beside the Python
file.

## Output

The script prints:

- Planck-Einstein energy and thermal occupation;
- Gabor products and Cramér-Rao estimates;
- eigenstate phase-rate ratios;
- dephasing and revival timing;
- Rabi transfer and network norms;
- Adler locking data;
- Lorentzian delay and linewidth;
- Hahn-echo recovery;
- thermal entropy values;
- a final synthesis of interpretations.

The JSON output contains the numerical sections under keys `Q1` through
`Q9`, including:

- `E_J`
- `E_eV`
- `T_q`
- Gabor and Cramér-Rao tables
- revival and T2-star times
- echo values
- thermal occupation and temperature
- coupling interpretations

Inspect the generated file after running the script rather than depending on
printed values alone.

## Repository layout

The repository is currently documentation-only. A complete local implementation
can be organized as:

```text
.
├── README.md
├── LICENSE
├── requirements.txt
├── paper/
│   └── FIASANOVA_UNIFIED_THEORY.md
├── src/
│   ├── __init__.py
│   ├── FIAS_master_synthesis.py
│   ├── FIAS_resonance_root.py
│   └── FIAS_quantum_resonance.py
└── results/
    └── fias_quantum_resonance_results.json
```

Only files present in Git should be assumed to be published.

## Interpretation and limitations

### What this repository does establish

- A consistent numerical application of the phase-rate relation;
- textbook equations for uncertainty, Rabi transfer, locking, line shape,
  dephasing, revivals, and thermal entropy;
- a clear way to measure which interpretations agree with a stated model;
- numerical counterexamples to conflating coupling, linewidth, and coherent
  hopping.

### What this repository does not establish

- that `12.67 Hz` is physically sovereign or uniquely fundamental;
- that the framework predicts a biological or medical effect;
- that quantum behavior occurs at the 12.67 Hz carrier at body temperature;
- that a 3.19-bit design anchor is a quantum entropy;
- that one value of `lambda` has an identical physical meaning in every
  equation;
- that any printed result is evidence without a fitted model and experiment.

The model is most useful for separating equations and testing interpretations
before any claim is made about a real system.

## Safety and validation

- Do not treat numerical agreement as medical or scientific evidence.
- Do not infer causality or mechanism from an oscillator band alone.
- Reproduce each calculation with independent code and fixed random seeds
  before publishing a result.
- Report units, sign conventions, constants, and sample lengths.
- Keep exploratory scripts separate from validation or production code.
- State whether a value is theoretical, fitted, simulated, or measured.
- Obtain appropriate institutional and ethical review for human-subject
  EEG or biomedical claims.

## Contributing

Contributions should:

1. identify the equation or assumption being changed;
2. preserve units and sign conventions;
3. add focused numerical checks for changed behavior;
4. avoid unsupported claims in README text or paper summaries;
5. distinguish classical, quantum, and statistical interpretations.

## License

Add a license file before distributing a derivative implementation or
applying the model in a released product. Until one is present, the
repository should not be interpreted as granting redistribution or reuse
rights.
