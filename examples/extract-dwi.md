# Example for extracting dwi metadata

This Program extracts diffusion directions from a DICOM dataset writes them ordered into a text file and writes the data as analyze.
Of course its not restricted to DICOM or analyze - its just what it was used for.

```c++
#include <iostream>
#include <assert.h>
#include <fstream>
#include <DataStorage/io_application.hpp>

using namespace isis;

int main(int argc, char **argv) {
        data::IOApplication app( "isis diffusion extract", true, true );
        app.parameters["dirs"] = std::string();
        app.parameters["dirs"].setDescription( "the filename to output the diffusion directions in" );
        app.init( argc, argv);
        
        assert(app.images.size()==1);
        data::Image &img=*app.images.front();
        util::FixedVector<size_t,4> size=img.sizeToVector();
        std::string outname=app.parameters["dirs"];
        std::ofstream out(outname.c_str());
        out.exceptions( std::ios::failbit | std::ios::badbit );

        for(int i=0;i<size[3];i++)
        {
                data::Chunk chk=img.getChunk(0,0,0,i);
                out << i << ": ";
                if(chk.hasProperty("diffusionGradient")){
                        util::fvector4 dir=chk.getProperty<util::fvector4>("diffusionGradient");
                        float len=dir.len();
                        dir.norm();
                        out << "B" << len << " " << dir << std::endl;
                } else
                        out << "=========B0============" << std::endl;
        }
        
        app.autowrite(*app.images.front());
}
```
Note that this programm (like the other examples as well) uses a simple CMakeLists.txt like in [[the tutorial|minimal isis application]].
