# Setup Chairloader Development Environment

### Visual Studio (Recommended)

**Make sure you have Visual Studio 2017 or later installed!**

1. Clone Chairloader to a directory of your choice.

2. Download and install [vcpkg](https://github.com/microsoft/vcpkg) to a directory of your choice
   - We recommend following the instructions vcpkg provides on choosing an appropriate directory
3. Download and run [CMake GUI](https://cmake.org/download/)
   - Select the Chairloader source code directory (wherever you cloned Chairloader to earlier)
   - Set the toolchain file to `.../vcpkg/scripts/buildsystems/vcpkg.cmake`. You may find this file wherever you installed vcpkg 
      - if you missed this step the first time you may use `File --> Delete Cache` in the cmake GUI and then reboot the program to configure the toolchain file 

   - Setting the `PREY_PATH` CMake Variable will allow the cmake project to directly deploy Chairloader.dll to your prey installation
   - Build binaries to `\build` within directory
   - *During the first build vcpkg will download and install the appropriate required libraries. This may take a while (the boost libraries are very large)*
4. Open `build\Chairloader.sln` in VS
5. Set working directory to `<ProjectPath>\Data` for each project that has a data folder
    - Open Project Settings --> In the "Configuration" dropdown, click "All Configurations" --> Go to Configuration Properties --> Debugging --> Set "Working Directory" to `<ProjectPath>\Data`
6. Build --> Build Solution