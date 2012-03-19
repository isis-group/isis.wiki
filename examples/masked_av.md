# Example averaging voxels based on a mask and a threshold

This computes the average (and number) quantity of the voxels of a z-map which are within a mask.

```c++
#include <DataStorage/io_application.hpp>
#include <DataStorage/io_factory.hpp>

using namespace isis;

template<typename T> class Op:public data::VoxelOp<T>{
    const data::TypedImage<uint8_t> &mask;
    float avg_sum;
public:
    size_t count;
    Op(const data::TypedImage<uint8_t> &_mask):mask(_mask),count(0),avg_sum(0){};
    bool operator()(T &vox, const util::vector4<size_t> &pos ){
        //accumulate all voxels which are with in the mask and are greater or equal to the threshold
        if(mask.voxel<uint8_t>(pos[0],pos[1],pos[2])!=0){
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

    // add input for the mask
    app.addInput(app.parameters,true,"_mask"," of the mask");
    
    // initialize the application - will automatically load the input data
    app.init( argc, argv, true); // if there is a problem, we just get no images and exit cleanly


    // load the mask from the file given via input "_mask"
    std::list<data::Image> masks;
    app.autoload(app.parameters,masks,true,"_mask");
    data::TypedImage<uint8_t> mask=masks.front(); // we just take the first image 
    std::cout << "Mask of size " << mask.getSizeAsString() << " loaded" << std::endl;
    
    // iterate over the loaded input data
    BOOST_FOREACH(data::TypedImage<float> img,app.images){
        std::cout << "Image of size " << img.getSizeAsString() << " loaded" << std::endl;
        if(mask.getSizeAsVector() != img.getSizeAsVector()){
            std::cerr << "The mask has not the same size as the image, skipping ..." << std::endl;
        } else {
            Op<float> op(mask);
            size_t count= img.foreachVoxel(op);
            std::cout << "Found " << op.count << " voxels. Their average is " << op.getAvg() << std::endl;
        }
    }
}
```

Note that this programm (like the other examples as well) uses a simple CMakeLists.txt like in [[the tutorial|minimal_isis_application]].
