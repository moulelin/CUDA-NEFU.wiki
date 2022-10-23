<img src="pics/logo.png" width="950px">

--------------------------------------------------------------------------------
# Tutorial

## NVIDIA capability

The following table lists the major metrics regarding performance for a few selected GPUs.

| GPU  | compute capability |  memory capacity  |  memory bandwidth  |  double-precision peak FLOPs | single-precision peak FLOPs |
|:------------|:---------------|:--------------|:-----------------|:------------|:------------------|
| Tesla P100         | 6.0 | 16 GB | 732 GB/s | 4.7 TFLOPs | 9.3 TFLOPs|
| Tesla V100         | 7.0 | 32 GB | 900 GB/s | 7 TFLOPs  | 14 TFLOPs |
| GeForce RTX 2070   | 7.5 | 8 GB  | 448 GB/s | 0.2 TFLOPs| 6.5 TFLOPs|
| GeForce RTX 2080ti | 7.5 | 11 GB | 732 GB/s | 0.4 TFLOPs| 13 TFLOPs|
-----------

We notice that the double precision performance of a GeForce GPU is only 1/32 of its single-precision performance.

--------

Prerequisites of this presentation (can be learned during this presentation): 

- Basic CUDA  grammar
- Basic CUDA programming in C++
- Basic knowledge in using Linux systems

## Basic concepts

1. The GPU and the CPU are connected together through the PCIe bus to work together. The location of the CPU is called the `host`, and the location of the GPU is called the `device`.

    ![](pics/CToG.png)  
  The **execution procedure** of a typical CUDA program is as follows:
   
   - **Allocate host memory** and initialize data
  
    - Allocate device memory and copy data from **host to device**
  
    - Call the `**CUDA kernel function**` to complete the specified operation on the device

    - Copy the operation result on the device to the host

    - **Free memory** allocated on device and host.


2. The structure of Memory consists of Grid => Block = > Thread
   
    ![](pics/structure.png) 
