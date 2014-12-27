(WIP)

### Requirements

[Qt 5.4](http://www.qt.io/download-open-source/)    
[Qt Visual Studio Add-in **for Qt5**](http://www.qt.io/download-open-source/#section-7)


### Preparing Your Build Environment

1. Install Qt 5.4.  
&nbsp;&nbsp;&nbsp;&nbsp;<sup>_Note: This guide assumes you install Qt at `C:\Qt\5.4\msvc2013_opengl` such that `\bin`, `\lib`, etc. are directly under this path_</sup>
2. Install Qt Visual Studio Add-in.
3. In Visual Studio, create a new, empty project in your Nifskope folder.
4. Open NifSkope.pro. (See: [Regenerating Your Project Files](#regenerating-your-project-files))
5. Define the QTDIR environment variable (See: [Establishing Environment Variables](#establishing-environment-variables))


### Establishing Environment Variables<a href="" name="establishing-environment-variables">

There are a few ways to define QTDIR.

#### Editing .user Files
You can add QTDIR to your NifSkope.vcxproj.user file. Open it up as text, and add `<QTDIR>C:\Qt\5.4\msvc2013_opengl</QTDIR>` directly inside each <PropertyGroup />. Replace the path with your Qt path.  
```xml
...
    <PropertyGroup Condition="'$(Configuration)|$(Platform)'=='Release|Win32'">
        <QTDIR>C:\Qt\5.4\msvc2013_opengl</QTDIR>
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
3. In the menu bar navigate to `Qt5` > `Open Qt Project File (.pro) ...`
4. Prompt "Yes" when it asks if you want to regenerate the project files.

(Note: Currently this must be done every time you want to update `NIFSKOPE_VERSION` and `NIFSKOPE_REVISION`)

### Common Issues

#### Moc'ing ... "The system cannot find the path specified."

QTDIR is probably not defined.  You can tell if this is already defined by going to the Nifskope project in Visual Studio, `Right Click > Properties`.  Under `C/C++ > Command Line` you can see the entire output for the build.  You should see the full path to Qt includes several times (e.g C:\Qt\5.4\msvc2013_opengl\...), and if you only see `"\include\QtCore"`, QTDIR is not defined.  ([Fig. 1][1])


[VCXPROJ.USER]: https://gist.github.com/jonwd7/8995239
[1]: http://i.imgur.com/Vr9wyRF.png
[2]: http://i.imgur.com/G0mas39.png