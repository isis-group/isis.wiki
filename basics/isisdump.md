## isisdump

```isisdump``` can be used to print out all available metadata in an image. 
Like all isis tools it has all parameters ```isisconv``` has (only those relevant for input of course). It loads the data just as ```isisconv``` would but instead of writing them out (in another format) it simply prints out all attributes found in that data and exits.

The only additional program parameter ```-chunks``` will cause the program to also print  attribtes unique to subsections (e.g. slices of volumes) of the image(s) (if there are any). This is usefull for example to extract the acquisition times of separate slices from a dicom dataset.
