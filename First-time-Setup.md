- Prepare Workspace (recommended)
  - Install [Anaconda](https://www.anaconda.com/products/individual)
  - Create environment from file: `conda env create -f environment.yml` (use this [environment.yaml](environment.yml)) This will create an environment named 'ml'
  - Install the conda environment into jupyter: `python -m ipykernel install --user --name ml --display-name "ml"` (more infos [here](https://ipython.readthedocs.io/en/stable/install/kernel_install.html))

- Make a directory structure like this:
  - `./thesis_eeg/ ` - clone this repo into that folder (the folder thesis_eeg gets automatically created)
  - `./eeg_data/eeg_data_online` - Copy everything from [here](https://1drv.ms/u/s!AuIx_mQRobFA1g8FMEXZBfbdnIgg?e=nMWSxN) into that folder


- Start Coding
  - Open a anconda powershell
  - Activate your enviorment: `conda activate yourEnv`
  - Change Directory where you want to start jupyter lab: `cd /path/to/dir`
  - Start Jupyter Lab: `jupyter lab`
  - Create your own Notebook for Coding