# Installing ersem-fabm0d on Linux

Suppose the required repositories were cloned in `~/Github/`; compilers, cmake, and netcdf libraries were installed.
A temporary directory `~/build/` is used for building processes. The executable will be installed in `~/local/fabm-ifort/0d/bin/` for Intel ifort and `~/local/fabm-gfortran/0d/bin` for gfortran. 
See the [official instructions](https://ersem.readthedocs.io/en/latest/developers/fabm0d-dev.html).

## Cloning fabm, ersem, and gotm repositories

To get the source codes, clone **gotm** and its submodule once. We will not modify the gotm source codes.

```bash
cd ~/Github
mkdir gotm
cd gotm
git clone git@github.com:jsasaki-utokyo/code.git  # v6.0 branch (default) required
cd code
git submodule update --init --recursive
```

Next, clone **fabm** and **ersem**. 

```bash
cd ~/Github
git clone git@github.com:jsasaki-utokyo/fabm.git  # main branch (default)
git clone git@github.com:jsasaki-utokyo/ersem.git # main branch (default)
```

To modify source codes, create and checkout a new topic branch.

## Installing with ifort or gfortran

Edit the following executable bash script **install_ersem_fabm0d.sh** and execute like `./install_ersem_fabm0d.sh`.
This script may be added in `Github/fabm/src/drivers/0d/`.

```bash
#!/bin/bash
# install_ersem_fabm0d.sh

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

# Installing ersem-gotm on Linux

Following **Installing ersem-fabm0d on Linux** above, cloning fabm, ersem, and gotm repositories. See the [official instructions](https://ersem.readthedocs.io/en/latest/developers/gotm-dev.html).

## Installing with ifort or gfortran

Edit the following executable bash script **install_ersem_gotm.sh** and execute like `./install_ersem_gotm.sh`.
This script may be added in `Github/fabm/src/drivers/gotm/`.

```bash
#!/bin/bash
# install_ersem_gotm.sh

CMAKE_FLAG=""
while getopts ":f:" flag; do
    case "${flag}" in
        f) CMAKE_FLAG=${OPTARG};;
    esac
done

CPU="$(nproc)"
FABM_HOST=gotm
# Select ifort or gfortran
CMAKE_Fortran_COMPILER=ifort
# FFLAGS=-O3
GOTM_BASE=~/Github/gotm/code
FABM_ERSEM_BASE=~/Github/ersem
FABM_BASE=~/Github/fabm/
CMAKE_INSTALL_PREFIX=~/local/fabm-${CMAKE_Fortran_COMPILER}/${FABM_HOST}

echo "Building GOTM-FABM-ERSEM"
rm -rf ~/build  # Delete if exits.
mkdir ~/build && cd ~/build
cmake $GOTM_BASE -DFABM_BASE=$FABM_BASE -DFABM_ERSEM_BASE=$FABM_ERSEM_BASE -DCMAKE_Fortran_COMPILER=$CMAKE_Fortran_COMPILER -DCMAKE_INSTALL_PREFIX=$CMAKE_INSTALL_PREFIX -DCMAKE_BUILD_TYPE=$CMAKE_BUILD_TYPE $CMAKE_FLAG
make install -j $CPU
```


