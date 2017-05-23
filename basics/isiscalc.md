## isiscalc

```isiscalc``` can be used to do basic calculations on the image data. For reading and writing the data it has the same functionality (and thus the same parameters) ```isisconv``` has. The only addtional parameter is ```-voxelop```. That is a string which is parsed as a mathematical expression. This expression is evaluated for each voxel and the result is stored in that voxel. 

For example thresholding an image to 100 would look like that:

	isiscalc -in <example-dicom-path> -out /tmp/thresh_100.nii -voxelop "vox>100?100:vox"
	
The expression used here will check if the voxel value is bigger than 100 (```vox>100```) and evaluate to 100 in thats case (and thus set the voxel value to 100. Otherwise if will evaluate to the actual voxel value (essentially setting the value to its current value)

The predefined variables are:

Variable|Explanation
--|--
```vox```|the value of the current voxel
```pos_x```| the column of the voxel in the image
```pos_y```| the line of the voxel in the image
```pos_z```| the slice of the voxel in the image
```pos_t```| the volume of the voxel in the image (e.g. timestep)

Besides the common arithmetic operations like ```+```, ```-```, ```*``` and ```/``` the following operations are available:

Name|Explanation
----|-----------
```sin```|sine function
```cos```|cosine function
```tan```|tangens function
```asin```|arcus sine function
```acos```|arcus cosine function
```atan```|arcus tangens function
```sinh```|hyperbolic sine function
```cosh```|hyperbolic cosine
```tanh```|hyperbolic tangens function
```asinh```|hyperbolic arcus sine function
```acosh```|hyperbolic arcus tangens function
```atanh```|hyperbolic arcur tangens function
```log2```|logarithm to the base 2
```log10```|logarithm to the base 10
```log```|logarithm to base e (2.71828...)
```ln```|logarithm to base e (2.71828...)
```exp```|e raised to the power of x
```sqrt```|square root of a value
```sign```|sign function -1 if x<0; 1 if x>0
```rint```|round to nearest integer
```abs```|absolute value
```min```|min of all arguments
```max```|max of all arguments
```sum```|sum of all arguments
```avg```|mean value of all arguments

There are also  some logical operators:

Operator|Description|Priority
--------|-----------|--------
```&&```|logical and|1
```||```|logical or|2
```<=```|less or equal|4
```>=```|greater or equal|4
```!=```|not equal|4
```==```|equal|4
```>```|greater than|4
```<```|less than|4
```+```|addition|5
```-```|subtraction|5
```*```|multiplication|6
```/```|division|6
```^```|raise x to the power of y|7


