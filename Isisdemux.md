# Remove volumes from a timeseries

```c++
#include <DataStorage/io_application.hpp>

using namespace isis;

class Selector : public data::ChunkOp{
	const data::Image &src;
	int start,end,step;
public:
	Selector(const data::Image &_src,int _start,int _end,int _step):src(_src),start(_start),end(_end),step(_step){}
	std::list<data::Chunk> newChunks;
	virtual bool operator()(data::Chunk &ch , isis::util::vector4< long unsigned int > posInImage){
		if(posInImage[data::timeDim]>=start && posInImage[data::timeDim]<=end){
			if(((posInImage[data::timeDim]-start)%step)==0){
				ch.join(src);
				newChunks.push_back(ch);
			}
		}
	}
};


int main(int argc, char **argv) {
	//define the application (name, enable_input, enable_ouput)
	data::IOApplication app( "isis demux", true, true );

	app.parameters["start"]=(unsigned int)0;
	app.parameters["start"].needed()=false;
	app.parameters["start"].setDescription("first volume to include in the result");
	
	app.parameters["end"]=std::numeric_limits< unsigned int >::max();
	app.parameters["end"].needed()=false;
	app.parameters["end"].setDescription("last volume to include in the result");
	
	app.parameters["step"]=(unsigned int)1;
	app.parameters["step"].needed()=false;
	app.parameters["step"].setDescription("stepsize for including volumes (2 will exclude every second volume)");
	
	// initialize the application - will automatically load the input data
	app.init( argc, argv, true); // if there is a problem, we just get no images and exit cleanly
	std::list<data::Image> newImages;

	unsigned int start=app.parameters["start"].as<unsigned int>();
	unsigned int step=app.parameters["step"].as<unsigned int>();
	
	// get the first image from the loaded input data
	BOOST_FOREACH(data::Image &img,app.images){
		unsigned int end=app.parameters["end"].as<unsigned int>();
		util::vector4<size_t> size=img.getSizeAsVector();
		
		if(end>=size[data::timeDim])end=size[data::timeDim]-1;

		std::cout << "Splicing " << size << "-image from " << start << " to " << end  << " using stepsize " << step << std::endl;
		
		img.spliceDownTo(data::timeDim);
		Selector sel(img,start,end,step);
		img.foreachChunk(sel);
		newImages.push_back(data::Image(sel.newChunks));
	}

	// do some (usefull) things :-)

	// write the modified Data
	app.autowrite(newImages);
}
```