# OBPMark Benchmarks
This page contains short descriptions of the benchmarks included in OBPMark.

For the full descriptions see the OBPMark Technical Note.

## Benchmark #1: Image Processing
Application-level image processing benchmarks are defined, based on typical on-
board image processing functions that try to represent the typical algorithms and functions that are used in scientific remote sensing applications.

### Benchmark #1.1: Image Calibration and Correction
This benchmark is intended to represent typical on-board processing tasks necessary for panchromatic imaging instruments in scientific remote sensing applications, such as deep-space telescopes with long exposure times.

Frames from several acquisitions are pre-processed individually, then co-registered and summed to create a final image output.

This benchmark follows a typical image processing pipeline, that simulates the processing of a single frame of data from a scientific remote sensing instrument. The processing pipeline includes the following steps resumed in the following figure:

![1.1: Image Calibration and Correction ](images/obpmark_pipeline-General_pipeline.drawio.png)


### Benchmark #1.2: Radar Image Processing
This benchmark is intended to cover the generation of images from raw radar data. It follows the range-Doppler algorithm for synthetic-aperture radar (SAR).

The generated image will be created after the quantization of the radar data using the Range-Doppler algorithm. The image will be created by the following steps:

1.  Range compression
2.  Corner turn (Matrix transposition)
3.  Azimuth compression
4.  Corner turn (Matrix transposition)
5.  Multilook (Spatial binning)

## Benchmark #2: Standard Compression
The "Standard Compression Algorithm" benchmarks are included to give a guideline on specific profiles and data sets to use for measuring the computing performance of software and hardware implementations of the CCSDS standard compression algorithms.

The implementation considerations for the standard compression algorithms are already outlined in their respective CCSDS Blue Books and Green Books.

### Benchmark #2.1: CCSDS 121.0 Data Compression
This benchmark is the implementation of the standard compression algorithm CCSDS 121.0-B-3, Lossless Data Compression, Blue Book, Issue 3, Recommended Standard, August 2020.

This benchmark test the compression of a set of n-bit length data words using the aforementioned 121.0-B-3 standard compression algorithm. 

### Benchmark #2.2: CCSDS 122.0 Image Compression

This benchmark is the implementation of the standard compression algorithm CCSDS 122.0-B-2, Image Data Compression, Blue Book, Issue 2, Recommended Standard,
September 2017.

This benchmark test the compression of an image using the aforementioned 122.0-B-2 standard compression algorithm.

### Benchmark #2.3: CCSDS 123.0 Hyperspectral Image Compression
TBA.

## Benchmark #3: Standard Encryption
In the "Standard Encryption Algorithms" benchmark is included to give an example of software encryption implementations of well-known and widely used encryption algorithms.

### Benchmark #3.1: AES Encryption
The "AES Encryption" benchmark is based on the Advanced Encryption Standard (AES), Federal Information Processing Standards Special Publication 197 and CCSDS 3520-B-2, CCSDS Cryptographic Algorithms, Blue Book, Issue 2, Recommended Standard, August 2019 

This benchmark tests the compression of data in Counter Mode (CTR) and supporting all the possible key lengths as described in the aforementioned AES and CCSDS 3520-B-2 standards.

## Benchmark #4: Signal Processing 
TBA.

### Benchmark #4.1: DVB-S2X Modulation 
TBA. 

### Benchmark #4.2: DVB-S2X Demodulation
TBA. 