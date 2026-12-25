# BikeDemand

BikeDemand forecasts hourly bike-sharing demand using a configurable PyTorch MLP and the Seoul Bike Sharing Demand dataset. It supports 48-hour and 168-hour lookbacks, and forecasts of the next hour or next 24 individual hours.

The source notebooks cover hourly data validation, historical and known-future calendar features, chronological splits, training-only scaling, masked regression loss, training, validation, and forecast plots.

## Setup (Windows, Conda, VS Code)

1. From this directory, create the environment: `conda env create -f environment.yml`.
2. Activate it: `conda activate bikedemand`.
3. Install the CUDA-enabled PyTorch wheel for the tested NVIDIA setup: `python -m pip install "torch==2.14.1+cu130" --index-url https://download.pytorch.org/whl/cu130`. See [PyTorch installation](#pytorch-installation) for other hardware.
4. Register the kernel: `python -m ipykernel install --prefix "$env:CONDA_PREFIX" --name bikedemand --display-name "Python (bikedemand)"`.
5. Open this folder in VS Code with `code .`. Use **Python: Select Interpreter** and choose the `bikedemand` Conda environment. In notebooks, select **Python (bikedemand)** as the kernel. Install the VS Code Python and Jupyter extensions if prompted.

## PyTorch installation

The tested machine has an NVIDIA GeForce RTX 4060 Laptop GPU (compute capability 8.9), driver 592.82, and driver-reported CUDA 13.1 support. The CUDA 13.0 PyTorch wheel is appropriate for this setup. The hardware-specific command is separate from `environment.yml` so the Conda file stays usable on other machines. Choose the correct stable wheel for your machine using the [official PyTorch install guide](https://pytorch.org/get-started/locally/) and [versioned wheel commands](https://pytorch.org/get-started/previous-versions/). Only PyTorch itself is needed here; image and audio packages are omitted.

To check the installation, run:

```powershell
python -c "import torch; print(torch.__version__, torch.version.cuda, torch.cuda.is_available())"
```

## Run the notebooks

Open `src/MLP.ipynb` with the `bikedemand` kernel and run its cells in order. It loads the definitions from the sibling `src/pipeline.ipynb`. Use the selected-run call to choose lookback, horizon, and epoch count. Loss curves appear after training; the forecast plot uses the returned run.

The included CSV is at `data/SeoulBikeData.csv`. The pipeline prepares data in memory, so a processed joblib file is unnecessary.

## Dataset attribution

Dataset credit: Sathishkumar Veerappampalayam Easwaramoorthy (2020), *Seoul Bike Sharing Demand*, UCI Machine Learning Repository. [Dataset and citation](https://archive.ics.uci.edu/dataset/560/seoul%2Bbike%2Bsharing%2Bdemand) · [DOI](https://doi.org/10.24432/C5F62R).

The dataset is distributed under [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/). The included CSV is the project's local copy. Feature engineering and scaling are performed separately by the notebooks.


