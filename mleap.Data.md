## Methods

```python
def pandas_to_db(save_loc_hdf5, datasets, dts_metadata, save_loc_hdd)
```

<dl>
  <dt>Parameters</dt>
  <dd>`datasets` - array of pandas DataFrame objects <br> 
   `dts_metadata` - JSON object</dd>
  
  <dt>Returns</dt>
  <dd>FilesIO object</dt>
</dl>

---

```python
def list_datasets(hdf5_loc, hdf5_group)
```

<dl>
  <dt>Parameters</dt>
  <dd> hdf5_loc - location of HDF5 on hard drive <br>
       hdf5_group - path to group in HDF5</dd>

  <dt>Returns </dt>
  <dd>dts_list - list with full paths of elements in hdf5_group </dd>
</dl>