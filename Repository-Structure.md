## Top-level folders
The following folders are in the repository: 

	docs/	The TeX files for building the OBPMark specification. 
	src/	Source files for each of the benchmarks. 
	data/	Contains the input and verification data for each benchmark.
	config/ Contains the configuration values for the different code compilations.
	tools/ Tool folder containing useful programs to be use for development, verification and testing of the OBPMark benchmark.

## Benchmark folders
The benchmarks are organised in the following structure: 

	src/1.1-image/
	src/1.2-radar/
	src/2.1-data_compression/
	src/2.2-image_compression/
	src/2.3-hyperspectral_compression/   -- TBA.
	src/3.1-aes_encryption/
	src/4.1-dvbs2x_modulation/		-- TBA.
	src/4.2-dvbs2x_demodulation/		-- TBA.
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

