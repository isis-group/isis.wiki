# Example averaging voxels based on a mask and a threshold

This computes the average (and number) quantity of the voxels of a z-map which are within a mask.

```c++
#include <DataStorage/io_application.hpp>
#include <DataStorage/io_factory.hpp>

using namespace isis;

template<typename T> class Op:public data::VoxelOp<T>{
	const data::TypedImage<uint8_t> &mask;
	uint8_t maskval;
	T thresh;
	float avg_sum;
public:
	size_t count;
	Op(const data::TypedImage<uint8_t> &_mask,uint8_t _maskval,T _thresh):mask(_mask),maskval(_maskval),thresh(_thresh),count(0),avg_sum(0){};
	bool operator()(T& vox, const isis::util::FixedVector< size_t, 4 >& pos){
		//accumulate all voxels which are with in the mask and are greater or equal to the threshold
		if(vox>=thresh && mask.voxel<uint8_t>(pos[0],pos[1],pos[2])==maskval){
				count++;
				avg_sum+=vox;
		}
		return true;
	}
	float getAvg(){
		return avg_sum/float(count);		
	}
};


int main(int argc, char **argv) {
	//define the application (name, enable_input, enable_ouput)
	data::IOApplication app( "isis tutorial", true,false);

	app.parameters["mask"]=std::string();
	app.parameters["mask"].setDescription("The mask image (must be of the same size as the image)");
	
	app.parameters["mval"]=(uint8_t)59.;
	app.parameters["mval"].setDescription("The mask value to be used");
	
	app.parameters["thresh"]=(float)1.;
	app.parameters["thresh"].needed()=false;
	app.parameters["thresh"].setDescription("Threshold for z-value to be considered");;

	// initialize the application - will automatically load the input data
	app.init( argc, argv, true); // if there is a problem, we just get no images and exit cleanly

	// get the first image from the loaded input data
	data::TypedImage<float> img=app.fetchImage();
	std::cout << "Image of size " << img.getSizeAsString() << " loaded" << std::endl;

	// manually load the mask from the file given via parameter mask
	data::TypedImage<uint8_t> mask=data::IOFactory::load(app.parameters["mask"]).front();
	std::cout << "Mask of size " << mask.getSizeAsString() << " loaded" << std::endl;

	if(mask.getSizeAsVector() != img.getSizeAsVector()){
		std::cerr << "The mask has not the same size as the image, aborting ..." << std::endl;
		exit(-1);
	}

	Op<float> op(mask,app.parameters["mval"],app.parameters["thresh"]);
	size_t count= img.foreachVoxel(op);

	std::cout << "Found " << op.count << " voxels. Their average is " << op.getAvg() << std::endl;
}
```

Note that this programm (like the other examples as well) uses a simple CMakeLists.txt like in [[the tutorial|minimal_isis_application]].
