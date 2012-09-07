### set up boost
 - download [[boost 1.49|http://sourceforge.net/projects/boost/files/boost/1.49.0/]]
   - newer versions are currently not supportet because that would break compatibility with debian stable
 - untar that and run `./bootstrap.sh --without-icu --with-libraries=filesystem,regex,system,date_time,iostreams`
 - add "python" there if you want to use the python interface
 - for a static build (recomended)
   - on a 64bit machine edit project-config.jam and replace `using gcc ;` by  `using gcc : : : <cxxflags>-fPIC ;` if you intend to use the static BOOST libraries.
   - run `./b2 link=static variant=release install` to install it
 - for a shared build
   - add "test" above if you want to build the tests (testing is only supportet on shared builds)
   - run `./b2 link=shared variant=release install` to install it

### set up cmake
 - get [[cmake|http://cmake.org/cmake/resources/software.html]]
 - untar that and run `./configure` there
 - run `make install`

### compile isis
 - download isis [[head|https://github.com/isis-group/isis/tarball/master]] or a recent [[tagged release|https://github.com/isis-group/isis/tags]]
 - run `mkdir isis/build && cd isis/build`
 - run `/usr/local/bin/cmake .. -DBoost_INCLUDE_DIR=/usr/local/include -DCMAKE_BUILD_TYPE=release -DISIS_DEBUG_LOG=off`
 - and then run `make install`