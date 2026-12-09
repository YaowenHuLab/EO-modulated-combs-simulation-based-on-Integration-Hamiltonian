# Strong-coupling EO-Modulated Comb Simulation Based on the Integration Hamiltonian

A Python notebook for steady-state electro-optically modulated frequency-comb simulation using the integration Hamiltonian approach. The calculation retains the full complex EO phase factor, constructs the coupling matrix between frequency modes from its Fourier coefficients, and solves the cavity feedback equations. The output spectrum includes interference between direct pump transmission and the coupled-out cavity field.

![Example output comb spectrum](docs/figures/output_frequency_comb.png)

## Quick start

Use Python 3.12. The numerical code was checked with NumPy 1.26.4 and Matplotlib 3.8.4.

```bash
git clone https://github.com/YaowenHuLab/EO-modulated-combs-simulation-based-on-Integration-Hamiltonian.git
cd EO-modulated-combs-simulation-based-on-Integration-Hamiltonian
python -m venv .venv
```

Activate the environment:

```powershell
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
```

```bash
# macOS / Linux
source .venv/bin/activate
```

Install dependencies and start JupyterLab:

```bash
python -m pip install -r requirements.txt
python -m jupyterlab
```

Open `EO-modulated-combs-simulation-based-on-Integration-Hamiltonian.ipynb` and run all cells from top to bottom. Launch JupyterLab from the repository folder so that generated outputs are saved there.

## Calculation

The implemented modulation phase and field transmission are

$$
\delta(t)=\beta_1\sin(\omega_1 t),\qquad T(t)=\exp[i\delta(t)].
$$

The full exponential is retained without a small-phase expansion. Sampling one round trip at $L$ equally spaced times gives the Fourier coefficients

$$
c_q=\frac{1}{L}\sum_{j=0}^{L-1}T(jT_R/L)\exp(-i2\pi qj/L).
$$

For modes $m,n=-N,\ldots,N$, the code uses the coupling convention

$$
C_{mn}=\begin{cases}c_{n-m},&|n-m|\leq Q,\\0,&|n-m|>Q,\end{cases}
\qquad M=-I+r e^{i\Delta}C,
\qquad r=\sqrt{\alpha(1-k)(1-\gamma)}.
$$

Thus positive Fourier orders populate the upper diagonals. The steady-state field satisfies

$$
M\mathbf a=\mathbf b,\qquad
b_m=-\sqrt{(1-\gamma)k}\,E_{\mathrm{in}}\,\delta_{m0}.
$$

The normalized output field and modal power are

$$
s_m=\sqrt{(1-\gamma)(1-k)}\,\delta_{m0}
-\frac{\sqrt{(1-\gamma)k}}{E_{\mathrm{in}}}a_m,
\qquad P_m/P_{\mathrm{in}}=|s_m|^2.
$$

The spectrum is plotted as $10\log_{10}|s_m|^2$. Here $\delta_{m0}$ is the Kronecker delta, and $\Delta$ is a dimensionless round-trip phase detuning. The input amplitude has no calibrated absolute power unit specified in this example; the plotted power is relative to the input.

## Default parameters

| Variable | Meaning | Default |
| --- | --- | --- |
| `FR` | Cavity free spectral range | 3 GHz |
| `TR` | Round-trip time | 333.33 ps |
| `sample_count` | Samples per round trip, $L$ | 1500 |
| `beta1` | Sinusoidal phase-modulation depth | $3\pi$ rad |
| `omega1` | Modulation angular frequency | $2\pi\times3$ GHz |
| `num0` | Maximum retained mode index, $N$ | 500 |
| `micro_number` | Maximum coupling order, $Q$ | 100 |
| `k` | Coupler power-coupling coefficient | 0.027 |
| `gamma` | Coupler excess power-loss coefficient | 0 |
| `alpha` | Propagation power-retention factor | 0.95 |
| `Ein` | Input field amplitude | 10 |
| `Delta` | Round-trip phase detuning | 0 rad |

Change `beta1` to adjust the phase modulation. Use an even `sample_count` and keep `micro_number <= min(2*num0, sample_count//2 - 1)`. Increase sampling, mode range, and coupling cutoff separately when checking numerical convergence. The current example assumes modulation synchronous with the cavity free spectral range.

The calculation uses a finite frequency-mode basis and a stationary linear cavity model. Kerr nonlinearity and dispersion are not included. Successful execution does not establish truncation convergence for other parameter choices.

## Files and outputs

| File | Purpose |
| --- | --- |
| `EO-modulated-combs-simulation-based-on-Integration-Hamiltonian.ipynb` | Main simulation notebook |
| `requirements.txt` | Numerical and notebook dependencies |
| `docs/figures/` | Example spectrum in PNG, PDF, and SVG formats |
| `docs/example-spectrum.csv` | Modal fields and powers underlying the example spectrum |
| `docs/run-environment.json` | Environment and numerical checks for the packaged example |
| `CONTRIBUTING.md` | Guidance for reporting issues and contributing |
| `.gitignore` | Excludes environments, caches, and generated output folders |
| `.gitattributes` | Text and binary file handling |

Running the notebook creates `EO-modulated-combs-simulation-based-on-Integration-Hamiltonian_output/` containing:

- `output_frequency_comb.pdf`, `.svg`, and `.png`;
- `EO-modulated-combs-simulation-based-on-Integration-Hamiltonian_data.npz`.

The NumPy archive contains `t_list`, `signal`, `fshift`, `fourier_list`, `time_matrix`, `mode_list`, `a_list0`, `a_out_list0`, and `a_out_list0_db`. Complex fields are preserved. The sampling arrays are used to compute the Fourier coefficients. Generated outputs are excluded from Git; the example figures and CSV under `docs/` are included deliberately.

## Reproducibility

The notebook has no random inputs. Saved notebook outputs are cleared for a portable starting point. Numerical checks for the default example are recorded in `docs/run-environment.json`; the notebook source and parameters define the calculation. The numerical dependencies are pinned, while JupyterLab and its kernel are constrained to compatible major versions.

## License

No license has been selected for this upload package.
