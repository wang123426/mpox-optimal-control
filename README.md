# Mpox optimal-control model

This repository contains the simulation and sensitivity-analysis notebooks for the mpox transmission and optimal-control study. Run the notebooks from the repository root so that all generated files are written below `outputs/`.

## Notebooks

| Notebook | Analysis | Generated output |
|---|---|---|
| `00_no_control_analysis.ipynb` | No-control transmission over 100 days | One infection-state figure |
| `01_optimal_control_analysis.ipynb` | Fifteen time-dependent optimal-control strategies | Eight state-trajectory figures and 15 control-profile figures |
| `02_constant_control_analysis.ipynb` | Constant-control groups for `u1`–`u4` | Eight trajectory figures |
| `03_optimal_vs_constant_control.ipynb` | Four-control optimum versus C1–C5 | Two comparison figures |
| `04_parameter_lhs_sensitivity.ipynb` | LHS analysis of six epidemiological parameters | Four CSV tables |
| `05_u1_sensitivity.ipynb` | Sensitivity to the `u1` upper bound and cost weight | Two CSV tables |
| `06_vaccine_sensitivity.ipynb` | Sensitivity to vaccine effectiveness and protection delay | Two CSV tables |

## Requirements

- Python 3.10 or later
- NumPy
- pandas
- Matplotlib
- Jupyter

Each notebook is self-contained and retains the model equations, forward Euler time step, forward-backward sweep method, parameter values, control bounds, convergence settings, and output definitions used in the study.

## Quick start

Create and activate a Python environment, then install the dependencies:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Start Jupyter from the repository root:

```bash
jupyter lab
```

The notebooks are self-contained and can be run individually. For a complete reproduction, run them in numerical order from `00` through `06`. The LHS sensitivity analysis is the most computationally intensive notebook.

The figures use Arial when it is available. Matplotlib applies its standard sans-serif fallback on systems without Arial; this may cause minor font-rendering differences without changing numerical results.

## Output layout

```text
outputs/
├── no_control/figures/
├── constant_control/figures/
├── optimal_control/
│   ├── figures/
│   └── control_profiles/
├── optimal_vs_constant/figures/
├── parameter_lhs_sensitivity/
├── u1_sensitivity/
└── vaccine_sensitivity/
```

The `elapsed_seconds` entry in the LHS diagnostics depends on hardware and system load. Other deterministic CSV results are reproduced using the fixed random seed specified in the notebook.
