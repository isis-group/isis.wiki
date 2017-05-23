## isistransform

```isistransform``` can be used for any rigid transformation.

Like all isis tools it inherits all parameters (and functionality) from ```isisconv```. 

Apart from that is has three modes/stages which are relected by the following three parameters:

  1. ```-swapdim``` will swap all one or more dimensions in loaded images
    - expects a list of swapping *commands*
    - ```-swapdim x-``` will mirror the x axis of the image 
    - ```-swapdim x:y-``` will swap the x and the y axis of the image while mirroring the y axis (the original y axis, before it becomes x) which is equivalent to a rotation by 90°
    - you can give multiple swapping commands
  2. ```-translate``` will move all loaded images by the given vector in millimeters
  3. ```-resample``` will resample (aka change the resolution) all loaded images to the requested resolution 
    - ```-resample 300 300```  will resample the in-plane resolution to a 300x300 matrix all other resolutions (e.g. amount of slices) will not be changed in that case
  4. ```-rotate``` will rotate all loaded images around their center on a given plane
    - ```rotate  x y 1.57``` will rotate on the x-y plane by PI/2 (90°)
    - this rotation will be around the center of the image (usually what was the iso-center when acquiring the image). You can use the actual center of the matrix with the parameter ```-pix_center```

**Notes:** 

  - The operations are always executed in the order given above, regardless of the order they have on the command line
  - ```-resample``` and ```-rotate``` will necessarily change voxel values, while ```-flipdim``` is guaranteed to not touch them. 
  - Which also means that only ```-flipdim``` is guaranteed to keep the images original data type (```-resample``` and ```-rotate``` will try their best to keep it though).
  - ```-flipdim``` does not need to duplicate the image in memory and thus is recommended to be used instead of ```-rotate``` when possible