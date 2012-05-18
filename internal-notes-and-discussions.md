### Things we can do as soon as support for lenny is dropped
- use FindGit.cmake (from cmake 2.8) to simplify rcs-revision detection
- use spirit v2 (from boost 1.42) to reimplement vistaIO

### Proposed API changes
 - use a fully grown timestamp for acquisitionTime
 - add a setGender function like transformOrTell  to FileFormat
 - use Boost.PropertyTree as backend for PropertyMap
 - add a flag to ValueArray storing endianess