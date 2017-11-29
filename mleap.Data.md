## Methods

```python
def pandas_to_db(save_loc_hdf5, datasets, dts_metadata, save_loc_hdd)
```

**1. Parameters**

  `datasets` - array of pandas DataFrame objects 

   `dts_metadata` - JSON object</dd>
  
**2. Returns**

  FilesIO object


---

```python
def list_datasets(hdf5_loc, hdf5_group)
```

**1. Parameters**

   `hdf5_loc` - location of HDF5 on hard drive

   `hdf5_group` - path to group in HDF5

**2. Returns**

  `dts_list` - list with full paths of elements in hdf5_group
