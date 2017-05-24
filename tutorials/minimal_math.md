# basic math on voxel data (naive version)

OK, lets do something more than nothing. Lets clamp an image.
(So, for every voxel having a value above a specific threshold value, assign the threshold value.)

## the CMakeLists.txt

You can stick the one from the first tutorial. But of course you could change the project name an the program name if you like.

## the source

You can also copy that. Just clear everything inside the `main` function. We're going to redo that...

First we need to _create_ the application for later usage.

```c++
data::IOApplication app( "isis math tutorial");
```

* this time we skip the to `true`s, they're default anyway
  * so, again our program will expect to read an image in and write an resulting image out
  * and again it will have `-in` and `-out` along with some other general parameters

Next, we need an additional program parameter to get the threshold:

```c++
app.parameters["thres"]=100;
app.parameters["thres"].setDescription("Threshold to clamp values to");
```

* this will create a command line parameter `-thres`
* the default value will be 100
  * yes, we have an default although the value will be needed to be set by the user, we just need it to define the type of this parameter
* as this parameter is initialised with a integer value its expected type will be int
  * anything which can not be interpreted as `int` will be rejected and the program will abort
* the description "Threshold to clamp values to" will be used to explain the parameter if the help for the program is displayed

OK, now (as always) initialise the program and parse the parameters:

```c++
app.init(argc,argv);
const unsigned short thres=app.parameters["thres"]->as<unsigned short>();
```

* again, if something is wrong the program will terminate here
  * if some parameter is missing `-in`/`-out` as well as our `-thres`
  * the parsing of some parameter failed (eg. you said `-thres 0.5`)
  * if the reading of the file given for `-in` failed for any reason
* so below this, you can assume that at least one image was loaded and all needed parameters where parsed
* we also get the value given to `-thres` as `unsigned short` and store it in the constant `thres`
  * note that we use `-thres` as `unsigned short` although the parameter was set as `int` implicitly
  * this could cause some trouble (aka "runtime error") if, for example someone gives `-1` for `-thres`
  * you can work around that by explicitly defining the type of the parameter (`app.parameters["thres"]=(unsigned short)100;`)
  
This time we are not going to work directly on the list of loaded images. So the last preparation we have to do, is a list for the resulting images:

```c++
std::list<data::Image> result;
```

Now, again, lets iterate through the images we hopefully loaded. As mentioned, this time we will extract images from the list instead of working on it directly:

```c++
while(!app.images.empty()){ // as long as there are images in the input pipe
	data::TypedImage<unsigned short> img=app.fetchImage(); // fetch them as specific type
}
```

* the while block will continue as long as the list of loaded images is not empty
* the ```fetchImage``` will extract an image from that list and the assignment to TypedImage will assertain its type
    * if the voxel data of the extracted already is `unsigned short` (aka. the data type of the image in the loaded file was `unsigned short`) nothing happens
    * if the voxel data is not yet of this type, the conversion is automatically done in the extraction
* however, now we know that all voxels of the image are of the type `unsigned short` (we will need that later)

Now, inside this loop, to iterate through the voxels of the image, we need to know its size:

```c++
util::vector4<size_t> size=img.getSizeAsVector();
```

* will get a four-dimensional vector describing the size of the image
    * `size[0]` would be the number of rows the image has and `size[3]` the number of timesteps (volumes).
* note, that no size can be less than `1`, because then there would be no image
    * an image without timesteps, actually has exactly *one* timestep
    
.. and a loop doing the iteration:

```c++
for(size_t t=0;t<size[3];t++){
	for(size_t z=0;z<size[2];z++){
		for(size_t y=0;y<size[1];y++){
			for(size_t x=0;x<size[0];x++)
			;
		}
	}
}
```

* well, this is as ordinary as it looks (hence the name "naive version")
* it just iterates through all for dimensions of the image
  * and does nothing for now ...


We need something to access the voxels inside the loop and change their values if needed:

```c++
if(img.voxel<unsigned short>(x,y,z,t)>thres)
	img.voxel<unsigned short>(x,y,z,t)=thres;
```

* this checks, if the voxel at the coordinates x:y:z:t if greater than our threshold
* and if that's the case it (re)sets the voxel value to that threshold
    * note that you can assign to `voxel<unsigned short>(x,y,z,t)` as it returns a reference to the voxel value
* this is the place where we need to be sure about the data type of the voxels because calling `voxel` with the wrong type will result in an runtime error
* you'll also get an runtime error if you try to access voxels (coordinates) outside the image
* you'll also get an error messages about these problems through the logging system if `_ENABLE_DEBUG` was set at compile time (as it is in our CMakeLists.txt)
    * so feel free to try it - do `voxel<float>` or `voxel<unsigned short>(999,999,999,999)` if you like
  

Now that we have modified our extracted image, we just have to store that in our prepared results list (remember, we are still in the outer ```while```-loop):
```c++
result.push_back(img);
```

Ok thats it. We can close the last loop, and store our results with:
```c++
app.autowrite(result);
```
* just like before that will store the images to the file given to `-out`
* note that this will store `unsigned short`-images regardless of the type the input file had
* if you need another type, you can enforce it by using the `-repn` parameter every "IOApplication" has


## conclusion

Here again the complete source code:

```c++
#include <isis/data/io_application.hpp>

using namespace isis;

int main(int argc, char **argv) {
	//define the application (name, enable_input, enable_ouput)
	data::IOApplication app( "isis math tutorial", true, true );

	app.parameters["thres"]=100;
	app.parameters["thres"].setDescription("Threshold to clamp values to");

	// initialize the application - will automatically load the input data
	app.init( argc, argv, true); // if there is a problem, we just get no images and exit cleanly
	const unsigned short thres=app.parameters["thres"].as<unsigned short>();
	
	std::list<data::Image> result;

	while(!app.images.empty()){ // as long as there are images in the input pipe
		data::TypedImage<unsigned short> img=app.fetchImage(); // fetch them as specific type
		util::vector4<size_t> size=img.getSizeAsVector();

		for(size_t t=0;t<size[3];t++){
			for(size_t z=0;z<size[2];z++){
				for(size_t y=0;y<size[1];y++){
					for(size_t x=0;x<size[0];x++)
						if(img.voxel<unsigned short>(x,y,z,t)>thres)
							img.voxel<unsigned short>(x,y,z,t)=thres;
				}
			}
		}
		
		result.push_back(img);
	}

	// write the modified Data
	app.autowrite(result);
}
```

You may notice that the program is pretty slow. That is mainly because we manually access every single voxel in the image which needs some additional computations to be done internally.
Also, if `_ENABLE_DEBUG` was set at compile time (as it is in our CMakeLists.txt) the boundary check mentioned above will be done each time we do `voxel`.

  
