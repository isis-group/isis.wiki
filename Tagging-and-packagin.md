#Tagging and packaging

##Tagging

Before creating a tag of the source we have to handle the following tasks:

 * changing the version number in the CMakeLists.txt in the isis root dir
 * adopt Changelog file located in the isis root dir
 * running astyle ( astyle -r --suffix=none --formatted --options=design/astylerc *.{c,h}pp )
 * commit to master with a hint to the last commit before tagging
 * create the actual tag ( git tag -a *version* ) and push it to the origin ( git push origin --tags )
 * create a branch of this tag ( git checkout *version* -b *version* )

##Packaging

After creating a tag the following steps have to be done before creating the actual package

 * checkout the origin/debian branch of the isis-group
 * merge your branched tag ( git merge *version* )
 * adopt: debian/control, debian/changelog
 * commit this changes ( git commit -am "debian stuff for tag *version* " )
 * push the debian branch to origin ( git push origin debian )
 * optionally tag the current debian branch ( git tag -a *version*-*r* ), where r denotes the revision number of the debian tag
