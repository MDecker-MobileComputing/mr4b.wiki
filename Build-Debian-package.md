
On a Debian-based distribution (e.g., Debian itself, Ubuntu or Raspian) you can build a `.deb` file:

* Prerequisite: Ensure that package [devscripts](https://packages.debian.org/jessie/devscripts) is installed.

* Open a shell in the `bin/` folder in this repository.

* Update the version number:

    * Create changelog entry for new version to be packaged:

          dch --newversion <version>

        The invocation of this command will open a text editor we you can add some text in the newly created section of the changelog file for that version.

    * Also update the date and version number in file `bin/doc/man/mr4b.1` (line begins with `.TH`). 

    * Also change the version in the main script file `bin/mr4b`:

          readonly VERSION_OF_MR4B=<version>
<br>

* Execute command [debuild](https://manpages.debian.org/jessie/devscripts/debuild.1.en.html):

      debuild -uc -us

* After this you should find a newly build file with a name according to the following pattern `mr4b_<version>_all.deb` in the root folder of the repository. 
  The `all` means that the package can be installed on all CPU architectures, since it only contains Bash scripts and no executable binaries.

<br>

When you have built the Debian package, then you can also build the [rpm](Build-RPM-file) file.

