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

This will create a `.sln` solution file which you can open with Visual Studio

## 4. Compile

Once you open the `.sln` solution file on Visual Studio, you can compile it by using `Ctr`+`Shift`+`B`.

## 5. Install

In order to launch glslViewer anywhere on your system (doesn't matter in which directory you are in the terminal/console) you will need to find the `glslViewer.exe` into a System Path folder.

For that you have two options:
* adding the folder where `glslViewer.exe` is into your System Path [for which you can follow this directions](https://www.architectryan.com/2018/03/17/add-to-the-path-on-windows-10/)
* moving `glslViewer.exe` to an existing System Path folder

**Note**: If you are installing in WSL2, other users have pointed to [this article as a useful resource](https://aalonso.dev/blog/how-to-use-gui-apps-in-wsl2-forwarding-x-server-cdj) 