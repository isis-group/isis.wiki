### Things we can do as soon as support for lenny is dropped
- use FindGit.cmake (from cmake 2.8) to simplify rcs-revision detection
- use spirit v2 (from boost 1.42) to reimplement vistaIO

### Proposed API changes
- move Value(Ptr)Base from _internal to util/base namespace to make usage more handy
- add a static function ChunkBase::createByID to create Chunks of a type selected at runtime 
(like ValuePtrBase::createByID for ValuePtr)
- Image::getBytesPerVoxel is error prone - should be removed
- Image::copyToMemChunk is missleading, because ist not copying into an existing memchunk 
  - maybe rename it to copyAsMemChunk
- add a function to copy/convert images into ValuePtr's
- change type of parameter dialect in load/write from std::string to istring