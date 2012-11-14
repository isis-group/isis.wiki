### Proposed API changes
 - use a fully grown timestamp for acquisitionTime
 - use Boost.PropertyTree as backend for PropertyMap
 - add a flag to ValueArray storing endianess
 - remove getDimSize
 - add a parameter to the constructors of MemChunk and MemImage to give the metadata
 - add constructor to create MemImage from c-pointer
 - get the primary and the secondary sorting properties from the io-plugin
 - Image::mapScannerAxisToImageDimension( scannerAxis scannerAxes ) should be const
 
### other todo
  - get hands on non siemens dicom data
  - get hands on data with data with "DICOM/InPlanePhaseEncodingDirection:COL"