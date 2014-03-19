[WIP]

[2/24/2014 - As of now the option to build with `-Arch amd64` does not create a complete build and I am not sure of the cause.  The modules that get built are minimal (just the core) and the entire install is barebones. There is an "Error 2" during the make process, and it has something to do with missing build targets.  This could be down to dependencies that I don't have, but the errors aren't too informative. ]

#### Preface

This will guide you through using a PowerShell script to automatically download and compile Qt statically for you. There will be one script for MinGW and one for MSVC.  

The install will default to `C:\Qt\Static\{VERSION}\{PLATFORM}` (e.g. `.\5.2.1\mingw48_32` or `.\5.2.1\win32-msvc2013`)  

#### Prerequisites

- PowerShell 3.0+ ([3.0](http://www.microsoft.com/en-us/download/details.aspx?id=34595), [4.0](http://www.microsoft.com/en-us/download/details.aspx?id=40855))  
- [7Zip](http://www.7-zip.org/)  

<!---  
 [PowerShell Community Extensions](https://pscx.codeplex.com/releases)  
-->  

##### For MinGW

- MinGW-build-Qt-Static.ps1 (PowerShell script) _[Link forthcoming]_  
- MinGW installed to QTDIR\Tools\mingw*  
    - You can use MinGW-Builds-Install.exe to install any version you want to this path  
    - You can also install the latest version supported by the Qt Online Installer (Maintenance Tool.exe)  

##### For MSVC

- [MSVC-build-Qt-Static.ps1](https://gist.githubusercontent.com/jonwd7/9124181/raw/eac663278140fc9b6b433b2c9d8d1c1e49600158/MSVC-build-qt-static.ps1) (PowerShell script)
- MSVC 2013 or MSVC 2012 or MSVC 2010  
- `OPTIONAL` Script arguments
```
    -QtSrcUrl    (Default: "http://download.qt-project.org/official_releases/qt/5.2/5.2.1/single/qt-everywhere-opensource-src-5.2.1.7z")
    -QtVersion   (Default: "5.2.1")
    -QtRoot      (Default: "C:\Qt")
    -QtStaticDir (Default: "$QtRoot\Static")
    -QtToolsDir  (Default: "$QtRoot\Tools")
    -NumJobs     (Default: 12)
    -MSVC        (Default: 2013) (Other: 2012, 2010)
    -Arch        (Default: "x86") (Other: "amd64")
    -Release     (Default: "debug-and-release") (Other: "release")
```
   - If using MSVC2012, pass in `-MSVC 2012`
   - If building for 64-bit, pass in `-Arch amd64`
   - To change number of jobs for CPU, pass in e.g. `-NumJobs 8` (or your # of CPU cores)

#### Setting up PowerShell

- Install PowerShell 3.0 or 4.0  
- Run PowerShell as Administrator
- Enter:  
    > Set-ExecutionPolicy RemoteSigned  
... and hit Return.

<!--- 
- Install PowerShell Community Extensions 
-->  
#### Building Qt

- Run the script.
    - You do not need to pass in any arguments if using VS2012.
    - See: [Setting up PowerShell](#wiki-Setting-up-PowerShell)
- It will download the source package (5.2.1).  
- It will extract the source package to `C:\Qt\src`.
- For MSVC, it will import your environment using the VS Command Prompt BAT file.  For MinGW it will find your install of MinGW and modify the environment paths.  
- It will configure Qt, for example:  
     ``` cmd /c "configure.bat -static -debug-and-release -platform win32-g++ -prefix $QtDir `
        -qt-zlib -qt-pcre -qt-libpng -qt-libjpeg -qt-freetype -opengl desktop -qt-sql-sqlite -no-openssl `
        -opensource -confirm-license `
        -make libs -nomake tools -nomake examples -nomake tests"
    ```  

- It will compile Qt with N jobs where N = # of CPU threads. This will take anywhere from 1 hour to several hours.  
- It will install Qt to `C:\Qt\Static\{VERSION}\{PLATFORM}`.  
- After installing it will:  
    - Patch `CONFIG += static` into the platform's qmake.conf  
    - Patch the .prl files to point to the install directory  
    - Create a qt.conf file in QTDIR\bin which defines the install location  
    - Copy the .pdb files to the install dir if using a debug-and-release or debug configuration. It doesn't do this for whatever reason.  

After it builds you can add the version manually inside Qt Creator at Tools > Build & Run > Qt Versions


[Ignore Cleaning for now]
#### Cleaning Qt Build Directory

~~If you are finished with compiling Qt or are building multiple versions, you can:~~

~~A) Delete the folder located under `C:\Qt\src` and leave the .7z archive alone.~~  
~~B) Alternatively, run `jom clean` or `mingw32-make clean` but these appear ***very unreliable*** and can actually destroy the integrity of the build folder.  They also don't appear to do a good job of actually cleaning up.~~  

~~With that said, option A is recommended. If you leave the .7z archive in the Qt src directory, the script will immediately extract it and will not try to download it again.~~

----
See also: http://qt-project.org/wiki/How-to-build-a-static-Qt-for-Windows-MinGW