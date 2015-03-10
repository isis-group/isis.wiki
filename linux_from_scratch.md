### set up boost
 - download [[boost|http://sourceforge.net/projects/boost/files/boost/1.57.0/boost_1_57_0.tar.bz2/download]]
 - untar that and run `./bootstrap.sh --without-icu --with-libraries=filesystem,regex,date_time,iostreams`
 - for a static build (recomended)
   - on a 64bit machine edit project-config.jam and replace `using gcc ;` by  `using gcc : : : <cxxflags>-fPIC ;`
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
 - run `/usr/local/bin/cmake .. -DBOOST_ROOT=/usr/local -DCMAKE_BUILD_TYPE=release -DISIS_DEBUG_LOG=off`
 - and then run `make install`