## Installing Qt

To install you simply need the [Qt Online Installer](https://www.qt.io/download-open-source/).

### Optional

- Visual Studio 2017 Community, for the msvc2017 compiler.
- `sed` for Windows, via GnuWin32, Cygwin, or the GitHub Desktop /usr/bin. Used to update README.md during builds. 
- `jom` (or mingw32-make) for the optional build targets `release-docs` and `release-doxygen`
- Python for `release-docs` build target. This build target creates the HTML documentation from nif.xml
- Doxygen for `release-doxygen` build target. This build target creates the API documentation for NifSkope.

### Configuration

You must install either Qt binaries for MinGW or MSVC. If you install both, it is recommended that you only install for msvc2017 64-bit and MinGW 5.3.0 32-bit.  You must have VS2017 installed to use the prebuilt msvc2017 binaries.  That configuration looks like so:

![](https://i.imgur.com/ksq4pBX.png)  
<sup>(Note: At the time of writing Qt 5.9 is still in RC status. It will say only "Qt 5.9" in the future)</sup>

It should automatically install Qt Creator for you as well as the necessary MinGW compilers.

### Downloading NifSkope

This guide assumes that you have cloned from `git@github.com:niftools/nifskope.git` and did so with the `--recursive` option or ran `git submodule update` after.

### Opening the NifSkope project

In Qt Creator, open `NifSkope.pro` in the project root. It should ask you to select the build kits for the project. Select at minimum **Desktop Qt 5.9.0 MinGW 32bit**. It will look something like this:

![](https://i.imgur.com/QbTyb4s.png)  
<sup>**Note:** By default Qt Creator will "shadow build", meaning to build outside of the project directory.  You need to **allow it to do this**, but you can change the path that it chooses.  For example, my NifSkope project is in `Documents\GitHub\nifskope` and by default it will want to build in `Documents\GitHub\build-NifSkope-Desktop_Qt_5_9_0_MinGW_32bit-Release`.  I do not want the builds in my GitHub folder, so I have changed this to `Documents\Qt\build-NifSkope-Desktop_Qt_5_9_0_MinGW_32bit-Release` in the image above. It will create this folder for you if it does not exist.  You will have to **change the path twice**, once for **Release** configuration and once for **Debug** configuration.</sup>

#### Multithreaded compiling with MinGW

If you want to compile much faster with MinGW, you need to add `-j` to the **Make Arguments** for your kit like so:

![](https://i.imgur.com/JAfijg4.png)  
<sup>**Note:** The `-j` command will create as many processes as it can and your computer will become unusable while it compiles (40s to 1min).  Windows MinGW cannot use `-jN` where `N` is the number of desired processes.</sup>

### Compiling

To assure your Makefile is up-to-date, right-click in the Projects pane on NifSkope (or use the Build menu), and select "Run qmake".  Then select Build and wait for it to compile.  If you receive any third-party library errors, you have not run `git submodule update`. 

### Optional make targets

NifSkope has two optional make targets that you may run before or after building.

#### `release-docs`

This builds the HTML documentation for nif.xml.  If it is packaged with NifSkope it can be viewed in the Reference Browser pane from inside NifSkope.  Python is required as well as jom or mingw32-make.  From the Makefile directory run:

```
jom release-docs
```

#### `release-doxygen`

This builds the API documentation for NifSkope.  Doxygen is required as well as `sed`, 7zip (or unzip on linux), and jom or mingw32-make.  From the Makefile directory run:

```
jom release-doxygen
```
