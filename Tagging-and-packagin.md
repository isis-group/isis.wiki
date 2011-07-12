#Tagging and packaging

##Tagging

Before creating a tag of the source we have to handle the following tasks:

 * changing the version number in the CMakeLists.txt in the isis root dir
 * running astyle ( astyle -r --suffix=none --formatted --options=design/astylerc *.{c,h}pp )
 * commit to master with a hint to the last commit before tagging
 * create the actual tag ( git tag -a *version* ) and push it to the origin ( git push origin --tags )

##Packaging

After creating a tag the following steps have to be done before creating the actual package

 * checkout the origin/debian branch of the isis-group
 * adopt: - debian/changelog
          - Changelog
          - debian/control