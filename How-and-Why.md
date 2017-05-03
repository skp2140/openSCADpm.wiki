# Intro
openSCADpm provides the functionality of NPM for Node.js or Gems for Ruby. While a tutorial exists for how to use openSCADpm this document serves to explain how openSCADpm provides that functionality. There are several parts to this:

1. [How openSCADpm interacts with GitHub.](#interactions-with-github)

2. [How openSCADpm interacts wtih with the user.](#interaction-with-the-user-and-and-their-local-environment)

3. [How openSCADpm interacts with the openSCAD library system.](#interactions-with-the-openscad-library-system)

4. [How openSCADpm packages work.](#packages)

# Interactions with GitHub

Given the popularity of GitHub as a platform to host open-source (and closed-source) software we found a tight integration with the platform has _several advantages_:

* GitHub is easy to browse.
  * It allows topical tags.
  * Open access to repositories.
* GitHub is free. 
  * Hosting funding is a non-issue.
  * More people can contribute this way.
  * openSCADpm can continue to exist without continuos funding.
* GitHub has a built in system for making releases.
  * This provides a standardized method.
  * Releases can be easily browsed.
  * Releases can be easily created and documented.
* Easy and reliable downloads.
* Trusted source for downloads.

Thus we felt rather the reinventing the wheel and bearing  the cost for a less reliable, less trustworthy hosting system openSCADpm would use Github for hosting. Briefly here are the ways openSCADpm uses GitHub:

* Packages are hosted on GitHub.
  * This is enforced by the CLI using a specialized git clone that only downloads from GitHub.
  * Releases are done using [GitHub releases](https://help.github.com/articles/about-releases/), so as to keep them easily browsable and easy to do.
* Packages are found through GitHub.
  * GitHub has a great tag system and instead making authors do the work of adding tags in a website and on GitHub we opted to use strictly GitHub instead. 
  * The website for the package manager has links to common tags and a simplifying search feature for topic tags. The goal of these is to encourage tag usage by authors and to help consumers to search via these topical tags.
* For the same reasons that openSCADpm packages are hosted on GitHub so is the actual tool 
* Indeed given the free hosting features of GitHub the [website](https://skp2140.github.io/openSCADpm/) is also hosted by GitHub. 

# Interaction with the user and and their local environment.

The CLI of openSCADpm is built in Bash 3. There were three main reasons for doing this:

* Portability.
* Limited dependencies.
  * Compared to requiring the user to have a particular programming language and packages for that language installed.
* Fast(er) development time.
  * Bash's main purpose if file-system manipulation and that fits the needs of openSCADpm.
 
 The CLI tool is designed so that users can:
1.  Add it to the path. 
2.  Make it an executable.
3.  Be able to use it from anywhere as a normal command line tool. 

This is done like any other executable and instructions can be found in the tutorial.

Alternatively, as it is a bash script openSCADpm can be called in any way a bash script can be.

# Interactions with the openSCAD library system.

openSCAD has a unique library system compared to other language as it has several system wide libraries that scripts can access. As such openSCAD install and removes packages from one of these system libraries so that all openSCAD scripts can be access the installed packages. The library chosen is the "installation" library as it is the library the GUI gives users easy access to and is thus the most user friendly. The details of the different libraries are not important to an openSCADpm user but more information on them can be found [here](https://en.wikibooks.org/wiki/OpenSCAD_User_Manual/Libraries). 

One of the benefits of using a central library is that library packages do not need to be duplicated. This is very important in a graphical language like openSCADpm as some of the packages may contain large image or object files, and thus by doing things this way storage can be conserved and less time wasted for duplicate large installations. 

This leads to the most novel feature of openSCADpm compared to other package mangers, having a flat library as opposed to a tree like one. The goal of this is to reduce redundant installations for the reasons identified above. This works well for openSCADpm because of the system wide library system and that openSCADpm identifies package directories with a unique file name for each version and author, preventing version clashes. As a side effect, this also provides the benefit of using multiple versions of a package at the same time. 

# Packages

Packages in openSCADpm are quite flexible and essentially consist of a directory with only 2 requirements. 

1. openSCADpm encourages the custom of each package having an entry point at an index.scad page in the root directory. This is important as both the directory and a file from the package need to be specified in the user application/script.

2. A requirements file called "dependencies" that lists each requirement. The dependencies can be listed like so: "brennangw ospm_echo 0.1" with a dependency on each line. An example can be found [here](https://github.com/brennangw/ospm_hello) with its dependency found [here](https://github.com/brennangw/ospm_echo). Note as the second package does not have any dependencies a "dependencies" is not required.

Inside the the index.scad file functions, modules, and other language features can be defined as normal (though care should be take not to pollute the namespace hence prepending functions and modules with the package name is encouraged). openSCAD exports these features without special effort by the developer and can be imported as normal `include <package_name/index.scad>`.
