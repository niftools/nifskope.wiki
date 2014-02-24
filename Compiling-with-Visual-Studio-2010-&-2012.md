(WIP)

### Requirements

`ALL` [Qt 4.8.3](http://download.qt-project.org/archive/qt/4.8/4.8.3/qt-win-opensource-4.8.3-vs2010.exe)    
`VS 2010` [Qt Visual Studio Add-in **for Qt4**](http://qt-project.org/downloads#qt-other)&nbsp; <sup>(**NOTE:** VS 2010 is required to use Qt Designer for Qt4)</sup>  
`VS 2012` [Qt Visual Studio Add-in **for Qt5**](http://qt-project.org/downloads#qt-other)&nbsp; <sup>~~(**NOTE:** Limited to regenerating your `.vcxproj` files from `nifskope.pro`)~~ May not be true</sup>  
`VS 2012` You must also have VS 2010 installed in order to compile with the VS 2010 platform toolset (v100)

### Modifying NifSkope.pro

1. You will need to find and modify the following lines:  

```
    DEFINES += NIFSKOPE_VERSION=\\\"$$cat(VERSION)\\\"
    DEFINES += NIFSKOPE_REVISION=\\\"$$GIT_HEAD\\\"
```
to 
```
    DEFINES += NIFSKOPE_VERSION=\"$$cat(VERSION)\"
    DEFINES += NIFSKOPE_REVISION=\"$$GIT_HEAD\"
```
... otherwise these macros will break the compilation and you will receive errors surrounding these macros in `col.cpp`, `nifskope.cpp`, and `about_dialog.cpp`. 

### Preparing Your Build Environment

1. Install Qt 4.8.3.  
&nbsp;&nbsp;&nbsp;&nbsp;<sup>_Note: This guide assumes you install Qt at `C:\Qt\4.8.3` such that `\bin`, `\lib`, etc. are directly under this path_</sup>
2. Install Qt Visual Studio Add-in for your version of Visual Studio.
3. In Visual Studio, create a new, empty project in your Nifskope folder.
4. Open NifSkope.pro. (See: [Regenerating Your Project Files](#regenerating-your-project-files))
5. Define the QTDIR environment variable (See: [Establishing Environment Variables](#establishing-environment-variables))
6. In your `NifSkope Property Page > General` verify that your `Platform Toolset` is set to `Visual Studio 2010 (v100)` ([Fig. 2][2])  

### Establishing Environment Variables<a href="" name="establishing-environment-variables">

There are a few ways to define QTDIR.

#### Editing .user Files
You can add QTDIR to your NifSkope.vcxproj.user file. Open it up as text, and add `<QTDIR>C:\Qt\4.8.3</QTDIR>` directly inside each <PropertyGroup />. Replace the path with your Qt path.  
```xml
...
    <PropertyGroup Condition="'$(Configuration)|$(Platform)'=='Release|Win32'">
        <QTDIR>C:\Qt\4.8.3</QTDIR>
        <LocalDebuggerEnvironment>PATH=$(QTDIR)\bin%3b$(PATH)</LocalDebuggerEnvironment>
    </PropertyGroup>
...
```
([Full Example][VCXPROJ.USER])
#### Creating a System Environment Variable
You can also add a [user or system environment variable](http://www.microsoft.com/resources/documentation/windows/xp/all/proddocs/en-us/sysdm_advancd_environmnt_addchange_variable.mspx?mfr=true) in Windows. 

### Regenerating Your Project Files<a href="" name="regenerating-your-project-files">

1. Make your edits to `NifSkope.pro`.
2. Save and unload the project if it is open.
3. In the menu bar navigate to `Qt4` (or `Qt5`) > `Open Qt Project File (.pro) ...`
4. Prompt "Yes" when it asks if you want to regenerate the project files.

~~(Note: Currently this must be done every time you want to update `NIFSKOPE_VERSION` and `NIFSKOPE_REVISION`)~~ Does it?  I might be wrong.

### Common Issues

#### Moc'ing ... "The system cannot find the path specified."

QTDIR is probably not defined.  You can tell if this is already defined by going to the Nifskope project in Visual Studio, `Right Click > Properties`.  Under `C/C++ > Command Line` you can see the entire output for the build.  You should see the full path to Qt includes several times (e.g C:\Qt\4.8.3\...), and if you only see `"\include\QtCore"`, QTDIR is not defined.  ([Fig. 1][1])

#### LNK2038: mismatch detected for '\_MSC\_VER': value '1600' doesn't match value '1700'

You have not set your Platform Toolset ([Fig. 2][2]) to Visual Studio 2010 (v100).  

[VCXPROJ.USER]: https://gist.github.com/jonwd7/8995239
[1]: http://i.imgur.com/Vr9wyRF.png
[2]: http://i.imgur.com/G0mas39.png