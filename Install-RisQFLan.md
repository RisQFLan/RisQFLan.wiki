RisQFLan is a multi-platform application which runs on Linux and Mac machines.

# Installation
RisQFLan does not require any installation process, apart from a working installation of **Java 11**, the latest LTS version, available [here](https://www.oracle.com/java/technologies/javase-jdk11-downloads.html)
- RisQFLan supports both Oracle JDK and OpenJDK. It has been tested on
  - Oracle JDK: Mac Os Big Sur, Mac Os Catalina (previous versions of the tool)
  - OpenJDK: Ubuntu 20.10

* Download and decompress the correct version of RisQFLan:
  * RisQFLan for [MAC OSX machines](https://drive.google.com/uc?id=1Q1bRwxOqbTqbtXbwQWHC0o9FxjTsnWlF&export=download)
  * RisQFLan for [Ubuntu machines running Java 64 bit](https://drive.google.com/uc?id=1rRrfpr4n3pscSDaZxdxuoO6Y6sF1rX5D&export=download)



# First run
* **Fully decompress** the downloaded archive (e.g., Mac users should extract the app within the .dmg file in some appropriate folder)
* **Run** the executable contained in the extracted folder
* RisQFLan will propose a default workspace (i.e., a folder where all the created files will be stored). We suggest to do not use the default suggested folder, but rather to select one which does not require any privileges to be accessed.
* At first run users will be required to perform a simple extra installation step
  * Download the required jar file by clicking on [multivestaRisQFLan.jar](https://drive.google.com/u/0/uc?id=1tbQmmzCkltHrWimUbhfj17qlESnSUGxI&export=download)
  * Tell RisQFLan where to find the downloaded jar file by locating it via the "Browse" button

# Notes for Ubuntu users
You should install **Oracle Java JDK 8**:
1. Go [here](https://www.oracle.com/java/technologies/javase-jdk8-downloads.html)
2. Select and download Linux x64 Compressed Archive
3. Decompress the archive. The decompressed archive will contain the executable java in a folder like 'jre/bin'
4. Create a soft link from such executable to /usr/bin/java: 
   * ln -s /path_to_folder_jre/bin/java /usr/bin/java