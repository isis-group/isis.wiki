## This will cut off slices from the beginning and the end of a volume 

It does it by first splicing the image into slices (```img.spliceDownTo(data::sliceDim);```), getting the list of those slices (```auto chunks=img.copyChunksToVector();```) and deleting the given amount of slices from that list (```chunks.erase(chunks.begin(),chunks.begin()+offset);``` / ```chunks.erase(from,to);```).
It then repacks the remaining slices as a new image an replaces the the original image (```img=data::Image(chunks);```).

```c++

#include <isis/data/io_application.hpp>

using namespace isis;

int main(int argc, char **argv) {
	data::IOApplication app("cut_slices");
	
	app.parameters["cutoff_start"]=0;
	app.parameters["cutoff_end"]=0;

	app.init(argc,argv);
	
	for(auto &img:app.images){
		img.spliceDownTo(data::sliceDim);
		auto chunks=img.copyChunksToVector();
		int offset=app.parameters["cutoff_start"];
		if(app.parameters["cutoff_start"].isParsed()){
			chunks.erase(chunks.begin(),chunks.begin()+offset);
		}
		if(app.parameters["cutoff_end"].isParsed()){
			auto from=chunks.begin()+(int)app.parameters["cutoff_end"]-offset,to=chunks.end();
			chunks.erase(from,to);
		}
		img=data::Image(chunks);
	}
	
	app.autowrite(app.images);
	
	return 0;
}
```
