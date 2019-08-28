You can build an installation package for rpm-based distributions like Red Hat and OpenSuse using [alien](https://packages.debian.org/jessie/alien).

* Prerequisites: 
  * Debian package has been build, see [here](https://github.com/MDecker-MobileComputing/mr4b/wiki/Build-Debian-package).
  * Package [alien](https://packages.debian.org/jessie/alien) needs to be installed.

* Run the following command:

      alien --to-rpm --scripts mr4b_<version>_all.deb
