# Installing ersem-fabm0d on Linux

Suppose the required repositories were cloned in `~/Github/`; compilers, cmake, and netcdf libraries were installed.
A temporary directory `~/build/` is used for building processes. The executable will be installed in `~/local/fabm/0d/bin/`. 
See the [official instruction](https://ersem.readthedocs.io/en/latest/developers/fabm0d-dev.html)

## Clone fabm, ersem, and gotm repositories

First, clone **gotm** and its submodule once. The gotm source codes will not be modified by ourselves.

```bash
cd ~/Github
mkdir gotm
cd gotm
git clone git@github.com:jsasaki-utokyo/code.git  # v6.0 branch (default) required
cd code
git submodule update --init --recursive
```

Then, clone **fabm** and **ersem**.

```bash
cd ~/Github
git clone git@github.com:jsasaki-utokyo/fabm.git  # main branch (default)
git clone git@github.com:jsasaki-utokyo/ersem.git # main branch (default)
```

To modify source code, create and checkout a new topic branch.

## Installing with ifort or gfortran

```bash
#!/bin/bash

CMAKE_FLAG=""
while getopts "f:" flag; do
    case "${flag}" in
        f) CMAKE_FLAG=${OPTARG};;
    esac
done

CPU="$(nproc)"
FABM_HOST=0d

# Select ifort or gfortran
CMAKE_Fortran_COMPILER=ifort
# FFLAGS=-O3

GOTM_BASE=~/Github/gotm/code
FABM_ERSEM_BASE=~/Github/ersem
FABM_BASE=~/Github/fabm/src/drivers/$FABM_HOST
# CMAKE_BUILD_TYPE=Debug

CMAKE_INSTALL_PREFIX=~/local/fabm-${CMAKE_Fortran_COMPILER}/${FABM_HOST}

echo $CMAKE_FLAG

rm -rf ~/build  # Delete if exits.
mkdir ~/build && cd ~/build
cmake $FABM_BASE -DGOTM_BASE=$GOTM_BASE -DFABM_ERSEM_BASE=$FABM_ERSEM_BASE -DFABM_HOST=$FABM_HOST -DCMAKE_Fortran_COMPILER=$CMAKE_Fortran_COMPILER -DCMAKE_INSTALL_PREFIX=$CMAKE_INSTALL_PREFIX -DCMAKE_BUILD_TYPE=$CMAKE_BUILD_TYPE $CMAKE_FLAG
make install -j $CPU
```
