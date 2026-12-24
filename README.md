# ICP-MS Data Processing Code

This repository contains only the code developed for processing ICP-MS experimental data, presented in the paper ["The Impacts of Coupled Anode-Cathode Degradation Dynamics on CO2 Reduction Performance in Flow Cell and Membrane Electrode Assembly Systems"](https://pubs.acs.org/accacs/article/doi/10.1021/acscatal.6c06769/5497759/The-Impacts-of-Coupled-Anode-Cathode-Degradation), published in *ACS Catalysis* (**2026,** DOI: 10.1021/acscatal.6c06769).

## Instructions to run the code

### First, create a virtual environment:
```bash
python3 -m venv venv
```

### Second, activate virtual environment:
```bash
source venv/bin/activate
```

### Third, install all requirements:
```bash
pip install -r requirements.txt
```

### Then, run Jupyter Lab in your terminal to open the notebook in a browser:

```bash
jupyter lab
```