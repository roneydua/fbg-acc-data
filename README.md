# fbg-acc-data

To read hdf files in python, you can use the h5py package, which is a wrapper around the HDF5 library.
```python
import h5py
f = h5py.File("data.h5", "r")
print(list(f.keys()))

```

To view the hdf file in a browser, you can use the [HDFView application](https://www.hdfgroup.org/download-hdfview/), or vscode with [H5Web extension](https://marketplace.visualstudio.com/items?itemName=h5web.vscode-h5web)