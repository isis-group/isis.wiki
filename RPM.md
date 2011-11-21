To build rpm-packages first build and install isis. 

In the subdirectory rpm are 3 spec-files.

With

* `#rpmbuild -ba isis_core.spec`
* `#rpmbuild -ba isis_tools.spec`
* `#rpmbuild -ba isis_plugins_common.spec`

you get 3 rpm-packages in the directory: 

`/usr/scr/redhat/RPMS/i386`

Attention: It could be, that you need to fit the version-numbers in the spec-files. 