[WIP]

#### Preface

This will guide you through using a PowerShell script to automatically download and compile Qt statically for you. There will be one script for MinGW and one for MSVC.  

The install will default to C:\Qt\Static\{VERSION}\{PLATFORM} (e.g. ...\5.2.1\mingw48_32 or ...\5.2.1\win32-msvc2012)  

#### Requirement

- PowerShell 3.0+ ([3.0](http://www.microsoft.com/en-us/download/details.aspx?id=34595), [4.0](http://www.microsoft.com/en-us/download/details.aspx?id=40855))  
- [7Zip](http://www.7-zip.org/)  

#### Prerequisites (MinGW)

- MinGW-build-Qt-Static.ps1 (PowerShell script) _[Link forthcoming]_  
- MinGW installed to QTDIR\Tools\mingw*  
    - You can use MinGW-Builds-Install.exe to install any version you want to this path  
    - You can also install the latest version supported by the Qt Online Installer (Maintenance Tool.exe)  

#### Prerequisites (MSVC)

- MSVC-build-Qt-Static.ps1 (PowerShell script) _[Link forthcoming]_  
- MSVC 2012 or MSVC 2010 


----
See also: http://qt-project.org/wiki/How-to-build-a-static-Qt-for-Windows-MinGW