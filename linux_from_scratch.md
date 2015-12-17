### set up boost
 - download [[boost|http://sourceforge.net/projects/boost/files/boost/1.60.0/boost_1_60_0.tar.bz2/download]]
 - untar that and run `./bootstrap.sh --without-icu --with-libraries=filesystem,date_time,iostreams`
 - for a static build (recomended)
   - run `./b2 link=static variant=release cxxflags="-fPIC -std=c++11" install` to install it
 - for a shared build
   - run `./b2 link=shared variant=release cxxflags=-std=c++11 install` to install it
 - add "test" above if you want to build the tests 

### set up cmake
 - get [[cmake|http://cmake.org/cmake/resources/software.html]]
 - untar that and run `./configure` there
 - run `make install`

### compile isis
 - download isis [[head|https://github.com/isis-group/isis/tarball/master]] or a recent [[tagged release|https://github.com/isis-group/isis/tags]]
 - run `mkdir isis/build && cd isis/build`
 - run `/usr/local/bin/cmake .. -DBOOST_ROOT=/usr/local -DCMAKE_BUILD_TYPE=release -DISIS_DEBUG_LOG=off`
 - and then run `make install`