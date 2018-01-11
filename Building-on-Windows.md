## Prerequisites

Build the GraphControl:  [GraphControl Wiki - Building on Windows](https://github.com/hpcc-systems/GraphControl/wiki/Building-on-Windows)

## Download and build

### gsoap v2.7.15
* Download the sources from:  
  * [download page](http://sourceforge.net/projects/gsoap2/files/gSOAP/gSOAP%202.7.15%20stable/) 
  * [direct link](http://sourceforge.net/projects/gsoap2/files/gSOAP/gSOAP%202.7.15%20stable/gsoap_2.7.15.tar.gz/download)
* Copy the download to your development folder (~/git)
* Open a "git bash" shell:

        cd ~/git
        tar xf gsoap_2.7.15.tar.gz
        rm gsoap_2.7.15.tar.gz

### scintilla v3.0.3 / v3.7.6
_For IDE >= 7.0.0 you should use Scintilla v3.7.6_
* Download the sources from:  
  * [v3.0.3](http://sourceforge.net/projects/scintilla/files/SciTE/3.0.3/scite303.zip/download?use_mirror=iweb&download=)
  * [v3.7.6](http://www.scintilla.org/scintilla376.zip)
* Copy the "scintilla" folder from the zip file to your development folder (~/git)

### wtl v9.1.5321
* Download the sources from:  
  * [direct link](http://sourceforge.net/projects/wtl/files/WTL%209.1/WTL%209.1.5321%20Final/WTL91_5321_Final.zip/download)
* Copy all the contents of the zip to a new "wtl" folder in your development folder (~/git/wtl)

### zlib v1.2.3
* Download the sources from:  
  * [direct link](http://sourceforge.net/projects/libpng/files/zlib/1.2.3/zlib123.zip/download)
* Copy all the contents of the zip to a new "zlib" folder in your development folder (~/git/zlib)

### bugtrap candidate-6.0.0
* Open a "git bash" shell:

        cd ~/git
        git clone https://github.com/GordonSmith/BugTrap.git
        cd BugTrap
        git checkout candidate-6.0.0
        cd ..

### eclide candidate-6.2.0
* Open a "git bash" shell:

        cd ~/git
        git clone https://github.com/hpcc-systems/eclide.git
        cd eclide
        git checkout candidate-6.2.0
        cd ..

### Create build folder
* Open a "git bash" shell:

        cd ~/git
        mkdir build
        cd ~/git/build
        mkdir eclide
        cd eclide

### CMake (if you do not have it already)
* Download the sources from:
  * [download page](https://cmake.org/download/) 
  * [direct link](https://cmake.org/files/v3.10/cmake-3.10.1-win32-x86.msi)
* Run the installer or follow directions for your download choice

### Generate the eclide project files
* Open a "git bash" shell:

        cd ~/git/build/eclide
        cmake -DCMAKE_BUILD_TYPE=Release -DBOOST_INCLUDEDIR:PATH=../boost_1_60_0 -DAGG_INCLUDE_DIR:PATH=../../agg/agg-2.4 -DBUGTRAP_INCLUDE_DIR=../../BugTrap/source -D GRAPHVIZ_INCLUDE_DIR=../../graphviz-2.26.3 -DGSOAP_INCLUDE_DIR=../../gsoap-2.7/gsoap -DSCINTILLA_INCLUDE_DIR=../../scintilla -DWTL_INCLUDE_DIR=../../wtl -DZLIB_INCLUDE_DIR=../../zlib -DFREETYPE_INCLUDE_DIR_freetype2=../../freetype-2.4.8/include -DFREETYPE_INCLUDE_DIR_ft2build=../../freetype-2.4.8/include -DFREETYPE_LIBRARY=../../freetype-2.4.8/objs/win32/vc2010/freetype248MT.lib ../../eclide

## Compile the sources
* Open a "git bash" shell:

        cd ~/git/build/eclide
        cmake --build . --config RelWithDebInfo -- -m

## Post Build
* copy ```%UserProfile%\git\build\GraphControl\bin\HPCCSystemsGraphViewControl\RelWithDebInfo\npHPCCSystemsGraphViewControl.dll``` to ```%UserProfile%\git\build\eclide\bin\RelWithDebInfo```
* copy ```%UserProfile%\git\eclide\docs\*``` to ```%UserProfile%\git\build\eclide\bin\RelWithDebInfo```

## Finally
* You should now be able to launch ```%UserProfile%\git\build\eclide\bin\RelWithDebInfo\eclide.exe```
