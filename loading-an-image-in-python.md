loading an image in python

```python
from isis import data
from isis import core

nifti = data.IOFactory.load("S6_ep2d_isss.nii")[0] #load always returns a list
dcm_dataset = data.IOFactory.load("dir_with_dicoms")

print dcm_dataset[0].getProperty("indexOrigin") #indexOrigin of first image
print nifti.getVoxel(30,0,20,0)
```