# Setup Chairloader Development Environment

### Visual Studio (Recommended)

**Make sure you have Visual Studio 2017 or later installed!**

1. Clone Chairloader to a directory of your choice.

2. Download and install [vcpkg](https://github.com/microsoft/vcpkg) to a directory of your choice
   - We recommend following the instructions vcpkg provides on choosing an appropriate directory
3. Download and run [CMake GUI](https://cmake.org/download/)
   - Create `build` directory in Chairloader directory (wherever you cloned Chairloader to earlier).
   - Select the Chairloader source code directory as "Where is the source code".
   - Select the `build` directory as "Where to build the binaries".
   - Press "Configure"
   - Select "Specify toolchain file for cross-compiling". Set the toolchain file to `.../vcpkg/scripts/buildsystems/vcpkg.cmake`. You may find this file wherever you installed vcpkg 
     - if you missed this step the first time you may use `File --> Delete Cache` in the CMake GUI and then reboot the program to configure the toolchain file 
     - *During the first configuration vcpkg will download and build the appropriate required libraries. This may take a while.*
   - Setting the `PREY_DLL_DIR` CMake Variable will allow the CMake project to directly deploy Chairloader.dll to your Prey installation.
   - Press "Configure" and "Generate".
4. Open `build\Chairloader.sln` in VS (or using "Open Project" in CMake GUI).
5. Build --> Build Solution