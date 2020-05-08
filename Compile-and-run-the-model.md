# System requirements

System with the following hardware is requested as a minimum:

- OS: Windows 7 64-bit or Linux 3.16 64-bit

- CPU: Intel Core i5 or AMD a10

- RAM: 8 GB System Memory

- GPU: Nvidia GeForce GTX 960

Some software packages with versions listed below or newer are also
essential:

- Nvidia CUDA Toolkit 7.5

- CMake 3.2

- GCC 4.8 or Visual Studio 2013

- Python 3.6

# Steps for compiling and running the model


The user should have knowledge of using CMake, Make and Microsoft Visual Studio. The procedures for compiling the code are
1. Download and install the latest version of CMake. For how to use CMake, please refer to: https://cmake.org
2. Creat a sub-folder with the name 'build' in the folder ‘hipims-cuda’.
3. Run CMake with setting the output directoty to 'build'.
4. Generate project files using CMake.
5. For windows, the VS project file will be in the folder 'build'. For linux, the Makefile will be in the folder 'build' as well.
6. Compile HiPIMS using VS or Make.
7. The executable files will be in 'release/bin'
8. Put executable files, input and output in the same folder and run the model.

## Example for compiling hipims on a Linux system

Tested for: Release v1.0.1 on system with Ubuntu 16.04, GCC 5.5.0, CMake 3.5.1 and CUDA Toolkit 10.0

```
cd hipims
mkdir build
cd build
cmake -D CUDA_TOOLKIT_ROOT_DIR=/usr/local/cuda-10.0 ..
make
```