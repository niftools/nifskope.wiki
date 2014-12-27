**NOTE: This guide is heavily outdated and is pre- Qt 5.x port and thus should not be followed. The guide will be rewritten for 5.x.**


### Preface

This is heavily WIP.  Given the disrepair that Qt 4.x has been left in after its deprecation, the process is rather complicated for MinGW. There are likely older versions of Qt Creator and bundles of precompiled MinGW libraries floating out there, but I really can't search them all down, nor can I test them without risk of breaking my own install.

The guide is structured with the plan that NifSkope will eventually be ported to Qt 5.2.  I will be creating a ticket and a wiki to track the process of porting.

So, with that said, at least install the Qt 5.2.x libraries and the current MinGW compiler, and installing all the 4.8.x stuff may become unnecessary fairly soon.

Barring a port to 5.2.x, I can just compile Qt libraries from scratch with a KNOWN version of MinGW, since pairing precompiled libraries to the MinGW package is nigh impossible.  MinGW support is honestly looking iffy right now.  I get it to compile but get strange libpng errors. 


### Requirements
 
`REQ` Qt Online Installer for Windows  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**NOTE:** See: [Configuring Qt Online Installer](#configuring-installer)  
`REQ` Qt 4.8.x for MinGW.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**NOTE:** See: [Qt 4.8.x Compiled for MinGW](#qt-for-mingw)  

#### For MSVC Toolset Support  

`REQ` [Qt 4.8.3 for VS2010](http://download.qt-project.org/archive/qt/4.8/4.8.3/qt-win-opensource-4.8.3-vs2010.exe).  
`REQ` Microsoft Visual Studio 2010.  
`OPT` [Qt Visual Studio Add-in](http://qt-project.org/downloads#qt-other)&nbsp;  
&nbsp;&nbsp;&nbsp;&nbsp;<sup>_Note: Only necessary if you would like to use VS as an editor. Install for the version of VS you actually use e.g. VS2012, not the target toolset (v100)._</sup>  
See: [Compiling with Visual Studio 2010 & 2012](Compiling-with-Visual-Studio-2010-&-2012) if you also wish to be able to compile with VS 2010 or 2012.
<hr />

### Configuring Qt Online Installer <a href="" name="configuring-installer"/>

1. Download the [Qt Online Installer for Windows](http://qt-project.org/downloads#qt-lib).  
2. Qt Creator is selected for you and cannot be unselected.  
3. Run the online installer. It will connect to the internet to retrieve the latest list of packages.
4. Select `Qt 5.2.1 > MinGW 4.8 (32bit)`. This is Qt 5.2.1 precompiled for MinGW.
5. Select `Tools > MinGW 4.8`. This is the MinGW compiler.
6. `OPT` Select Qt 5.2.1 > `msvc2010 32-bit OpenGL` and `msvc2012 64-bit OpenGL`. (This is for future plans)  
7. Confirm and wait for it to download and install the packages.  
8. Qt Creator should be accessible from your Start Menu after it completes.  
<hr />

### Qt 4.8.x Compiled for MinGW<a href="" name="qt-for-mingw"/>

1. Download `x32-Qt-4.8.5+qtcreator-2.8.0-RC-(gcc-4.8.1-dwarf-rev1).7z` from [MinGW-builds](http://sourceforge.net/projects/mingwbuilds/files/external-binary-packages/Qt-Builds/)  
&nbsp;&nbsp;&nbsp;&nbsp;<sup>_Note:The GCC version must match exactly. As of 2/14/2014 the Qt Online Installer installs only MinGW with GCC 4.8.0rev2. See: [Installing MinGW Compilers](#installing-mingw)_</sup>  
2. Extract `Qt32-4.8.5` and `ported32` to `C:\Qt\4.8.5\`.  
3. Rename `Qt32-4.8.5` to `mingw481_32`. This means your `\bin` directory should be located at `C:\Qt\4.8.5\mingw481_32\bin`.  
4. Open a Command Prompt with administrative privileges.  
5. Type `cd C:\Qt\4.8.5\mingw481_32` and hit enter.  
6. Type `qtbinpatcher --nobackup` and hit enter.  
7. Qt 4.8.5 is now ready to be added to Qt Creator.  

### Qt 4.8.x Compiled for Visual Studio 2010<a href="" name="qt-for-vs"/>

1. Install the Qt 4.8.3 package listed above.  
&nbsp;&nbsp;&nbsp;&nbsp;<sup>_Note: This assumes the default install location of `C:\Qt\4.8.3`_</sup>  
2. It is now ready to be added to Qt Creator.  
<hr />

### Installing MinGW Compilers<a href="" name="installing-mingw"/>

1. Download and Run [MinGW-Builds-Install](http://sourceforge.net/projects/mingwbuilds/files/mingw-builds-install/).  
2. Select:  
    1. Version: `4.8.1`  
    2. Architecture: `x32`  
    3. Threads: `posix` (Note: It is very unlikely 'win32' but I am still investigating)  
    4. Exception: `dwarf`  
    5. Build revision: `1`  
    This assumes:  
    &nbsp;&nbsp;&nbsp;&nbsp;`x32`-Qt-4.8.5+qtcreator-2.8.0-RC-(gcc-`4.8.1`-`dwarf`-`rev1`).7z.  
    Note the corresponding parts of the Qt package filename.  
3. Install this in one of two places:  
    A) The default location (`C:\Program Files (x86)\mingw-builds`)  
    B) The Qt MinGW location (`C:\Qt\Tools`)  
<hr />

### Preparing Your Build Environment

1. Run Qt Online Installer. See: [Configuring Qt Online Installer](#configuring-installer)  
2. Install Qt 4.8.x. See: [Qt for MinGW](#qt-for-mingw) & [Qt for VS2010](#qt-for-vs)  
3. In Qt Creator, open NifSkope.pro in the project directory.  
4. The Configure Project tab will open in the Projects window.  
5. Qt 5.2.x will currently be the only Build Kit. See [Adding a Qt Creator Build Kit](#configure-build-kits).  
6. Once Qt 4.8.x has been configured as a Build Kit, in Configure Project, deselect Qt 5.2.x and select Qt 4.8.x.
7. Choose the build paths for Debug/Release.  
&nbsp;&nbsp;&nbsp;&nbsp;<sup>_Note: You must choose folder outside the project directory as Qt Creator doesn't like the build path under the project._</sup>
8. Once done, click "Configure Project".  
<hr />

### Adding a Qt Version<a href="" name="adding-qt-versions"/>

Under `Options > Build & Run > Qt Versions` click "Add".  

#### For MSVC

1. Navigate to `C:\Qt\4.8.3\bin` and select and confirm `qmake.exe`.  
&nbsp;&nbsp;&nbsp;&nbsp;<sup>Note: Use your `\bin` path if you installed Qt elsewhere.</sup>
2. The Qt version should now show up under Manual.  
See: [Fig. 2][2]  

#### For MinGW

1. Navigate to `C:\Qt\4.8.5\mingw481_32\bin` and select and confirm `qmake.exe`.  
&nbsp;&nbsp;&nbsp;&nbsp;<sup>Note: Use your `\bin` path if you installed Qt elsewhere.</sup>
2. The Qt version should now show up under Manual.  
See: [Fig. 4][]  
<hr />

### Adding a Qt Compiler<a href="" name="adding-qt-compilers"/>

#### For MSVC

1. These will all be autodetected and you have nothing to do.  

#### For MinGW

For each version of MinGW you installed:  

1. Under `Options > Build & Run > Compilers` click "Add", or select a similar compiler and click "Clone".
2. Name it `MinGW {VERSION} {ARCHITECTURE}` using the corresponding values of the MinGW package you installed.  
    * Include revision, threads, exception values if you have more than one MinGW of the same Version/Architecture.  
    * Example: `MinGW 4.8.1 32bit` or `MinGW 4.8.1rev1 32bit dwarf`
3. Browse to and select `%your_install_location%\%package_name%\mingw32\bin\g++.exe`.  
    * Example: `C:\Program Files (x86)\mingw-builds\x32-4.8.1-win32-dwarf-rev1\mingw32\bin\g++.exe`  
<hr />

### Adding a Qt Creator Build Kit<a href="" name="configure-build-kits"/>

Open `Tools > Options > Build & Run > Kits`.  
&nbsp;&nbsp;&nbsp;&nbsp;<sup>_Note:You can also click "Manage Kits" in Configure Projects._</sup>  

#### For MSVC
Click "Add" and configure like so:  

1. Name: `Qt 4.8.3 MSVC2010 32bit`  
2. Compiler: `Microsoft Visual C++ Compiler 10.0 (x86)`   
3. Qt version: `Qt 4.8.3 (4.8.3)` ... If not present, click "Manage" to the right and see [Adding a Qt Version](#adding-qt-versions)  
    See: [Fig. 1][1]  

#### For MinGW
Click "Add" and configure like so:  
 
1. Name: `Qt 4.8.5 MinGW 32bit`  
2. Compiler: `MinGW 4.8.1 32bit`    
3. Qt version: `Qt 4.8.5 (mingw481_32)` ... If not present, click "Manage" to the right and see [Adding a Qt Version](#adding-qt-versions)  
    See: [Fig. 3][]  

After configuring the build kit correctly, confirm your changes.  
<hr />
### Common Issues

WIP Issue: Currently I cannot figure out how to run the program from inside Qt Creator when compiled with MinGW.  It's not getting the DLLs necessary, so the paths are not right. :shrug:  

Putting all the necessary DLLs in the build directly and starting it manually seems to work.  

[1]: http://i.imgur.com/PtudkTD.png
[2]: http://i.imgur.com/oMk6rhn.png