
# OUTDATED AND IRRELEVANT, PLEASE WAIT FOR UPDATED DOCS

### Visual Studio and Libraries
## Visual Studio installation
Chairloader was developed using Visual Studio 2019. Visual Studio 2022 or later versions will likely work, but may have compatibility issues. To Begin modding ensure that you have installed Visual Studio 2019 or later **with** the C++ packages.

## External Libraries
### vcpkg

Chairloader uses vcpkg in order to install and manage some of the libraries used. 
- Download and install [vcpkg](https://github.com/Microsoft/vcpkg) in a low level directory _**as per the instructions on the github page**_
- Run the following commands from the directory where vcpkg is located:
```
./vcpkg.exe install boost:x64-windows 
./vcpkg.exe install pugixml:x64-windows
./vcpkg.exe install imgui[win32-binding,dx11-binding]:x64-windows
./vcpkg.exe install detours:x64-windows

./vcpkg.exe integrate install
```
(Note, the first command may take up to an hour to run) 

This will install the core necessary libraries for use with Visual Studio

## Chairloader Libraries

TODO: figure something out