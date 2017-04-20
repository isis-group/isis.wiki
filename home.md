ISIS wiki
==========

Welcome to ISIS, the medical data integration toolkit. The ISIS project aims to provide a framework to access a large variety of image processing libraries written in different programming languages and environments. Its special purpose is to handle multidimensional image data from the field of neuroimaging or similar medical applications. This first implementation will provide an interface to the Insight Toolkit (ITK) and the Lipsia fMRI-Data Analysis Toolkit. 

The features of ISIS includes:

- Feature 1
- Feature 2
- Feature 3

## Releases

- Stable Release
- Beta release
- Alpha release

## Documentation

To get you started, there are a number of documents: 

*Remember!: The Developer documentation should provide an in-depth discussion of the API and how to use it in complex situations The TUTORIALS section in contrast should contain small articles, describing how to get things working, quick and dirty. Optional, they can provide links to related in-depth articles from the developer docu.*

### Introduction

- Installation on various platforms
- HowTo build the source code
    - [[Linux|linux_from_scratch]]
    - [[Windows|windows_from_scratch]]
    - Mac
- HowTo build packages
    - [[RPM|RPM]]
- Tutorials C++
    - the basics
        * [[a minimal isis application|minimal_isis_application]]
        * [[basic math on voxel data (naive version)|minimal_math]]
        * [[basic math on voxel data (functor version)|minimal_math_foreach_voxel]]
        * [[logging to a file|filelogger]]
- Tutorials Python
    - the basics
        * [[loading an image in python|loading-an-image-in-python]]
        * [[a minimal isis application|Minimal-isis-application-python]]
- Application examples
  - [[extract diffusion directions and write the corresponding 4D data|extract_dwi]]
  - [[doing per voxel math|math_app]]
  - [[averaging voxels based on a mask and a threshold|masked_av]]
  - [[removing volumes from timeseries|isisdemux]]
  - [[find sagittal images with python|find-sagittal-images-with-python]]
  - [[cut slices at top/bottom|cut-slices]]

### Developers
- The doxygen generated API documentation can be found at [[http://isis-group.github.com/isis/doxygen/index.html]]
- Core
    - [[the dynamic type system|type_system]]
        - [[convert via lexical mapping|lexical_mapping]]
        - [[automatic conversion of value objects|auto_conversion]]
    - property mapping
    - the chunk concept
    - image data
    - the logging system
    - error handling
    - [[common metadata|metadata]]

- ImageIO plugins
    - Plugin API
    - Property constraints
    - Examples

- Extension plugins
    - Extension API
    - Property constraints
    - Examples

- Python API

- [[testing rules and tools|testing]]

### File Formats
![There are n standards](http://imgs.xkcd.com/comics/standards.png)

 - [[vista|imageformat_vista]]
 - [[nifti|http://nifti.nimh.nih.gov/nifti-1/documentation/nifti1fields]]
 - [[dicom|imageformat_dicom]]
 - bruker

### ImageIO Plugins