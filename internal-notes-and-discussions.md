### Things we can do as soon as support for lenny is dropped
- use FindGit.cmake (from cmake 2.8) to simplify rcs-revision detection

### Proposed API changes
 - use a fully grown timestamp for acquisitionTime
 - use Boost.PropertyTree as backend for PropertyMap
 - add a flag to ValueArray storing endianess