# basic math on voxel data (iterator version)

So our previous example was needlessly slow because we separately asked the image for every single voxel and the system checked the coordinates for each of this requests.

This is a  bit cumbersome. We just wanted to clamp  all the voxels. We actually didn't  care for the  size of the  image.  We only  asked the image for it  to immediately feed that back  into the `voxel` function inside our for loops.  Which as well would be superfluous if we could just say "for each voxel do ...".


Actually we  can. The Images are iterable, which means we can directly use ```for``` to iterate through their voxels.

## iterate through an image

Ok, first lets get rid of the three inner loops from the naive math example. We also will not need the boundaries for those loops anymore. So we won't have to ask for the images size.
The only loop left should be the one going through the loaded images and pushing them into the results list:

```c++
while(!app.images.empty()){ // as long as there are images in the input pipe
	data::TypedImage<unsigned short> img=app.fetchImage(); // fetch them as specific type
	
	result.push_back(img);
}
```
- notice that we still use ```data::TypedImage<unsigned short>``` as we still need the voxels to have a specific data type in order to do proper math with them

OK, now our more elegant iteration across all voxels in the image:
```c++
for(unsigned short &v:img){
	if(v>thres)v=thres;
}
```
Thats pretty much it. 

Just keep in mind that only ```TypedImage``` will iterate through "proper" values. You can have type-less images (aka ```Image```) but those will iterate through an adapter type which does type conversion each time you access it. Which is error-prone and slow. So don't do that unless you really need to.

The rest of the program can remain as it is. Make sure you store the ```result``` and you're done.

## the complete source code

Here again, the complete program:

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
		
		for(unsigned short &v:img){
			if(v>thres)v=thres;
		}
		
		result.push_back(img);
	}

	// write the modified Data
	app.autowrite(result);
}
```

## conclusion

This program is not just shorter than the one before, it is also clearer and less error prone. For example  you  can't  screw  the coordinates simply because there are none.

And it's faster. 

1. less computations are necessary to access the voxels because the system can make assumptions about their processing order. 
1. no coordinate/boundary check is needed, because none are used to access the voxels.

The downside is, that you won't be able to exclude voxels from the computation using their coordinates.
