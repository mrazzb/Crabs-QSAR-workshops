# Beer mixture practical

This folder contains a two-part practical on representing beer as a mixture of molecules.

The central idea is simple: a beer is a **bag of molecular instances**. Each instance has a molecular structure and a measured concentration. We compare several ways of representing that information and then use those representations for prediction.

## What the practical does

### Day 1 — molecular representations

[`Day1.ipynb`](Day1.ipynb) introduces:

- SMILES and corrected compound names;
- molecular descriptors such as molecular weight, polarity, hydrogen bonding, rings, and flexibility;
- Morgan fingerprints as sparse binary descriptions of local atom environments;
- structured molecular graphs with atom and bond features;
- a concentration-supervised graph neural network (GNN);
- learned GNN embeddings and interactive Plotly t-SNE chemical spaces.

The GNN is trained to predict each compound's concentration profile across the beer samples. Its intermediate vectors therefore represent chemical structure in a way that is useful for this concentration task.

### Day 2 — mixtures, MIL, and sensory profiles

[`Day2_MIL_FART.ipynb`](Day2_MIL_FART.ipynb) treats each beer as a multiple-instance-learning (MIL) bag:

1. explore compound presence and concentration across beer categories;
2. encode each compound with a shared molecular GNN;
3. combine compound representations and concentrations with attention pooling;
4. predict the beer category with a custom GNN-MIL model;
5. obtain compound-level sensory scores from `FartLabs/FART_Augmented`;
6. pool those FART scores with concentrations in a trainable FART-MIL model;
7. predict the 50 measured aroma, flavour, mouthfeel, and aftertaste targets from Supplementary File S4;
8. inspect attention weights as model explanations.

Attention weights are useful inspection signals, not proof of causal aroma contributions. The dataset is small, so all model metrics should be treated as teaching diagnostics rather than production-quality validation.

## Installation with uv

`uv` is the project and Python-environment manager used here. It creates the local `.venv` environment and installs the exact versions recorded in `uv.lock`. A separate system-wide Python environment or conda environment is not required.

The official uv installation instructions are available at [docs.astral.sh/uv](https://docs.astral.sh/uv/getting-started/installation/).

### Windows PowerShell

Open PowerShell and run:

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

Close and reopen PowerShell, then check the installation:

```powershell
uv --version
```

### macOS or Linux

Open a terminal and run:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Restart the terminal if requested, then check the installation:

```bash
uv --version
```

### Install the project environment

From this directory:

```bash
cd beer_mixture_experiment
uv sync
```

The project requires Python 3.11. If uv needs to install it on your machine, run:

```bash
uv python install 3.11
uv sync
```

`uv sync` creates `.venv` and installs the locked dependencies, including RDKit, PyTorch, PyTorch Geometric, scikit-learn, Plotly, JupyterLab, and Transformers. The practical is designed to run on CPU; a GPU is optional.

Register the notebook kernel once:

```bash
uv run python -m ipykernel install --sys-prefix --name beer-mixture --display-name "Python (beer-mixture)"
```

In Jupyter, select the kernel named **Python (beer-mixture)**.


## Run the notebooks

Start JupyterLab:


```bash
uv run jupyter lab
```

Run each notebook from top to bottom using the **Python (beer-mixture)** kernel.

Day 1 writes `gnn_latent_vectors.csv` after training the concentration-supervised GNN. This generated file is for inspection/reuse and is ignored by Git.

Day 2 downloads `FartLabs/FART_Augmented` from Hugging Face the first time the FART cell runs. Internet access is required for that first model load; subsequent runs use the local Hugging Face cache. If the download is interrupted, rerun the FART cell after restoring internet access.
