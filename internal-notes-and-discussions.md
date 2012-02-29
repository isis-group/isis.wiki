### Things we can do as soon as support for lenny is dropped
- use FindGit.cmake (from cmake 2.8) to simplify rcs-revision detection
- use spirit v2 (from boost 1.42) to reimplement vistaIO

### Proposed API changes
- add a function to copy/convert images into ValuePtr's
- change type of parameter dialect in load/write from std::string to istring