loading an image in python

```python
from isis import data
from isis import core

image = data.IOFactory.load("/scr/mrincoming7t/2011/PF5T110110.SEPT/nifti/S6_ep2d_isss.nii")

print image[0].getProperty("indexOrigin")[0]
print image[0].getVoxel(30,0,20,0)
```