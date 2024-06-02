### Mainly Needed Packages
* Fortran Compiler
* C/C++ Compiler
* MPI Library
* MKL Math Library

>Individual components of Intel oneAPI can be downloaded [here]( https://www.intel.com/content/www/us/en/developer/articles/tool/oneapi-standalone-components.html). For slow connections choose the offline version.


### Installation
* The first step will be to download the all necessary packages: [Fortran Compiler](https://registrationcenter-download.intel.com/akdlm/IRC_NAS/fd9342bd-7d50-442c-a3e4-f41974e14396/l_fortran-compiler_p_2024.1.0.465_offline.sh); [C/C++ Compiler](https://registrationcenter-download.intel.com/akdlm/IRC_NAS/b6f11fab-a0ff-4d44-a5a0-ed59d0fa971c/l_dpcpp-cpp-compiler_p_2024.1.2.504_offline.sh); [MKL Math Library](https://registrationcenter-download.intel.com/akdlm/IRC_NAS/2f3a5785-1c41-4f65-a2f9-ddf9e0db3ea0/l_onemkl_p_2024.1.0.695_offline.sh); [MPI Library](https://registrationcenter-download.intel.com/akdlm/IRC_NAS/56b2dd0e-954d-4330-b0a7-b22992f7e6b7/l_mpi_oneapi_p_2021.12.1.8_offline.sh).

* The next step will proceed to installation, for this execute the follow command for each downloaded file.

`sudo sh FILE.sh  -a -s --eula accept`


***

There is a example script in this repository, [see it!](https://github.com/nnardoto/phD-UFES/blob/main/Intel/Intel-Instalation.sh)