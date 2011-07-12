#Tagging and packaging

##Tagging

Before creating a tag of the source we have to handle the following tasks:

 * Changing the version number in the CMakeLists.txt in the isis root dir
 * Running astyle ( astyle -r --suffix=none --formatted --options=design/astylerc *.{c,h}pp )
