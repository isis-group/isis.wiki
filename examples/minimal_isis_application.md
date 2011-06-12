# a minimal isis app

Let us create a minimal isis application which runs from the command
line and can read and write images.

Each isis application consists of a `CMakeLists.txt` and at least one
c++ source file.


## CMakeLists.txt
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

## the source file
```c++
#include <DataStorage/io_application.hpp>

using namespace isis;

int main(int argc, char **argv) {
        //define the application (name, enable_input, enable_ouput)
        data::IOApplication app( "isis tutorial", true, true );

        // initialize the application - will automatically load the input data
        app.init( argc, argv, true); // if there is a problem, we just get no images and exit cleanly

        // get the first image from the loaded input data
        data::Image img=app.fetchImage();

        // write the Data
        app.autowrite(img);
}
```

- `data::IOApplication app( "isis tutorial", true, true );`
  - creates an instance of an IOApplication which defines some default parameters
  - the first `true` means the program should be able to read data (and therefore have the parameter `-in`)
  - the second `true` means the program should be able to write data (and therefore have the parameter `-out`)
- `app.init( argc, argv, true);`
  - initializes the application ans parses the parameters within the given `argc`/`argv`
  - because we said that the application should read image data, it will try to do that using the path hopefully given with the `-in` parameter
  - if that fails the application will terminate gracefully because we said so with the `true` in this command
  - if will also terminate with a short "help"-text if any needed parameter was found missing (`-in` and `-out` in our case)
- `data::Image img=app.fetchImage();`
  - will fetch the first image from the stack of loaded images and put it into `img`
- `app.autowrite(img);`
  - will write the image we just got to a file/path given my the `-out` parameter
  - remember, if there was no `-out` given, the `init` would have had terminated the program already

## conclusion

Ok, this may look a bit scantly. Apparently it does nothing. Nothing
but loading an image and than writing exactly the same image. But
actually it does a lot.
 

The loading (inside `app.init( argc, argv, true);` as well as the
writing (`app.autowrite(img);`) will detect the fileformat of the
given files from the filename's suffix). And they will select the
correct plugin to read/write the image.


So what we have here, is a simple but fully functional converter.
It reads an image from any supported fileformat and then writes that
image into another (or the same) supported fileformat.

