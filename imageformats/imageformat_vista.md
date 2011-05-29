## commom
key                 |content                |notes
--------------------|-----------------------|-------------------------
date                |"DD.MM.YYYY"           |date the data were taken
time                |"HH:MM:SS"             |time the data were taken
patient             |CCCC                   |the voluntiers/patients four-letter ID (uppercase)
age                 |DD                     |
sex                 |female/male/other      |
orientation         |axial/sagittal/coronal |
voxel               |"F F F"                |Size of the Voxels plus the gaps in every direction
latice              |"F F F"                |Real size of the voxels without gaps||
modality            |MRI/fMRI               |
convention          |"natural"              |
repetition-time     |D                      |
transmit_coil       |8Ch_Head_7T            |
description         |"t1_mpr_sag_standard"  |
echoTime            |F                      |the echo time in ms
flipAngle           |F                      |the flip angle in °
performing_physician|CC                     |


## proposed
key        |content |notes
-----------|--------|-------------------------
indexOrigin|"F F F" |center of the first voxel in the scanner coordinate system||
columnVec  |"F F F" |
rowVec     |"F F F" |
sliceVec   |"F F F" |
FOV        |"F F F" |

## dti (anwander)
key                         |content      |notes
----------------------------|-------------|-------------------------
imagePositionPatient        |"F F F"      |
imageOrientationPatient     |"F F F F F F"|
diffusionBValue             |F            |
diffusionGradientOrientation|"F F F"      |

## depricated
key          |content|notes
-------------|-------|-------------------------
phaseEncoding|ROW    |
MPIL_vista_0 |--     |

## scanner coordinate system
If standing in front of the magnet with the feet of the patient pointing towards you, the axes are oriented

* x: from left/right (right to left seen from the patient)
* y: from top to bottom (ceiling to floor)
* z: pointing away from you to the patients head

[[/images/DICOM-OrientationDiagram-LPS_small.png|frame|alt=The Dicom Space]]

This image shows the default DICOM LPS "Axial" orientation, where the direction cosines are an identity matrix.
