# a minimal isis app

Let us create a minimal isis application which runs from the command line and can read and write images.

Each isis application consists of a `CMakeLists.txt` and at least one c++ source file.


## CMakeLists.txt
```cmake
PROJECT(isis_tutorial)
CMAKE_MINIMUM_REQUIRED(VERSION 2.6)

###########################################################
# find and configure the isis core library
###########################################################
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
   logging level of the core library. So you will not be able to switch off 
   debug logging from the core.

## the source file
```c++
#include <isis/data/io_application.hpp>

using namespace isis;

int main(int argc, char **argv) {
		//define the application (name, enable_input, enable_ouput)
		data::IOApplication app( "isis tutorial", true, true );

		// initialise the application - will automatically load the input data
		app.init( argc, argv, true); // if there is a problem, we just get no images and exit cleanly
		
		for(data::Image &img:app.images){
			// do something usefull
		}

		// write the processed data
		app.autowrite(app.images);
}
```

- `data::IOApplication app( "isis tutorial", true, true );`
  - creates an instance of an IOApplication which defines some default parameters
  - the first `true` means the program should expect input data (and therefore have the parameter `-in`)
  - the second `true` means the program should expect to write data (and therefore have the parameter `-out`)
- `app.init( argc, argv, true);`
  - initialises the application and parses the parameters within the given `argc`/`argv`
  - because we said that the application should read image data, it will try to do that using the path hopefully given with the `-in` parameter
  - if that fails the application will terminate gracefully because we said so with the `true` in this command
  - it will also terminate with a short "help"-text if any needed parameter was found missing (`-in` and `-out` in our case)
- `for(data::Image &img:app.images){}`
  - will go through all loaded images as `img`
- `app.autowrite(app.images);`
  - will write the images we just got to a file/path given my the `-out` parameter
  - remember, if there was no `-out` given, the `init` would have had terminated the program already

## compiling

In order to compile the program you will have to generate the Makefile before.
This is done using "cmake". There is a package available in most linux/unix distributions, 
and it can also be downloaded from [the projects website](http://cmake.org/cmake/resources/software.html) .
(the debian-packages are `cmake` and `cmake-curses-gui`)

Assuming you're currently in your source directory, the cmake-command would be something like this:	

```console
mkdir build
cd build
cmake .. -DISIS_DIR=/usr/local/share/isis/cmake -DCMAKE_BUILD_TYPE=debug
```

The parameters are:

* `..` 
    - tells cmake that the sources for this compile are in the directory above
    - we recommend to do the build in another path then the source path (makes it easier to completely reset the build) and a sub-directory `build` is the common way to do so.
    - this parameter is mandatory for the first run of cmake in an empty directory
* `-DISIS_DIR=/usr/local/share/isis/cmake`
    - tells cmake to search for the isis-configuration in the given directory
    - if your isis-configuration is installed in the default path (`/usr/share/isis/cmake` for linux) you can skip that parameter
* `-DCMAKE_BUILD_TYPE=debug`
    - tells cmake to do a debug-build (which should be good for now)
    - if you skip that the build-type it will not be set (the build will neither have debug information nor any optimisation)

You can change that and many more using `ccmake .` in your build directory. That should start (if its installed) an ncurses based GUI where all parameters for this build can be set interactively.

After that you can run a normal `make` to do the actual compiling.

## conclusion

Ok, this may look a bit scantly. Apparently it does nothing (useful). Nothing but loading an image and than writing exactly the same image. But actually it does a lot.
 
The loading (inside `app.init( argc, argv, true);` as well as the writing (`app.autowrite(app.images);`) will detect the file format of the given files from the file name's suffix). And they will select the correct plug-in to read/write the image.

So what we have here, is a simple but fully functional converter.
It reads an image from any supported file format and then writes that image into another (or the same) supported file format.
Which also means its the base for any program processing MRI data, as they all have to read and write data.

