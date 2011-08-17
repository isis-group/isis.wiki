# building on Windows

## building the core library
### building and installing boost

1. dowload and upack [boost 1.35](http://sourceforge.net/project/showfiles.php?group_id=7586&package_id=8041) or newer
2. run the following there 

```console
bootstrap
.\bjam --with-filesystem --with-regex --with-system --with-date_time --with-test --with-serialization link=static threading=single,multi install
```

This will install the boost libraries filesystem, regex, system and date_time into `C:\Boost`

### cmake based configuration of the isis core library

Add the following entries in the cmake configuration dialog __before__
the first configuration run

 - `BOOST_INCLUDEDIR=C:/Boost/include/boost-1_35` (note the uppercase BOOST)
 - `BOOST_LIBRARYDIR=C:/Boost/lib` (note the uppercase BOOST)
 - `Boost_USE_STATIC_LIBS=TRUE`
 - `Boost_DEBUG=TRUE`
 - `ISIS_BUILD_DYNAMIC=FALSE` (dll-build does not work yet)
 - `ISIS_BUILD_STATIC=TRUE` (dll-build does not work yet)

## building the tests

The tests use the boost test framework which wasn't configured when you built the core. So you have to do the boost config again. Which means in the cmake-config of the tests (in isis/tests) you have to set the following __before__
the first configuration run

 - `BOOST_INCLUDEDIR=C:/Boost/include/boost-1_35` (note the uppercase BOOST)
 - `BOOST_LIBRARYDIR=C:/Boost/lib` (note the uppercase BOOST)
 - `Boost_USE_STATIC_LIBS=TRUE`
 - `Boost_DEBUG=TRUE`

Then after a successfull configuration, generate, open the solution file ISIS_TESTSUITE in VStudio and try to compile some tests.

## building the plugins

Like every programm which uses the isis-core library, the plugins have to be configured with cmake.
And that needs the `ISIS_DIR`-Path to be set to the directory where `ISISConfig.cmake` is.
So:

1. run cmake on the source-dir `lib/ImageIO`
2. set `ISIS_DIR` in needed
3. disable every plugin except the NULL plugin (for now)
4. generate the solution for VStudio and try to compile it (as the null-plugin has no external dependancy this should work)

### the gz-proxy

1. build a static zlib
    1. get [zlib125](http://prdownloads.sourceforge.net/libpng/zlib125.zip?download) or newer and unzip that
    2. in `zlib-1.2.5\contrib\masmx86` run `bld_ml32.bat` (this will need `ml` to be in the `PATH`, so run it in the command shell of visual studio)
    3. open `zlib-1.2.5\contrib\vstudio\vc10\zlibvc.sln`
    4. in VStudio make sure you use the the same runtime-library as isis does (multithreaded-DLL by default) and compile zlibstat
2. build the gz proxy
    1. in the cmake-configuration of `lib/ImageIO` enable the gz_proxy
    2. run the configuration (this will probably complain about missing `INCPATH_GZIP` and `LIB_Z`
    3. set `INCPATH_GZIP` to `zlib-1.2.5` and `LIB_Z` to `zlib-1.2.5/contrib/vstudio/vc10/x86/ZlibStatRelease/zlibstat.lib` (which you just built)
    4. now configuration and generation should be successfull
    5. open `ISIS_IMAGE_IO.sln` and build `isisImageFormat_gz_proxy`

## Notes
- [[http://www.dependencywalker.com/]] might be usefull.
- If you ever get C2589 or any other weird error in code like
`std::numeric_limits<int32_t>::max()` or anything with a `max` or
`min` in it. Throw your chair at Steve Ballmer, tell his developers
that macros are generally a bad thing (especially if those macros are
called "max") and then put a `#define NOMINMAX 1` __before__ any
include in your source. 
- if you get an symbol conflict error with `MSVCRT` make sure that all components are compiled using the same runtime library (should be multithreaded-dll)
