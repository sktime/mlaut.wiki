## Notes

Main interface class for comunicating with files on HDD.
Currently the functionality covers mainly interactions wiht HDF5 database

## Methods

```python
def check_file_exists(dataset_name, file_type):
```

| Parameters        | Values           | Description  |
| :------------- |:-------------:| :-----|
| dataset_name | String | Checks whether files exists on HDD|
| file_type | String (Flag) | Acceptable values are ML Model or Prediction. <br/>                             
                              Depending on the input the path is appended to dataset_name |
