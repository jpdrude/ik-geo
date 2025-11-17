# IK-Geo (Modified Fork)

This repository is a **modified fork** of the original [ik-geo](https://github.com/rpiRobotics/ik-geo) project, developed by Alexander J. Elias and John T. Wen at the Rensselaer Polytechnic Institute, Troy, NY.

## Purpose

This fork contains only the necessary C++ files from the original repository, filtered and modified for the specific purpose of building an unmanaged C++ library. This library is being integrated into the [Robot Components Grasshopper plugin](https://github.com/jpdrude/RobotComponents).

## Modifications

- **Filtered repository**: Only essential C++ source files and headers have been retained
- **Custom build configuration**: Adapted for integration with Robot Components
- The original functionality of ik-geo remains intact; only packaging and interface have been modified

## Building the Library

### Prerequisites

- **MSYS2** with MinGW-w64 (g++ compiler)
- **NLopt** library
- **Eigen** library

### Step-by-Step Build Instructions

#### 1. Install MSYS2

Download and install MSYS2 from https://www.msys2.org/

#### 2. Install Required Packages

Open ***MSYS2 MinGW 64-bit*** terminal and run:  
(Use Shift+Ins to paste)
```bash
pacman -S mingw-w64-x86_64-gcc
pacman -S mingw-w64-x86_64-nlopt
pacman -S mingw-w64-x86_64-eigen3
```

#### 3. Verify Installation

Check that dependencies are installed:
```bash
g++ --version
```

#### 4. Create Local Directories and Copy Dependencies

Create the required directory structure in your repository:  
(Make sure to use Unix-style file path like /c/msys64/ik-geo)
```bash
cd /path/to/ik-geo/cpp
mkdir -p libs
mkdir -p include
```

**Copy Eigen headers:**
```bash
cp -r /mingw64/include/eigen3/Eigen include/
```

**Copy NLopt library files:**
```bash
cp /mingw64/lib/libnlopt* libs/
```

Your repository structure should now look like:
```
cpp/
├── c_interface/
│   └── ikgeoInterface_GoFa.cpp
├── IK/
│   └── IK_2_parallel_2_intersecting.cpp
├── subproblems/
│   └── sp.cpp
├── utils.cpp
├── include/
│   └── Eigen/ (copied from MSYS2)
└── libs/
    └── libnlopt* (copied from MSYS2)
```

**Note:** The `libs/` and `include/` directories are excluded from version control (add them to `.gitignore`) due to license considerations. Each developer must install NLopt and Eigen via MSYS2 and copy the files locally.

#### 5. Navigate to Repository
```bash
cd /path/to/ik-geo
```

For example, if your repository is on D: drive:
```bash
cd /d/path/to/ik-geo
```

#### 6. Compile the DLL

Run the following command:
```bash
g++ -shared -o ikgeoInterface_GoFa.dll -O3 \
    c_interface/ikgeoInterface_GoFa.cpp \
    IK/IK_2_parallel_2_intersecting.cpp \
    subproblems/sp.cpp \
    utils.cpp \
    -I. \
    -Iinclude \
    -Llibs \
    -lnlopt \
    -std=c++17 \
    -Wall -Werror -Wextra -Wshadow -Wfatal-errors
```

**Compiler flags explained:**
- `-shared`: Create a shared library (DLL)
- `-o ikgeoInterface_GoFa.dll`: Output filename
- `-O3`: Optimization level 3
- `-I.`: Include current directory
- `-Iinclude`: Include the Eigen headers from local `include/` directory
- `-Llibs`: Search for libraries in local `libs/` directory
- `-lnlopt`: Link against NLopt library
- `-std=c++17`: Use C++17 standard
- `-Wall -Werror -Wextra -Wshadow -Wfatal-errors`: Enable all warnings and treat them as errors

#### 7. Verify Build

After successful compilation, you should have `ikgeoInterface_GoFa.dll` in your current directory.

### .gitignore Configuration

Add the following to your `.gitignore` file to exclude dependencies from version control:
```
libs/
include/Eigen/
*.dll
```

### Troubleshooting

**Library not found errors:**
- Ensure you've copied the NLopt library files to `libs/` directory
- Verify files exist: `ls libs/`
- Check that `libnlopt.a` or similar files are present

**Include errors:**
- Verify Eigen headers are copied to `include/Eigen/`
- Check directory contents: `ls include/Eigen/`

**Linking errors:**
- Verify all `.cpp` files listed in the compile command exist
- Check that file paths are correct relative to your current directory

**Path issues in MSYS2:**
- Windows paths like `D:\folder` should be accessed as `/d/folder` in MSYS2
- Use forward slashes `/` instead of backslashes `\`

**Copy command fails:**
- Ensure MSYS2 packages are installed before copying
- Check paths: `/mingw64/include/eigen3/` and `/mingw64/lib/`

## Original Project

For the complete ik-geo project, including other language implementations, full documentation, and examples, please visit:
- **Original Repository**: https://github.com/rpiRobotics/ik-geo
- **Original Authors**: Alexander J. Elias and John T. Wen
- **Institution**: Rensselaer Polytechnic Institute, Troy, NY

## License

This project retains the original BSD 3-Clause License from ik-geo. See [LICENSE](LICENSE) file for details.

## Integration

This library is used in: https://github.com/jpdrude/RobotComponents