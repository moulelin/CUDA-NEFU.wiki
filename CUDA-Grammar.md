<img src="pics/logo.png" width="950px">

--------------------------------------------------------------------------------
# Tutorial
A major version number corresponds to a major GPU architecture and is also named after a famous scientist. See the following table.

| Major compute capability  | architecture name |   release year  |
|:------------|:---------------|:--------------|
| `X=1` | Tesla | 2006 |
| `X=2` | Fermi | 2010 |
| `X=3` | Kepler | 2012 |
| `X=5` | Maxwell | 2014 |
| `X=6` | Pascal | 2016 |
| `X=7` | Volta | 2017 |
| `X.Y=7.5` | Turing | 2018 |
| `X=8` | Ampere | 2020 |

-----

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
All threads started by a **kernel** are called a grid. Threads on the same grid share the same global memory space. The grid is the first thread structure. **Hierarchy**, and the grid can be divided into many thread blocks (block), a thread block contains many threads, which is the second level. The two-layer organization structure of threads is shown in the figure below. **Both grid and block are variables defined as `dim3` type**, `dim3` can be regarded as a structure variable containing three unsigned integer (x, y, z) 

    ![](pics/structure.png) 


## Basic grammar

First, we add necessary library and define main function

```
#include <stdio.h>

.....

int main(void)
{
    hello_from_gpu<<<1, 1>>>();
    cudaDeviceSynchronize();
    return 0;
}
```

Then, we have a frame and we define a kernal function as following:

```

__global__ void hello_from_gpu()
{
    printf("Hello World from the GPU!\n");
}

```

Combine those parts, the whole code should be as following:

```
#include <stdio.h>

__global__ void hello_from_gpu()
{
    printf("Hello World from the GPU!\n");
}

int main(void)
{
    hello_from_gpu<<<1, 1>>>();
    cudaDeviceSynchronize();
    return 0;
}

```

Now, we can try advance version:


```

#include <stdio.h>

__global__ void hello_from_gpu()
{
    const int bid = blockIdx.x;
    const int tid = threadIdx.x;
    printf("Hello World from block %d and thread %d!\n", bid, tid);
}

int main(void)
{
    hello_from_gpu<<<2, 4>>>();
    cudaDeviceSynchronize();
    return 0;
}

```

Block index and thread indexs will be outputed in the sereen

Note: `** cudaDeviceSynchronize() **` is to synchronize the data from device to host


