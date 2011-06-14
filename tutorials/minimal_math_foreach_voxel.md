# basic math on voxel data (functor version)

So our previous example was needlessly slow because we seperately asked the image for every single voxel and the system checked the coordinates for each of this requests.

This is a bit cumbersome. We just wanted to do our clamping on all the voxels. We actually didn't care for the size of the image. 
We only asked the image for it so we can immediately feed that back into the `voxel` function inside our four loops. Which as well would be superfluous if we could just say "for each voxel do ...".

Actually we can. The function `Image::foreachVoxel` simply applies a given functor on each voxel the image has. 

## defining a voxel operation functor

For the beginnig, we need a functor. `Image::foreachVoxel` accepts functors with the base `data::VoxelOp`. So lets create one.


```c++
class Threshold:public data::VoxelOp<unsigned short>{
	unsigned short thres;
public:
	bool operator()(unsigned short &vox, const util::FixedVector<size_t, 4> &/*pos*/)
	{
		if(vox>thres)
			vox=thres;
	}
	Threshold(unsigned short threshold):thres(threshold){}
};
```

- defines a functor class `Threshold` derived from data::VoxelOp<unsigned short> with our threshold as payload
- again here we **have** to specify the datatype to be able to do the math
  - for that reason `data::VoxelOp` is a template class 
- `bool operator()(unsigned short &vox, const util::FixedVector<size_t, 4> &/*pos*/)` overrides the corresponding pure virtual operator-function in the base class
  - you can not instantiate any functor based on `data::VoxelOp` without doing so (and it would be useless, then)
- this function will then be called for each voxel in the image - thats where we do our math
  - we get parameters `vox` and `pos` which represent the value and the coordinates of the current voxel
  - the voxel value parameter `vox` is a reference, so we can also change the values in the image (which we do)
  - the parameter pos is commented out because we dont need it this time (its declaration has to be there to keep the signature of the function)
- the code inside is pretty simple
  - check, if the voxel value is bigger than `thres` (our payload, we still have to set)
  - and if it is, just change it to have the value of that `thres`
- the constructor is just there to initialize `thres` with the desired threshold value
  - of course you could also make `thres` a public member, skip the definition of a constructor and set it from outside.

## use the functor instead of the for loops

Ok now we can get rid of the four loops from before and the `size` variable we needed to do the loops.
Replace it by 

```c++
Threshold doThres(app.parameters["thres"]->as<unsigned short>());
img.foreachVoxel<unsigned short>(doThres);
```

- creates a functor object from the class we defined and initilaises its `thres` payload directly from the `-thres` parameter
- calls `foreachVoxel` on the image using this functor object
  - so our `operator()(unsigned short &vox, const util::FixedVector<size_t, 4> &/*pos*/)` above is called for each voxel of the image

Thats it. Just don't forget to save the changed image...

```c++
app.autowrite(img);
```

## the complete source code

Here again, how the complete program should look like:

```c++
#include <DataStorage/io_application.hpp>

using namespace isis;

class Threshold:public data::VoxelOp<unsigned short>{
	unsigned short thres;
public:
	bool operator()(unsigned short &vox, const util::FixedVector<size_t, 4> &/*pos*/)
	{
		if(vox>thres)
			vox=thres;
	}
	Threshold(unsigned short threshold):thres(threshold){}
};

int main(int argc, char **argv) {
	//define the application (name, enable_input, enable_ouput)
	data::IOApplication app( "isis tutorial", true, true );

	app.parameters["thres"]=100;
	app.parameters["thres"].setDescription("Threshold to clamp values to");

	// initialize the application - will automatically load the input data
	app.init( argc, argv, true); // if there is a problem, we just get no images and exit cleanly
	data::TypedImage<unsigned short> img=app.fetchImage();

	Threshold doThres(app.parameters["thres"]->as<unsigned short>());
	img.foreachVoxel<unsigned short>(doThres);
	
	app.autowrite(img);
}
```

## conclusion

While this program is actually not shorter than the one before, it is clearer and less error prone. For example you can't srcew the coordinates simply because there are none.

And it is faster. First, less computations are necessary to access the voxels because the system can make assumptions about their processing order. 
And, second no coordinate/boundary check is needed, because none are used to access the voxels.


