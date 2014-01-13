### Proposed API changes
 - add a parameter "move" to PropertyMap::join to make it remove "joined" attributes from the source
 - use Boost.PropertyTree as backend for PropertyMap
 - add a flag to ValueArray storing endianess
 - add a parameter to the constructors of MemChunk and MemImage to give the metadata
 - add constructor to create MemImage from c-pointer
 - get the primary and the secondary sorting properties from the io-plugin
 - Image::mapScannerAxisToImageDimension( scannerAxis scannerAxes ) should be const
 - return value of FileFormat::load should be size_t
 - return value of FilePtr::checkSize should be boost::uintmax_t
 - we should be able to **not** forward the progress pointer to loadFile to avoid within-file increment when loading directories => add progress parameter to loadFile
 - add function to compute the derterminant of a Matrix
 - add FixedMatrix::copyFrom for element iterators
 - have fakeValid for every Chunk/Image constructor
 - add optional parameters for prefix/suffix to the MSubject-constructor
 - add "/" operator to PropPath
 - rename swapAlong to flipDim (its clearer)
 - add optional parameter to set minIndexingDim when creating images
 - have TypedChunk line TypedImage
 - have a typed begin()/end() in TypedChunk similar to ValueArray::begin()/end()
 - add reverse operation to spliceDownTo (with dropping of Properties if needed)
 - move transformOrTell/hasOrTell to PropertyMap (make the log-module a template parameter)
 - add basic operations (+,-,*,/) to util::Value
 - export whole interface of Value in PropertyValue
 - add constructor PropertyValue( const ValueReference& ref, bool _needed = false )
 - use a chunk-reference in foreachChunk
 - have an Image-Constructor that accepts const lists (send error if not all chunks are used)
 - set SortedChunkList::equalProps at the first insert (get it from the IO-Plugin)
 
### other todo
  - get hands on non siemens dicom data
  - get hands on data with "DICOM/InPlanePhaseEncodingDirection:COL"

### formats to add
  - analyze
  - mha (https://www.assembla.com/spaces/plus/wiki/Sequence_metafile_format)
  - vtk "STRUCTURED_POINTS" (http://www.vtk.org/VTK/img/file-formats.pdf)