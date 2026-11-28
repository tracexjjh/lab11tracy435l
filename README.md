# Lab 11 Build, Package, and Run

Run the commands from the Lab 11 folder unless a step specifies otherwise.

## Part 2 Windows MSI

### Step 1. Compile the Windows executable

On macOS, run `brew install mingw-w64 msitools` if you need the compiler
and MSI builder. Then run these commands in zsh.

```zsh
mkdir -p Part2/Executable
i686-w64-mingw32-g++ -std=c++17 -O2 -static \
  "Part2/Source Code/main.cpp" -o Part2/Executable/helloworld.exe
```

### Step 2. Build the MSI package

`wixl` reads `Package.wxs` and bundles the executable, README, and help file.

```zsh
mkdir -p Part2/MSI_Package
(cd Part2 && wixl -v -a x86 -o MSI_Package/helloworld_Tracy_Ghosn.msi Package.wxs)
```

### Step 3. Install and run the packaged app

On Windows, open PowerShell in the Lab 11 folder. Run the installer and
approve the Windows prompt if it appears. The first command waits for the
installation to finish before you run the second.

```powershell
Start-Process msiexec.exe -ArgumentList '/i', '.\Part2\MSI_Package\helloworld_Tracy_Ghosn.msi' -Wait
& "${env:ProgramFiles(x86)}\HelloWorldTracyGhosn\helloworld.exe"
```

Expected output is `Hello, World from Tracy Ghosn!`.

## Part 3 Debian package

### Step 1. Compile the Linux executable

On macOS, start Docker Desktop and run this command in zsh. GCC runs in
an amd64 Ubuntu container and saves it as `Part3/Executable/helloworld`.

```zsh
mkdir -p Part3/Executable
docker run --rm --platform linux/amd64 \
  --mount "type=bind,source=$PWD/Part3,target=/work" \
  --workdir /work ubuntu:24.04 sh -ec '
    apt-get update
    DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends gcc libc6-dev
    gcc -o Executable/helloworld "Source Code/helloworld.c"
  '
```

On an amd64 Debian or Ubuntu system with GCC installed, compile directly.

```sh
mkdir -p Part3/Executable
gcc -o Part3/Executable/helloworld "Part3/Source Code/helloworld.c"
```

### Step 2. Build the DEB package

On macOS, run `brew install dpkg` if you need `dpkg-deb`. Copy the compiled
binary into the package tree and build the archive.

```sh
mkdir -p Part3/myapp/usr/local/bin Part3/DebianPackage
install -m 0755 Part3/Executable/helloworld Part3/myapp/usr/local/bin/helloworld
dpkg-deb --root-owner-group --build Part3/myapp Part3/DebianPackage/helloWorld_TracyGhosn.deb
```

### Step 3. Install and run the packaged app

On an amd64 Debian or Ubuntu system, install the `.deb` and run the app.

```sh
sudo apt install ./Part3/DebianPackage/helloWorld_TracyGhosn.deb
/usr/local/bin/helloworld
```

On macOS, run these commands in zsh to install and run the `.deb` in Docker.

```zsh
docker run --rm --platform linux/amd64 \
  --mount "type=bind,source=$PWD/Part3/DebianPackage,target=/packages,readonly" \
  ubuntu:24.04 sh -ec '
    dpkg -i /packages/helloWorld_TracyGhosn.deb
    /usr/local/bin/helloworld
  '
```

Expected output is `Hello, World from Tracy_Ghosn!`.
