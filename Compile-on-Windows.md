## 1. Install dependencies

To compile this project you will need:

* [Visual Studio 2019 or higher](https://visualstudio.microsoft.com/vs/). Make sure to check "Desktop development with C++" and "Universal Windows Platform development" are installed
* A [git](https://gitforwindows.org/) client 
* CMake (through [Scoop](https://scoop.sh/) is recommended)

## 2. Clone repository and submodules 

```bash
git clone https://github.com/patriciogonzalezvivo/glslViewer.git
cd glslViewer
git submodule init
git submodule update
```

## 3. Create a Visual Studio Project

```bash
cmake .
```

This will create a `.sln` solution file which you can open with Visual Studio.

## 4. Compile

Once you open the `.sln` solution file in Visual Studio, you can compile it by using <kbd>Ctrl+Shift+B</kbd>.

If you use Visual Studio C++ Build Tools, you can compile it by running `cmake --build . --target ALL_BUILD` from the repository root, which builds glslViewer into the repository's `Debug` directory.

## 5. Install

To launch glslViewer from any path on your system, move `glslViewer.exe` into a System Path folder.

For that you have two options:

* adding the folder where `glslViewer.exe` is into your System Path [for which you can follow this directions](https://www.architectryan.com/2018/03/17/add-to-the-path-on-windows-10/)
* moving `glslViewer.exe` to an existing System Path folder

**Note**: If you are installing in WSL2, other users have pointed to [this article as a useful resource](https://aalonso.dev/blog/how-to-use-gui-apps-in-wsl2-forwarding-x-server-cdj) 