# DEPRECATED GUIDE DON'T FOLLOW IT #
# Install cmake and cmakegui
```bash
sudo apt-get install cmake cmake-gui
```

# Download source
https://bitbucket.org/sinbad/ogre/downloads


# Install dependencies
```bash
sudo apt-get install libfreetype6-dev libboost-date-time-dev libboost-thread-dev nvidia-cg-toolkit libfreeimage-dev zlib1g-dev libzzip-dev libois-dev libcppunit-dev doxygen libxt-dev libxaw7-dev libxxf86vm-dev libxrandr-dev libglu-dev libboost-all-dev libfreeimage-dev zlib1g-dev zziplib-bin libois-dev libois-1.3.0v5 libcppunit-dev ibcppunit-1.13-0v5 libtbb-dev libpoco-dev
```



# Create a build directory
```bash
mkdir ~/OGRE && mkdir ~/OGRE/source ~/OGRE/build
unzip -d ~/OGRE/sources/ ~/Downloads/OGRE/sinbad-ogre-77fbb0963a80.zip
cp -rf ~/OGRE/sources/sinbad-ogre-77fbb0963a80/* ~/OGRE/sources/
rm -rf ~/OGRE/sources/sinbad-ogre-77fbb0963a80
```

# Running CMake
Now start the program `cmake-gui` by either typing the name in a console
or selecting it from the start menu.  
In the field 'Where is the source code' enter `~/OGRE/sources/`   
In the field 'Where to build the binaries' `~/OGRE/build/`  
Hit `Configure`. A dialog will appear asking you to select a generator.  
Choose `Unix Makefile` and check `use default native compiler`.  
CMake will now gather some information about your build environment and try to locate the dependencies. It will then show a list of build options.  
Hit `configure` again and then click on `Generate`

# Building Ogre
```bash
cd ~/OGRE/build/
```
CMake has generated a build system for you which you will now use to build Ogre.
```bash
make -j 4 && make -j 4 OgreDoc
```
Some warnings may appear during the compilation.

# Installing Ogre
Once the build is complete, you have to copy the built libraries and headers to a clean location
```bash
sudo make install
```
On Linux Ogre will by default be installed to `/usr/local`

# Testing installation
Download a test package [here](http://www.ogre3d.org/tikiwiki/tiki-download_wiki_attachment.php?attId=223&download=y)

```bash
mkdir ~/OGRE_TEST && cd ~/OGRE_TEST
unzip ~/Downloads/clean_ogre_cmake_project_1-10.zip
```

http://www.ogre3d.org/tikiwiki/tiki-download_wiki_attachment.php?attId=206&download=y
