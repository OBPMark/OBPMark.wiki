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

## Dependencies

The OBPMark benchmark uses CUDA, OpenCL and HIP for the GPU execution. So the installation of the CUDA, OpenCL and HIP SDK is required for the compilation of the GPU versions of the benchmarks and is a the user responsibility to install the correct version of the SDK for the GPU that is going to be used.

The CPU and OpenMP versions of the benchmarks are only dependant on the C++ compiler and the OpenMP library.

For the tools that are used for the verification of the results, only the tool *image_converter* that is written in Python 3 requires some dependencies. The dependencies are:

- opencv-python >= 4.5.1.48
- numpy >= 1.22.2
- astropy >= 5.0.4

All of the dependencies are also listed in the requirements.txt file.

All of the tools functions and uses are described in the [Tools](Tools.md) page.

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

## Data Input Usage

## Data Input Generation

## Validation
