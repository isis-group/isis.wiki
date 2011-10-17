# a minimal isis app in python

Let us create a minimal isis python application which runs from the command
line and can read and write images.

## the source file
```python
import isis.data
import sys

#define the application (name, enable_input, enable_ouput)
ioapp = isis.data.IOApplication("isis tutorial", True, True)

#initialize the application - will automatically load the input data
ioapp.init(sys.argv, True)

#get the first image from the loaded input data
img = ioapp.fetchImage()

#write the data
ioapp.autowrite(img)
```

- `ioapp = isis.data.IOApplication( "isis tutorial", True, True )`
  - creates an instance of an IOApplication which defines some default parameters
  - the first `True` means the program should be able to read data (and therefore have the parameter `-in`)
  - the second `True` means the program should be able to write data (and therefore have the parameter `-out`)
- `ioapp.init( sys.argv, True)`
  - initializes the application and parses the parameters within the given `sys.argv`
  - because we said that the application should read image data, it will try to do that using the path hopefully given with the `-in` parameter
  - if that fails the application will terminate gracefully because we said so with the `True` in this command
  - if will also terminate with a short "help"-text if any needed parameter was found missing (`-in` and `-out` in our case)
- `data::Image img = ioapp.fetchImage()`
  - will fetch the first image from the stack of loaded images and put it into `img`
- `ioapp.autowrite(img)`
  - will write the image we just got to a file/path given my the `-out` parameter
  - remember, if there was no `-out` given, the `init` would have had terminated the program already

## conclusion

Ok, this may look a bit scantly. Apparently it does nothing. Nothing
but loading an image and than writing exactly the same image. But
actually it does a lot.
 

The loading (inside `ioapp.init( sys.argv, True)` as well as the
writing (`ioapp.autowrite(img)`) will detect the fileformat of the
given files from the filename's suffix). And they will select the
correct plugin to read/write the image.


So what we have here, is a simple but fully functional converter.
It reads an image from any supported fileformat and then writes that
image into another (or the same) supported fileformat.
