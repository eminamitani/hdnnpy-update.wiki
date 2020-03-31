Welcome to the hdnnpy-update wiki!

# confirmed library dependence

## numpy: 1.16.4 

in the version >1.15, require allow_pickel option in `preprocess/pca.py`  
`ndarray = np.load(file_path, allow_pickle=True)` 

## pyyaml: 5.3

in the version > 3.13, require `Loader=yaml.FullLoader` when using `yaml.load` and `yaml.add_constructor`.


