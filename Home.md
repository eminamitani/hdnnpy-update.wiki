Welcome to the hdnnpy-update wiki!

# confirmed library dependence

## numpy: tested on 1.16.4 

in the version >1.16.3, require allow_pickel option in `preprocess/pca.py`  
`ndarray = np.load(file_path, allow_pickle=True)` 

## pyyaml: tested on 5.3

in the version > 5.1, require `Loader=yaml.FullLoader` when using `yaml.load` and `yaml.add_constructor`.


