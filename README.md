# Mpox Protein–Ligand MD Convergence Analysis

Reproducibility materials for the computational study **“Structure-Guided Repurposing of SARS-CoV-2 Compounds Identifies Putative Inhibitors of Mpox Viral Enzymes.”**

This repository contains the Jupyter workflow and documentation for generating cumulative-mean plots and the convergence diagnostics reported for duplicate molecular-dynamics (MD) trajectories.

## What the notebook generates

1. Cumulative-mean plots for each complex and MD descriptor, with one curve per independent replica.
2. `convergence_values.csv`, containing the values plotted at each cumulative-mean checkpoint.
3. `convergence_diagnostics.csv`, containing the diagnostics used for the manuscript's convergence table: cumulative-mean change (50–100%), linear drift per 10 ns, descriptive Kolmogorov–Smirnov D statistic and inter-replica spread.
4. `software_versions.txt`, recording the Python and library versions used in the current run.

The KS D statistic is descriptive only. The notebook does not calculate a KS p-value and does not treat temporally correlated MD frames as independent observations for significance testing.

## Input data requirements

Place the original processed Desmond CSV exports in `data/MD_Plot_Inputs/`. The notebook searches this directory recursively for files ending in `_Convergent.csv`.

Each CSV must contain:

- Column A: simulation time in nanoseconds;
- Column B: the value of one MD descriptor;
- any metadata columns to the right of column B (ignored by the reader).

The filenames must include the compound/complex identifier, PDB ID, descriptor code, and replica number. For example:

```text
J08-51_8B07_Lig_RMSD_ProtFit_Rep1_Convergent.csv
J08-51_8B07_Lig_RMSD_ProtFit_Rep2_Convergent.csv
```

Preserve the actual naming convention used by the supplied exports. Diagnostic metrics require exactly two independent replica files per complex and descriptor. The validation script checks the CSV structure, monotonic time values, expected production-frame count and replica pairing.

### Production window

The notebook uses 100 ns trajectories and treats the first 20 ns as equilibration. It retains frames **strictly greater than 20 ns**, excluding a frame exactly at 20.0 ns. At a 100 ps output interval through 100 ns, this yields 800 production frames per replica (20.1–100.0 ns). Plotting and diagnostic calculations use the same boundary rule.

## Installation and execution

Use Python 3.11 in a virtual environment:

```bash
python -m venv .venv

# Windows PowerShell
.venv\Scripts\Activate.ps1

# macOS/Linux
source .venv/bin/activate

python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

From the repository root, validate the data:

```bash
python scripts/validate_inputs.py
```

Then launch JupyterLab:

```bash
jupyter lab
```

Open `notebooks/Mpox_Convergence_Analysis.ipynb` and select **Run → Run All**. Run it from the repository root so relative input and output paths resolve correctly.

## Expected outputs

Generated files are written to `results/Convergence_Results/`.

## Interpretation and limitations

- Cumulative-mean stability and low linear drift are operational diagnostics; they do not prove exhaustive sampling of a protein–ligand free-energy landscape.
- Duplicate trajectories allow a limited assessment of reproducibility but do not support inferential comparisons between compounds.
- The KS D statistic is a descriptive distance between the first- and second-half empirical distributions, not a significance test.
- Protein Cα RMSD convergence does not imply convergence or retention of the ligand binding pose.
- MM-GBSA values in the manuscript are relative, non-physical scoring indices, not experimental binding free energies.

## Citation

Repository citation metadata are provided in `CITATION.cff`. Update it with the article citation and repository DOI when available.
