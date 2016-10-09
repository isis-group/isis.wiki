# Building on Windows (VC14)

## prepare 

### get NuGet

- download nuget.exe from https://dist.nuget.org/index.html and put it in PATH
- run 
```
nuget install zlib
nuget install bzip2
nuget install jsoncpp
nuget install boost_filesystem-vc140
nuget install boost_iostreams-vc140
```


# building on Windows (gcc)

## prepare building 
### get the gcc

Although isis should compile with other compilers as well, wie recommend  gcc 4.2 or newer.
You can get mingw at http://sourceforge.net/projects/mingw/files/MinGW/Base/gcc/Version4/.
Or you just get the QT SDK from http://qt-project.org/downloads, this might get handy later anyway, 
and you get an IDE for free.

### create a building dir

It is up to you where to put your stuff, we suggest a common base directory ``%HOMEPATH%\Documents\Prog``

```console
mkdir %HOMEPATH%\Documents\Prog
```

### get zlib and libbz2 (you will need them for the compressed io proxies)
get the [zlib dev package](http://gnuwin32.sourceforge.net/downlinks/zlib-lib-zip.php) 
and the [bzip dev package](http://gnuwin32.sourceforge.net/downlinks/bzip2-lib-zip.php) and unpack them into ``%HOMEPATH%\Documents\Prog``

You should now have three the directories ``include``, ``lib`` and ``manifest`` inside ``%HOMEPATH%\Documents\Prog``

### building and installing boost

1. dowload [boost](http://sourceforge.net/projects/boost/files/boost/1.49.0/boost_1_49_0.zip/download) and unpack it into ``%HOMEPATH%\Documents\Prog`` as well. This creates a directory ``boost_1_49_0`` there.

2. You'll need the mingw environment varibles to be set for the next steps. If you installed the QT SDK, it did set up a `special` terminal with those variables already set. Use it!

3. inside ``%HOMEPATH%\Documents\Prog\boost_1_49_0`` run

```console
bootstrap mingw
b2.exe --prefix=%HOMEPATH%\Documents\Prog\ --with-filesystem --with-regex --with-date_time --with-iostreams --with-test -sZLIB_INCLUDE="%HOMEPATH%\Documents\Prog\include" -sZLIB_LIBPATH="%HOMEPATH%\Documents\Prog\lib" -sZLIB_BINARY=libz -sBZIP2_INCLUDE="%HOMEPATH%\Documents\Prog\include" -sBZIP2_LIBPATH="%HOMEPATH%\Documents\Prog\lib" -sBZIP2_BINARY=libbz2 variant=release link=static toolset=gcc install
```

This will install the boost libraries filesystem, iostreams, test, regex, system and date_time into ``%HOMEPATH%\Documents\Prog\``

### get cmake

Download and install [cmake](http://www.cmake.org/files/v2.8/cmake-2.8.7-win32-x86.exe).
Also add it to the PATH when asked for and create the desktop icon. This will come handy.

### get isis

Download [isis 0.4.7](https://github.com/isis-group/isis/zipball/release/0.4.7) or the [HEAD](https://github.com/isis-group/isis/zipball/master) and unpack it into ``%HOMEPATH%\Documents\Prog\``.

## building the core library
### cmake based configuration of the isis core library

Inside the unpacked isis directory create a directory ``build``, enter it and run.
```console
cmake -DCMAKE_INCLUDE_PATH=%HOMEPATH%\Documents\Prog\include -DCMAKE_LIBRARY_PATH=%HOMEPATH%\Documents\Prog\lib -DBOOST_ROOT=%HOMEPATH%\Documents\Prog -G "MinGW Makefiles" ..
```
If you want to start over cleanly anytime later delete everything in this directory and repeat this step.

### usefull settings

From now on you can run the cmake GUI using this directory ans build directory to change the build settings. The following might be of some interest:

 - ``CMAKE_BUILD_TYPE`` should be either "release" or "debug". Usualy you'll want "release", use "debug" if you suspect there is a bug in isis (which of course is **very** unlikely :-) ) and you want to debug it
 - ``ISIS_DEBUG_LOG`` enables additional logging code which might be usefull for debugging (be carfull, it makes isis very slow)
 - ``ISIS_BUILD_TESTS`` this creates some command line programs in ``build\tests`` to test specific parts of isis (some test are currently broken)
 - ``ISIS_QT4`` builds the qt4 adapter for isis (you will be asked for the path to the qmake.exe)
 - ``ISIS_IOPLUGIN_...`` builds the plugin used to read/write the specific fileformat (some plugins are enabled by default as they don't have any additional dependencies)

### building isis

run 
```console
mingw32-make.exe install
```
to build and install the isis libraries (and all configured modules/plugins) into ``%HOMEPATH%\Documents\Prog\``

## Notes
- [[http://www.dependencywalker.com/]] might be usefull.
- for Visual C++ builds
  - If you ever get C2589 or any other weird error in code like
`std::numeric_limits<int32_t>::max()` or anything with a `max` or
`min` in it. Throw your chair at Steve Ballmer, tell his developers
that macros are generally a bad thing (especially if those macros are
called "max") and then put a `#define NOMINMAX 1` __before__ any
include in your source. 
  - if you get a symbol conflict error with `MSVCRT` make sure that all components are compiled using the same runtime library (should be multithreaded-dll)