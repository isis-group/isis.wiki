Well, you probably know this situations when someone comes into your office and says something like:

"Hey, I have this huge dump of data. Please find me all sagittal images with slice ordering right->left. Should be easy, shouldn't it ?"

Sure it is:

```python

#!/usr/bin/python

import sys
import os
import re
from isis.data import IOFactory

for inc_path in sys.argv[1:]:
	if not os.path.exists(inc_path):continue

	for image in IOFactory.load(inc_path):
		slc=image.getProperty("sliceVec")
		if( abs(slc[0]) > abs(slc[1]) and abs(slc[0]) > abs(slc[2]) and slc[0]>0):
			print inc_path + "/S" + str(image.getProperty("sequenceNumber")) + "_" + image.getProperty("sequenceDescription") + " => " + str(slc);
```

Might take some time, though :-)