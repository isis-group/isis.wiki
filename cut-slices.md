```c++

#include <isis/data/io_application.hpp>

using namespace isis;

int main(int argc, char **argv) {
	data::IOApplication app("kerrin_reslice");
	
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