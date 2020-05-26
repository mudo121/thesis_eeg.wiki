1. Prepare Workspace (recommended)
   - Install [Anaconda](https://www.anaconda.com/products/individual)
   - Create environment from file: `conda env create -f environment.yml` (use this [environment.yaml](../blob/master/environment.yml)) This will create an environment named 'ml'. The environment will include all packages, which have been used in the project.

   - Install the conda environment into jupyter: `python -m ipykernel install --user --name ml --display-name "ml"` (more infos [here](https://ipython.readthedocs.io/en/stable/install/kernel_install.html)) This step is important, to see the created environment in jupyter

1. Make a directory with a structure like this:
   - `./thesis_eeg/ ` - clone this repo into that folder (the folder thesis_eeg gets automatically created, if you use git clone)
   - `./eeg_data/eeg_data_online` - Copy everything from [here](https://1drv.ms/u/s!AuIx_mQRobFA1g8FMEXZBfbdnIgg?e=nMWSxN) into that folder
   - `./yourWorkFolder` - In this folder you will create your own code or notebooks


1. Create your first Jupyter Notebook
   - Open a anaconda power shell
   - Activate your environment: `conda activate ml` (or the environment you use)
   - Change Directory where you want to start jupyter lab: `cd /path/to/dir` (e.g. choose the dir, which you created in step 2)
   - Start Jupyter Lab, by entering `jupyter lab` into the shell
   - Create your own Notebook with the correct environment in your work folder

Click [here](https://github.com/mudo121/thesis_eeg/wiki/Jupyter-Notebook-Basics-for-using-existing-Functions) to know, how to load some EEG Data!
