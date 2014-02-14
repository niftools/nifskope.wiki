(WIP)
(NOTE: Currently testing the online installer which can install both MinGW and MSVC builds at once.  The offline installers prevent you from installing both builds to the same directory.  Therefore I will be fixing this guide up a bit to allow both MSVC and MinGW to be installed on one machine)

### Requirements

`REQ` [Qt 4.8.???]() (Edit in Progress @jonwd7)  
`REQ` [Qt Online Installer for Windows](http://qt-project.org/downloads#qt-lib)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**NOTE:** See: [Configuring Qt Online Installer](#configuring-installer)  
`OPT` Microsoft Visual Studio 2010 if planning to use MSVC compiler.  
`OPT` [Qt Visual Studio Add-in](http://qt-project.org/downloads#qt-other)&nbsp;  
&nbsp;&nbsp;&nbsp;&nbsp;<sup>_Note: Only necessary if you would like to use VS as an editor. Install for the version of VS you actually use e.g. VS2012, not the target toolset (v100)._</sup>  

### Configuring Qt Online Installer <a href="" name="configuring-installer"/>

1. Run the online installer. It will connect to the internet to retrieve the latest list of packages.
2. ...


### Preparing Your Build Environment

1. Run Qt Online Installer. See: [Configuring Qt Online Installer](#configuring-installer)  
2. Install Qt 4.8.3.  
&nbsp;&nbsp;&nbsp;&nbsp;<sup>_Note: This guide assumes you install Qt at `C:\Qt\4.8.3` such that `\bin`, `\lib`, etc. are directly under this path_</sup>
3. In Qt Creator, open NifSkope.pro in the project directory.  
4. The Configure Project tab will open in the Projects window.  
5. Qt 5.2.x will currently be the only Build Kit. See [Adding a Qt Creator Build Kit](#configure-build-kits).  
6. Once Qt 4.8.3 has been configured as a Build Kit, in Configure Project, deselect Qt 5.2.x and select Qt 4.8.3.
7. Choose the build paths for Debug/Release.  
&nbsp;&nbsp;&nbsp;&nbsp;<sup>_Note: You must choose folder outside the project directory as Qt Creator doesn't like the build path under the project._</sup>
8. Once done, click "Configure Project".

### Adding a Qt Creator Build Kit<a href="" name="configure-build-kits"/>

1. Open `Tools > Options > Build & Run > Kits`.  
&nbsp;&nbsp;&nbsp;&nbsp;<sup>_Note:You can also click "Manage..." in Configure Projects while hovering on an existing Build Kit._</sup>  
2. Click "Add" and configure like so:  
    1. Name: Qt 4.8.3 (you can be more specific if you plan to have multiple 4.8.3 builds)  
    2. Compiler: Microsoft Visual C++ Compiler 10.0 (x86)  
    3. Qt version: Qt 4.8.3 ... If not present, click "Manage" to the right and see [Adding a Qt Version](#adding-qt-versions)  
    See: [Fig. 1][1]
3. After configuring the build kit correctly, confirm your changes.

### Adding a Qt Version<a href="" name="adding-qt-versions"/>

1. Under `Options > Build & Run > Qt Versions` click "Add".  
2. Navigate to `C:\Qt\4.8.3\bin\` and select and confirm `qmake.exe`.  
&nbsp;&nbsp;&nbsp;&nbsp;<sup>Note: Use your `\bin` path if you installed Qt elsewhere.</sup>
3. The Qt version should now show up under Manual.  
See: [Fig. 2][2]

### Common Issues

Nothing for now.

[1]: http://i.imgur.com/PtudkTD.png
[2]: http://i.imgur.com/oMk6rhn.png