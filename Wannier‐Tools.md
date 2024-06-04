# Packages and Compiler for Easiest Way Install 
* Cmake package
* [Arpack-ng](https://github.com/opencollab/arpack-ng)
* [Intel MKL Library](https://github.com/nnardoto/phD-UFES/wiki/Intel-Compilers-and-Libraries)
* [Intel MPI Library](https://github.com/nnardoto/phD-UFES/wiki/Intel-Compilers-and-Libraries)
* [Intel Fortran Compiler](https://github.com/nnardoto/phD-UFES/wiki/Intel-Compilers-and-Libraries)


# Wannier-Tools Installation
_***Make sure all packages are installed!***_

1. Download the Wannier-Tools package. If is your first time here prefer a released version instead of pre-release version. At time of this tutorial the most newer release is [V2.7.0](https://github.com/quanshengwu/wannier_tools/releases)
```
wget https://github.com/quanshengwu/wannier_tools/archive/refs/tags/v2.7.0.tar.gz
```

2. Extract the downloaded file
```
tar -xzvf v2.7.0.tar.gz
```

3. Navigate to `scr` directory
```
cd wannier_tools-2.7.0/src
```

4. Choose the appropriate `makefile`. Probably the intel-mpi is the best choice.
```
cp Makefile.intel-mpi Makefile
```

5. Edit the Makefile so that the `ARPACK` variable be defined as follows. _***For arpack-ng compilation see the next topic***_
```
ARPACK=/path/to/libarpack.a
```

6. Finally, compile the wannier-tools and be happy!
```
make
```

## Arpack-ng Installation 
1. The first step is follow the [Intel packages Installation](https://github.com/nnardoto/phD-UFES/wiki/Intel-Compilers-and-Libraries) guide 

2. Download [arpack-ng](https://github.com/opencollab/arpack-ng) code
```
git clone https://github.com/opencollab/arpack-ng.git
```
3. Enter in arpack-ng directory, and create a directory named `build`

```
cd arpack-ng
mkdir build
cd build
```

5. Source the Intel-OneAPI 
```  
source /opt/intel/oneapi/setvars.sh
```

6. Compile the arpack-ng package
```
cmake -DCMAKE_Fortran_COMPILER=ifort
make
```

7. Check if `libarpack.a` was created 
```
ls libarpack.a
```