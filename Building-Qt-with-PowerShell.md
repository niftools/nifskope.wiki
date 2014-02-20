[WIP]

#### Preface

This will guide you through using a PowerShell script to automatically download and compile Qt statically for you. There will be one script for MinGW and one for MSVC.  

The install will default to `C:\Qt\Static\{VERSION}\{PLATFORM}` (e.g. `.\5.2.1\mingw48_32` or `.\5.2.1\win32-msvc2012`)  

#### Prerequisites

- PowerShell 3.0+ ([3.0](http://www.microsoft.com/en-us/download/details.aspx?id=34595), [4.0](http://www.microsoft.com/en-us/download/details.aspx?id=40855))  
- [PowerShell Community Extensions](https://pscx.codeplex.com/releases)
- [7Zip](http://www.7-zip.org/)  

##### For MinGW

- MinGW-build-Qt-Static.ps1 (PowerShell script) _[Link forthcoming]_  
- MinGW installed to QTDIR\Tools\mingw*  
    - You can use MinGW-Builds-Install.exe to install any version you want to this path  
    - You can also install the latest version supported by the Qt Online Installer (Maintenance Tool.exe)  

##### For MSVC

- MSVC-build-Qt-Static.ps1 (PowerShell script) _[Link forthcoming]_  
- [jom](http://qt-project.org/wiki/jom)  
    - Note: This comes with Qt Creator in `{QTDIR}\Tools\QtCreator\bin` but a standalone jom should be installed at `{QTDIR}\Tools\jom`  
- MSVC 2012 or MSVC 2010  


#### Building Qt

- Run the script.  
- It will download the source package (5.2.1).  
- It will extract the source package to `C:\Qt\Static\src`.
- For MSVC, it will import your environment using the VS Command Prompt BAT file.  For MinGW it will find your install of MinGW and modify the environment paths.  
- It will configure Qt, for example:  
     ``` cmd /c "configure.bat -static -debug-and-release -platform win32-g++ -prefix $QtDir `
        -qt-zlib -qt-pcre -qt-libpng -qt-libjpeg -qt-freetype -opengl desktop -qt-sql-sqlite -no-openssl `
        -opensource -confirm-license `
        -make libs -nomake tools -nomake examples -nomake tests"
    ```  
- It will compile Qt with N jobs where N = # of CPU threads. This will take anywhere from 1 hour to several hours.  
- It will install Qt to `C:\Qt\Static\{VERSION}\{PLATFORM}`.  

After it builds you can add the version manually inside Qt Creator at Tools > Build & Run > Qt Versions

----
See also: http://qt-project.org/wiki/How-to-build-a-static-Qt-for-Windows-MinGW