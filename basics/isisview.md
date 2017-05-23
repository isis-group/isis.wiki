## isisview

```isisview``` can be used quickly to view mri data. 
Like all isis tools it shares all input parameters ```isisconv``` has. So it can display all formats ```isisconv``` can convert. 

Just run

	isisview -in <input-file-or-directory>
	
and it will open a window for each found image. Like this:
![](/nobackup/linus1/isis.wiki/basics/isisview.png) 

The 

### Windowing

Dicom files store the adjustments you made for brightness/contrast on your MRI host. You can see (and change) that in the scale on the left hand side of the display window.
Isis will carry this information trough. So if you, after changing the value (or not), it will store it. Nifti can store this  directly while isis will use it as base for a remapping of the values when you for example store as png. This for example comes in handy if you are making videos.