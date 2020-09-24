todo

Official instructions:
+ https://lcm-proj.github.io/build_instructions.html

1.  Install Visual Studio 
     + https://visualstudio.microsoft.com/ (tested with Visual Studio Community 2019)

2.  Setup GLib for Windows ([reference](http://www.gtk.org)). (Note: using gvsbuild instructions to work with Visual Studio. Follow the 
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
