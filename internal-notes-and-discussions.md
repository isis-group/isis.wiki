### Things we can do as soon as support for lenny is dropped
- use FindGit.cmake (from cmake 2.8) to simplify rcs-revision detection
- use spirit v2 (from boost 1.42) to reimplement vistaIO

### Proposed API changes
- change type of parameter dialect in load/write from std::string to istring
- change name of ValuePtr to ValueArray
- rename type_*.{ch}pp files to value_*.{ch}pp - should reduce confusion