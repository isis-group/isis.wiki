Ok, lets do something more than nothing. Lets threshold an image. 

Go back to your code from the first example, keep the CMakeLists.txt and start in the `main`-function.

```c++
data::IOApplication app( "isis tutorial");
```

* this time we skip the to `true`s, they're default anyway
  * so, again our program will read an image in and write an resulting image out

Then we need a program parameter to get the threshold:
```c++
app.parameters["thres"]=55;
app.parameters["thres"].setDescription("Threshold to clamp values to");
```

* will create a command line parameter `-thres`
* the default value will be 55
* as this parameter is initialized with a integer value its expected type will be double
  * anything which can not be interpreted as `int` will be rejected and the program will abort
* the description "Threshold to clamp values to" will be used to explain the parameter if the help for the program is displayed


```c++
app.init(argc,argv);
```

* as always initialize the program and parse the parameters 
* again, if something is wrong the program will terminate here
  * if some parameter is missing `-in`/`-out` as well as our `-thres`
  * the parsing of some parameter failed (eg. you said `-thres 0.5`)
  * inf the reading of the file given for `-in` failed for any reason
* so below this, you can assume that at least one image was loaded and all needed parameters where parsed

Now we need the image, we hopefully loaded. And this case we need to be certain of the datatype of its voxels.
```c++
data::TypedImage<unsigned short> img=app.fetchImage();
```

* Again get the first image from the list of red images.
* This time make sure its voxeldata is `unsigned short`.
  * If the voxeldata already is `unsigned short` (aka. the datatype of the image in the loaded file was `unsigned short`) nothing happens.
  * If the voxeldata is not yet of this type, the conversion is automatically done in the assignment.
* However, now we know that all voxels of the image are of the type `unsigned short`. We will need that later.

