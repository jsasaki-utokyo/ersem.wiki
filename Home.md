# Installing ersem-fabm0d on Linux

Suppose the required repositories were cloned in `~/Github/`; compilers, cmake, and netcdf libraries were installed.

A temporary directory `~/build/` is used for building processes. The executable will be installed in `~/local/fabm/0d/bin/`. 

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

## Intel ifort

```bash
export GOTM_BASE=~/Github/gotm/code
export FABM_ERSEM_BASE=~/Github/ersem
export FABM_HOST=0d
export CMAKE_Fortran_COMPILER=ifort

rm -rf ~/build  # Delete if exits.
mkdir ~/build && cd ~/build
cmake ~/Github/fabm/src/drivers/0d -DGOTM_BASE=$GOTM_BASE -DFABM_ERSEM_BASE=$FABM_ERSEM_BASE -DFABM_HOST=$FABM_HOST -DCMAKE_Fortran_COMPILER=$CMAKE_Fortran_COMPILER
make install -j 4  # Argument of -j is the number of available cores
```
