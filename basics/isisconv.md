## basic converting using ```isisconv```

Just basic conversion of pretty straightforward using ```isisconv```.
The general command is ```isisconv -in <input> -out <output>```.

  - ```<input>``` can be a filename, a directory name or a list consisting of any of those two
  - ```<output>``` should be a single filename or filename pattern (see below)
  - the converter will automatically detect the formats based on the filename suffixes
  - if there are no, or misleading suffixes, you can override the automatic detection using the optional parameters ```-rf``` / ```-wf```
    - ```-rf dcm``` will enforce reading dicom files regardless of their name
    - ```-wf nii``` will enforce the writing of a nifti file regardless of the name given in ```<output>```
  - you can also directly read ```tar.gz``` or ```tar.xz``` files. They will be treated like directories.


### filename patterns for ```<output>```

When isisconv gets multiple images, it will attach numbers to the given output name (e.g. ```test.nii``` will become ```test_1.nii```, ```test_2.nii```, ...). 
But you can also use metadata in the images to have isisconv generate unique names. This is done by putting the name of the attribute inside ```{}```-brackets in the name. 

Here is an example that usues the attributes sequenceNumber, sequenceDescription and echoTime:

	isisconv -in <example-dicom-path-with-multiple-echos> -out /tmp/S{sequenceNumber}_{sequenceDescription}_Te{echoTime}.nii
	Reading 1280 files from <example-dicom-path-with-multiple-echos>                                     
	0%   10   20   30   40   50   60   70   80   90   100%                                                                                                       
	|----|----|----|----|----|----|----|----|----|----|                                                                                                          
	***************************************************                                                                                                          
	ImageIO:notice[write]Image of size <208|256|160|1> written to /tmp/S46_FLASH_3D_gre_0p20_cor_144SL_8echos_T2sMap_Te34.55.nii using Nifti standalone          
	ImageIO:notice[write]Image of size <208|256|160|1> written to /tmp/S46_FLASH_3D_gre_0p20_cor_144SL_8echos_T2sMap_Te73.83.nii using Nifti standalone          
	ImageIO:notice[write]Image of size <208|256|160|1> written to /tmp/S46_FLASH_3D_gre_0p20_cor_144SL_8echos_T2sMap_Te24.73.nii using Nifti standalone          
	ImageIO:notice[write]Image of size <208|256|160|1> written to /tmp/S46_FLASH_3D_gre_0p20_cor_144SL_8echos_T2sMap_Te54.19.nii using Nifti standalone          
	ImageIO:notice[write]Image of size <208|256|160|1> written to /tmp/S46_FLASH_3D_gre_0p20_cor_144SL_8echos_T2sMap_Te44.37.nii using Nifti standalone          
	ImageIO:notice[write]Image of size <208|256|160|1> written to /tmp/S46_FLASH_3D_gre_0p20_cor_144SL_8echos_T2sMap_Te64.01.nii using Nifti standalone          
	ImageIO:notice[write]Image of size <208|256|160|1> written to /tmp/S46_FLASH_3D_gre_0p20_cor_144SL_8echos_T2sMap_Te5.09.nii using Nifti standalone           
	ImageIO:notice[write]Image of size <208|256|160|1> written to /tmp/S46_FLASH_3D_gre_0p20_cor_144SL_8echos_T2sMap_Te14.91.nii using Nifti standalone          

