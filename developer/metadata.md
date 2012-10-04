# Common metadata

Needed properties are **bold**.

## for images
name         | type     |notes
-------------|----------|---------
sequenceStart|timestamp|see [ptime in boost](http://www.boost.org/doc/libs/1_35_0/doc/html/date_time/posix_time.html#date_time.posix_time.ptime_class)
**sequenceNumber**|u16bit|just use incrementing numbers if you dont have this
sequenceDescription|string|
subjectName|string|we use the voluntiers/patients four-letter ID (uppercase)
subjectAge|uint16_t|the subjects age in days (not necessarily exact)
subjectBirth|date|see [date in boost](http://www.boost.org/doc/libs/1_35_0/doc/html/date_time/gregorian.html#date_time.gregorian.date_class)
subjectGender|selection female/male/other|
subjectWeigth|u16bit|
**voxelSize**|fvector4|Size of the voxels without any gaps in every direction
voxelGap|fvector4|Gaps between the voxels in every direction
transmitCoil|string|
flipAngle|u16bit|
performingPhysician|string|
numberOfAverages|u16bit|
**rowVec**|fvector4|the normalized direction vector of the image-rows in the scanner coordinate system and the first _column_ in the transformation from image space into isis space
**columnVec**|fvector4|the normalized direction vector of the image-columns in the scanner coordinate system and the second _column_ in the transformation from image space into isis space
sliceVec|fvector4|the normalized vector pointing from one slice to the next (**if not given, it will be set as the normale on rowVec/columnVec**) and the third _column_ in the transformation from image space into isis space
caPos|fvector4|position of ca (commissura anterior)
cpPos|fvector4|position of cp (commissura posterior)
repetitionTime|u16bit|An unsigned short value which represents the repetition time in milliseconds.
echoTime|float|A float value which represents the echo time

## for chunks only
name         | type     |notes
-------------|----------|---------
**indexOrigin**  |fvector4	|center of the first voxel in the scanner coordinate system
acquisitionTime|float	|the exact time the data represented by this chunk was taken - in milliseconds relative to sequenceStart. This might be negative if the clocks of the performing computers are not in sync
**acquisitionNumber**|u32bit|the ordering Number of the acquisition in the sequence
diffusionGradient|fvector4|Diffusion gradient vector used to in this chunk. The length is the B-Value (so `<0;0;0;0>` means B0)

* length values are in mm
* time duration values are in milliseconds

Remember, that the loader generates the image-data from a chunk list and because of that, gets all metadata from there. Thus everything needed for image is implicitly needed for chunk.

