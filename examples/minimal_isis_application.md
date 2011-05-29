a minimal isis app
==========

A minimal isis application consists of a `CMakeLists.txt`file and at least one c++ source file.

CMakeLists.txt
----------
```cmake
PROJECT(isis_tutorial)
CMAKE_MINIMUM_REQUIRED(VERSION 2.6)

###########################################################
# find and configure the isis core library
###########################################################
SET(ISIS_DIR /usr/share/isis/cmake CACHE PATH "The directory where the FindIsis.cmake script is located.")
FIND_PACKAGE(ISIS REQUIRED)
INCLUDE_DIRECTORIES(${ISIS_INCLUDE_DIRS})

###############################################################################
# add global options
###############################################################################
ADD_DEFINITIONS(-D_ENABLE_LOG=1)
ADD_DEFINITIONS(-D_ENABLE_DEBUG=1)

###############################################################################
# add a target
###############################################################################
add_executable(isis_tutorial isis_tutorial.cpp)
target_link_libraries(isis_tutorial ${ISIS_LIB} ${ISIS_LIB_DEPENDS})
```

 - `ADD_DEFINITIONS(-D_ENABLE_LOG=1)` and `ADD_DEFINITIONS(-D_ENABLE_DEBUG=1)` enables the normal and the debug logging respectively. 
   - Note that this also affects which of the logging of the core
   library you can control. So, if `_ENABLE_DEBUG` is set to `0` here
   (but was `1` when compiling the core library), you cannot set the debug
   logging level of the core library there. So you will not be able to switch off 
   debug logging from the core.

the source file
----------
```c++
#include <DataStorage/io_application.hpp>

using namespace isis;

int main(int argc, char **argv) {
        //define the application (name, enable_input, enable_ouput)
        data::IOApplication app( "isis tutorial", true, true );

        // initialize the application - will automatically load the input data
        app.init( argc, argv); // if there is a problem, we just get no images and exit cleanly

        // get the first image from the loaded input data
        data::Image img=app.fetchImageAs<uint16_t>();

        //do "things" to it
        //.....
        
        // write the modified Data
        app.autowrite(img);
}
```
