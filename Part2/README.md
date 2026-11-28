# Hello World from Tracy Ghosn

## Build and run on macOS

```zsh
mkdir -p Executable
clang++ -std=c++17 "Source Code/main.cpp" -o Executable/helloworld-macos
./Executable/helloworld-macos
```

The program prints `Hello, World from Tracy Ghosn!`.

## Build the Windows installer on macOS

Install `mingw-w64` and `msitools` with Homebrew if needed. From this folder,
build the 32-bit Windows executable and package it with `wixl`.

```zsh
mkdir -p Executable MSI_Package
i686-w64-mingw32-g++ -std=c++17 -O2 -static "Source Code/main.cpp" -o Executable/helloworld.exe
wixl -v -a x86 -o MSI_Package/helloworld_Tracy_Ghosn.msi Package.wxs
```

## Run the installed app on Windows

Open `MSI_Package/helloworld_Tracy_Ghosn.msi` to install the app. On 64-bit
Windows, run the installed executable from PowerShell.

```powershell
& "${env:ProgramFiles(x86)}\HelloWorldTracyGhosn\helloworld.exe"
```
