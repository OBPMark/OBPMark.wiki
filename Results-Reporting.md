# Results Reporting
TBA.


## Generated Output

Each benchmark by default will generate a set of metrics that can be used to compare the performance of different implementations.

Each benchmark will print the following values for each run:

- **General Section**
  - **Device**:  name of the device used to run the benchmark
  - **Name**:  name of benchmark
  - **Implementation**:  name of implementation launched
  - **Launch parameters**:  parameters used to define the size and type of the benchmark
-  **Benchmark Metrics**
   -  **Elapsed time execution**:  time to execute the computation part of the benchmark in milliseconds (In Implementations without memory copy, this is the same as the total execution time)
   -  **Total execution time**: Total time to execute the benchmark in milliseconds
   -  **Throughput**:  throughput of the benchmark that depending of the type of input data can be in MB/s or in MPixel/s

An example of the output of the benchmark is the following:

``` console
Using device: Generic device
============ OBPMark #1.1 Image Calibration and Correction ============
Implementation          = CPU
width                   = 1024 
height                  = 1024 
num_frames              = 10 


Benchmark metrics:
Elapsed time execution = 1518.43 ms
Total execution time = 1518.43 ms
Throughput = 0.69 Mpixel/s

Done. Outputs written to output_10_1024_cpu.bin
```