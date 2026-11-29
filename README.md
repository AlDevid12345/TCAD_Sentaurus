# Sentaurus TCAD 65nm NMOS Characterization — `25EC01004`

## Overview
Device simulation, parameter extraction, and electrical characterization of a 65nm NMOS transistor using Synopsys Sentaurus TCAD and Python (`numpy`, `pandas`, `matplotlib`).

## Repository Structure
* `data/`: TCAD simulation exports ($I_D$ – $V_{DS}$ and $I_D$ – $V_{GS}$ sweeps across device parameters)
* `py_scripts/`: Python scripts for waveform parsing, bias filtering, and extracting $V_{th,\text{lin}}$, $V_{th,\text{cc}}$, subthreshold swing ($SS$), $I_{\text{on}}$, and $I_{\text{off}}$
* `py_graphs/`: Generated $I_D$ – $V_{\text{DS}}$, $I_D$ – $V_{\text{GS}}$, and parameter sensitivity plots
* `photos/`: Synopsys Sentaurus Visual device structure, doping, and mesh screenshots
* `Q1_to_Q10_text_report/`: Written analysis and answers for Questions 1–10

## How to Run
Install the required Python packages (`pip install numpy pandas matplotlib`) and run any analysis script from the repository root:

```bash
python py_scripts/<script_name>.py
```
