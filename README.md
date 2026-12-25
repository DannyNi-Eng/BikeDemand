# BikeDemand

BikeDemand forecasts hourly bike-sharing demand using a configurable PyTorch MLP and the Seoul Bike Sharing Demand dataset. It supports 48-hour and 168-hour lookbacks, and forecasts of the next hour or next 24 individual hours.

The source notebooks cover hourly data validation, historical and known-future calendar features, chronological splits, training-only scaling, masked regression loss, training, validation, and forecast plots.

## Setup (Windows, Conda, VS Code)

1. From this directory, create the environment: `conda env create -f environment.yml`.
2. Activate it: `conda activate bikedemand`.
3. Install the CUDA-enabled PyTorch wheel for the tested NVIDIA setup: `python -m pip install "torch==2.14.1+cu130" --index-url https://download.pytorch.org/whl/cu130`. See [PyTorch installation](#pytorch-installation) for other hardware.
4. Register the kernel: `python -m ipykernel install --prefix "$env:CONDA_PREFIX" --name bikedemand --display-name "Python (bikedemand)"`.
5. Open this folder in VS Code with `code .`. Use **Python: Select Interpreter** and choose the `bikedemand` Conda environment. In notebooks, select **Python (bikedemand)** as the kernel. Install the VS Code Python and Jupyter extensions if prompted.

## Dataset attribution

Dataset credit: Sathishkumar Veerappampalayam Easwaramoorthy (2020), *Seoul Bike Sharing Demand*, UCI Machine Learning Repository. [Dataset and citation](https://archive.ics.uci.edu/dataset/560/seoul%2Bbike%2Bsharing%2Bdemand) · [DOI](https://doi.org/10.24432/C5F62R).

The dataset is distributed under [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/). The included CSV is the project's local copy. Feature engineering and scaling are performed separately by the notebooks.


