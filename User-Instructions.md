# Build Instructions

In the top of the project there is the compile_all.sh bash script that is use for the compilation of all of the code of the benchmark. By default when the script is call without arguments, the script will compile all of the different implementation for all of the benchmarks.

Also the script support other arguments for selecting what benchmarks to compile:

- **all**: Compile all of the benchmarks. Equal to be left blank.
- **cpu**: Compile only the CPU sequential version of the benchmarks.
- **openmp**: Compile only the OpenMP version of the benchmarks.
- **cuda**: Compile only the CUDA version of the benchmarks.
- **opencl**: Compile only the OpenCL version of the benchmarks.
- **hip**: Compile only the HIP version of the benchmarks.
- **allcuda**: Compile CPU, OpenMP and CUDA.
- **allopencl**: Compile CPU, OpenMP and OpenCL.
- **allhip**: Compile CPU, OpenMP and HIP.
- **clean**: Clean all of the compiled files.

Alternatively, use can use the makefile in the top of the project for compile each  of the different code versions, supported makefile options are:

- **cpu**    : Compiles all of the benchmarks for CPU sequential execution
- **openmp** : Compiles all of the benchmarks for CPU parallel execution
- **opencl** : Compiles all of the benchmarks for GPU execution (OpenCL)
- **cuda**   : Compiles all of the benchmarks for GPU execution (CUDA)
- **hip**    : Compiles all of the benchmarks for GPU execution (HIP)
- **clean**  : Cleans all of the object files and executables

Finally you can compile each of the benchmarks individually by using the makefile in the src/ directory of each of the benchmarks. The makefile in the src folder of each of the benchmarks support the following options:

- **cpu**    : Compiles the benchmark for CPU sequential execution
- **openmp** : Compiles the benchmark for CPU parallel execution
- **opencl** : Compiles the benchmark for GPU execution (OpenCL)
- **cuda**   : Compiles the benchmark for GPU execution (CUDA)
- **hip**    : Compiles the benchmark for GPU execution (HIP)
- **clean**  : Cleans all of the object files and executables

## Compile Configurations

In the root of the project there is a folder called *config* that contains the configuration files for the compilation of the benchmarks. Each of the configuration files contains the compilation flags for the different versions of the benchmarks. The configuration files are:

- **all.config**: Contains the common compilation folder location for all of the benchmarks as well as pointing to the configuration files for the different versions of the benchmarks.

- **common.config**: Contains the common compilation flags for the shared C code for all of the benchmarks.

- **cpu.config**: Contains the compilation flags for the CPU sequential version of the benchmarks.

- **openmp.config**: Contains the compilation flags for the OpenMP version of the benchmarks including the default number of threads to use.

- **cuda.config**: Contains the compilation flags for the CUDA version of the benchmarks including the compute capability of the GPU to use and path to the CUDA SDK.

- **opencl.config**: Contains the compilation flags for the OpenCL version of the benchmarks including the OpenCL platform and path to the OpenCL SDK.

- **hip.config**: Contains the compilation flags for the HIP version of the benchmarks including the HIP compiler and path to the HIP SDK.

## Dependencies

The OBPMark benchmark uses CUDA, OpenCL and HIP for the GPU execution. So the installation of the CUDA, OpenCL and HIP SDK is required for the compilation of the GPU versions of the benchmarks and is a the user responsibility to install the correct version of the SDK for the GPU that is going to be used.

The CPU and OpenMP versions of the benchmarks are only dependant on the C++ compiler and the OpenMP library.



## Run Instructions

After successful build, binary executables can be found in the bin folder in each benchmark directory.

The executables are named as follows, first will be obpmark then the code of the benchmark followed by the name of the benchmark and the name of the ported version. For example, the executable for the 1.1-image benchmark for the CPU sequential version is named obpmark-1.1-image_cpu.

The executables can be run with the following arguments that are defined in each of the benchmarks README.md file:

- [1.1-image](https://github.com/OBPMark/OBPMark/tree/master/src/1.1-image/README.md)

- [1.2-radar](https://github.com/OBPMark/OBPMark/tree/master/src/1.2-radar/README.md)

- [2.1-data_compression](https://github.com/OBPMark/OBPMark/tree/master/src/2.1-data_compression/README.md)

- [2.2-image_compression](https://github.com/OBPMark/OBPMark/tree/master/src/2.2-image_compression/README.md)

<!--- - [2.3-hyperspectral_compression](https://github.com/OBPMark/OBPMark/tree/master/src/2.3-hyperspectral_compression/README.md) --->

- [3.1-aes_encryption](https://github.com/OBPMark/OBPMark/tree/master/src/3.1-aes_encryption/README.md)

<!--- - [4.1-dvbs2x_modulation](https://github.com/OBPMark/OBPMark/tree/master/src/4.1-dvbs2x_modulation/README.md) --->

<!--- - [4.2-dvbs2x_demodulation](https://github.com/OBPMark/OBPMark/tree/master/src/4.2-dvbs2x_demodulation/README.md) --->

Some arguments are common to all of the benchmarks, these are:

- **-h** : Print the help message.
- **-t** : Print the execution time of the benchmark in human readable format.
- **-c** : Print the execution time of the benchmark in CSV format.

## Data Input

All of the benchmarks have a predefined input data set that is used for the execution of the benchmark. The input data set is located in the data/input_data directory. Inside of the directory there the different folders for each of the benchmarks. Each benchmark have different requirements for the input data set, so the input data set for each of the benchmarks is described in the README.md file of each of the benchmarks.

## Validation

All of the validation of the results is using the *diff* linux command. The golden  results of the benchmarks are stored in the data/verification_data directory. Inside of the directory there the different folders for each of the benchmarks golden results.

Also in the project is a set of tools to ease the validation of the results. The tools are located in the tools/ directory. 

All of the tools functions and uses are described in the [Tools](Tools.md) page.
