## OpenSCADpm Installation
** This version of OpenSCADpm works for any UNIX-based system **

1. Install the lastest version of OpenSCADpm by visiting the website below and click the "DOWNLOAD OPENSCADPM" link.

```sh
https://skp2140.github.io/openSCADpm/index.html
```

2. Unzip the zip.file downloaded from the given website link above.

3. Change the name of the opened folder from "openSCADpm-master" to "ospm."

4. Open terminal, go to **the folder that contains "ospm" folder **, and enter the following command
```sh
mv ospm /usr/local/lib/
```
This command will move the ospm folder to the location /usr/local/lib/ folder, which allows the users 
to used ospm from anywhere in the system without restriction. 

## OpenSCADpm Package Installation and Usage

There are two approaches to use ospm for package installing, uninstalling and other options: User 
Script Approach and Package Name Approach. 

### User Script Approach
You can create a user script (txt file recommended) that contains the dependencies of packages for 
OpenSCAD packages. 

```sh
ospm install list myList.txt
```

```sh
cat myList.txt
```


```sh
brennangw ospm_hello 0.4
brennangw echo 0.1
```


User script example - myList.txt: 
```sh
User script sample content
```

### Package Name Approach

```sh
ospm install brennangw ospm_hello 0.4
```


### More Commands

uninstall
```sh
ospm install brennangw ospm_hello 0.4
```

library
```sh
ospm install brennangw ospm_hello 0.4
```

version
```sh
ospm install brennangw ospm_hello 0.4
```

help
```sh
ospm install brennangw ospm_hello 0.4
```
### Naming Conventions

The package names, usernames, and versions cannot have hyphens in their names.
