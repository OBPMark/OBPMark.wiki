## Top-level folders
The following folders are in the repository: 

	docs/	The TeX files for building the OBPMark specification. 
	src/	Source files for each of the benchmarks. 
	data/	Contains the input and verification data for each benchmark.

## Benchmark folders
The benchmarks are organised in the following structure: 

	src/1.1-image/
	src/1.2-radar/
	src/2.1-data_compression/
	src/2.2-image_compression/
	src/2.3-hyperspectral_compression/
	src/3.1-aes_encryption/
	src/4.1-fir_filter/
	src/4.2-fft/
	src/4.3-convolution/
	src/4.4-matrix_multiplication/
	src/5.1-object_detection/
	src/5.2-cloud_screening/
	src/common/

## Benchmark source folder structure
Each benchmark source folder contains has the following structure:

	README			Basic readme file for benchmark. 
	Makefile		Benchmark main Makefile, with reference to the top-level OBPMark Makefile.
	include/		Common header files
	src/			Source code
	src/ports/cpu/		Sequential C implementation for single-core CPUs. Normally the "golden reference".

Additional, pending on the porting status, the benchmark may have source sub-folders for additional ported versions:

	src/ports/openmp/ 	OpenMP parallel version for CPUs and GPUs.
	src/ports/opencl/	OpenCL parallel version for GPUs.
	src/ports/cuda/		CUDA parallel versions for GPUs.
	src/ports/hip/		HIP parallel versions.

