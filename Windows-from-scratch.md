building and installing boost
----------
 - dowload and upack
   [[boost 1.35|http://sourceforge.net/project/showfiles.php?group_id=7586&package_id=8041]]
   or newer
 - run the following there 
```console
bootstrap
.\bjam --with-filesystem --with-regex --with-system --with-date_time --with-test --with-serialization link=static threading=single,multi install
```

This will install the boost libraries filesystem, regex, system and date_time into `C:\Boost`

cmake based configuration of the isis core library
----------

Add the following entries in the cmake configuration dialog __before__
the first configuration run

 - `BOOST_INCLUDEDIR=C:/Boost/include/boost-1_35` (note the uppercase BOOST)
 - `BOOST_LIBRARYDIR=C:/Boost/lib` (note the uppercase BOOST)
 - `Boost_USE_STATIC_LIBS=TRUE`
 - `Boost_DEBUG=TRUE`
 - `BUILD_SHARED_LIBS=FALSE` (dll-build does not work yet)

You will have to manually copy the plugins into your build
directory. And only the plugins of the same build config as the
application will work. 

## Notes
- [[http://www.dependencywalker.com/]] might be usefull.
- If you ever get C2589 or any other weird error in code like
`std::numeric_limits<int32_t>::max()` or anything with a `max` or
`min` in it. Throw your chair at Steve Ballmer, tell his developers
that macros are generally a bad thing (especially if those macros are
called "max") and then put a `#define NOMINMAX 1` __before__ any
include in your source. 
