# The quickest and most minimal hipSYCL installation

If you need to install hipSYCL quickly with minimal dependencies, you can use the following commands.

This will install hipSYCL into the current working directory in a VERY minimal configuration:
The installation will only support CPU and no LLVM compiler acceleration of SYCL kernels.

For production use and performance, this may not be ideal, but if you just quickly want to have a SYCL implementation, it might be perfect.

The only dependencies required are:
 * Your default system compiler must support C++17 and OpenMP
 * You need to have installed the boost.context and boost.fiber libraries, including development files (e.g. on Ubuntu, the libboost-all-dev package).
 * python 3
 * cmake

Make sure these dependencies are satisfied and then execute:

```
cd /directory/where/you/wish/to/install/hipsycl
curl https://raw.githubusercontent.com/illuhad/hipSYCL/develop/install/scripts/hipsycl-minimal-install.sh
sh ./hipsycl-minimal-install.sh
```
