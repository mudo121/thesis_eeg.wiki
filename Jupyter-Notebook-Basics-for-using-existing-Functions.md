## Notebook Basics
### Local Imports
With this code you can locally import other functions in jupyter. If you use a normal python file, then you can import other classes like any other local import
```
# Imports
import os, sys

# to enable local imports
module_path = os.path.abspath('../thesis_eeg/code')
#module_path = os.path.abspath('code') # Use this or the other module_path depending from where you start your notebook
#module_path = os.path.abspath('../code')
print(module_path)
if module_path not in sys.path:
    sys.path.append(module_path)
```

### Load the online EEG Data
With this function you can load the online EEG Data for Machine Learning
```
eegData, freqData = loadOnlineEEGdata(dirPath="D:/Masterthesis/EEG_Data/eeg_data_online", splitData=False, shuffle=False)
eegX, eegY = eegData
freqX, freqY = freqData
```
or
```
eegData, freqData = loadOnlineEEGdata(dirPath="D:/Masterthesis/EEG_Data/eeg_data_online", splitData=True, test_size=0.3, shuffle=False)
eegX_train, eegy_train, eegX_test, eegy_test = eegData
freqX_train, freqy_train, freqX_test, freqy_test = freqData
```

This functions has 3 Parameters:
- dirPath (str): Give a path to a directory, where the EEG Files are
- splitData (bool): True -> Splits the Data already in Train and Test Data
- test_size (float): 0.3 -> If splitData is true then 30% of the data will be test data
- shuffle (bool): If True, it will shuffle the data

See the [example Notebook](../blob/master/example_notebook.ipynb) for more info!