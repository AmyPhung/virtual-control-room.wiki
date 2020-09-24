todo

Official instructions:
+ https://lcm-proj.github.io/build_instructions.html

1.  Install Visual Studio 
     + https://visualstudio.microsoft.com/ (tested with Visual Studio Community 2019)
     + Check unity hub when downloading
     + Install “Desktop Development with C++”

2.  Setup GLib for Windows ([reference](http://www.gtk.org)). 
GLib (from pdf)
+ Install msys2-x86_64-20180531.exe from https://www.msys2.org/ 
+ Run MSYS2 by running C:\msys64\msys2_shell.cmd
+ In the MSYS window, run “pacman -S mingw-w64-x86_64-gtk3”
+ Add C:\msys64\mingw64\lib to PATH environment variable
+ Add C:\msys64\mingw64\bin to PATH environment variable

+ `setx PATH C:\msys64\mingw64\lib`

+ Sets path permanently, but not for current session
`setx PATH "C:\msys64\mingw64\lib;%PATH%"`
+ Sets path for current session, but not permanently
`set PATH=C:\msys64\mingw64\lib;%PATH%`

+ Sets path permanently, but not for current session
`setx PATH "C:\msys64\mingw64\bin;%PATH%"`
+ Sets path for current session, but not permanently
`set PATH=C:\msys64\mingw64\bin;%PATH%`

`echo %PATH%` should be one longer

3. Install CMake
https://cmake.org/download/
cmake-3.18.3-win64-x64.msi

Add CMake to system path for all users 

o Open CMake (cmake-gui)
o Point “Where is the source code” to the ...\lcm-1.4.0
o Point “Where to build the binaries” to ...\lcm-1.4.0\build (it should not yet exist)
o Click “Configure” and click “Yes” to create the build directory if it doesn’t exist
o Specify “Visual Studio 15 2017 Win64” as the generator and use default native compilers
o Once “Configuring Done” appears...
 Check the “Advanced” box in the upper section of the CMake GUI
 Scroll down in the list of CMake options and uncheck “LCM_ENABLE_TESTS”
 Click “Configure” again
o Click “Generate”




### Unused

(Note: using gvsbuild instructions to work with Visual Studio. Follow the 
[gvsbuild instructions] here's a few install notes
     + Follow these instructions to set-up (https://github.com/wingtk/gvsbuild)
         + Install MSYS2 (https://www.msys2.org/)
               + Note: I had MSYS2 already installed but it wouldn't update properly for me so I reinstalled it
               + pacman -Syu
         + Install Python 3.6
               + Note: I already had this installed
         + If you get really weird errors when running the pacman commands, try rebooting your computer, deleting the MSYS folder, and reinstalling.

cd C:\gtk-build\github\gvsbuild

Use install command for 64-bit system and Visual Studio 2019
python .\build.py build -p x64 --vs-ver 19 gtk3



GLib (Run-time, dev)
gettext-runtime (Run-time)
