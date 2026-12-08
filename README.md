# Gowin EDA toolchain

This project builds a docker image for development Gowin FPGA based projects.

It includes the following tools:

| Tool | Purpose |
| ---- | ------- |
| Ubuntu 22.04 LTS core | OS Version specified by Gowin |
| Build Tools | C/C++ x86 native compiler and tools |
| Gowin EDA | FPGA development |
| OpenFPGALoader | Flashing / Programming devices |
| slang | LSP (language support) and linting |
| verilator | SystemVerilog code formatting (not LSP) |
| iverilog | Simulation / testbenches |
| xPack GCC riscv64 | GCC cross compiler for pivorv32 soft-core|

#### Pre-requisites
Download the Gowin EDA tools from Gowin, these are behind a login wall at the time of writing, put these in the same folder as `build.sh` and ensure that
the name in the DockerFile is the same as the download.  Eg: `ARG GOWIN_EDA=./Gowin_V1.9.11.03_Education_Linux.tar.gz`

This is copied into the docker image and extracted during the build process.


#### Building The Image

Run ```./build.sh``` to build the image.  

If you get a 404 error from any downloads then likely the target filename (usually release version number) has changed.  Check for an updated release.

#### DevContainer
There is a devcontainer.json file in the repo for use with VS Code, see the VS Code online help for details of how to use this.  The devcontainer will ensure all the correct tools and extensions are available for the project and installs an OS which is usable by the Gowin EDA tools.