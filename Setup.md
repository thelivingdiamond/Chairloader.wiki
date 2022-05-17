# Visual Studio and Libraries
## Visual Studio installation
Chairloader was developed using Visual Studio 2019. Visual Studio 2022 or later versions will likely work, but may have compatibility issues. To Begin modding ensure that you have installed Visual Studio 2019 or later **with** the C++ packages.

## External Libraries
### VCPKG and BOOST

Chairloader uses vcpkg in order to install and manage some of the libraries used. 
- Download and place [vcpkg](https://github.com/Microsoft/vcpkg) in a low level directory as per the instructions on the github page
- Run the following commands from the directory where vcpkg is located:

`./vcpkg.exe install boost:x64-windows` (Note, this command may take up to an hour to run)

`./vcpkg.exe install pugixml:x64-windows`

`./vcpkg.exe install imgui[win32-binding,dx11-binding]:x64-windows`

`./vcpkg.exe integrate install` 

This will install the core necessary libraries for use with Visual Studio

PugiXML: The source and header files from the src folder (`pugixml.hpp, pugiconfig.hpp, pugixml.cpp`) can simply be added to your project directory and included in your visual studio project. To use simply add `#include "pugixml.hpp"` to your code. 

ImGui: The entire zip release can be unzipped and placed in your project directory. Make sure to include the files in your visual studio project so they will be compiled. Then in order to use you it you will need to include `imgui.h`. You will likely also want to include `misc/cpp/imgui_stdlib.h` in order to use std::string with the InputText object. 