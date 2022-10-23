<img src="pics/logo.png" width="950px">

--------------------------------------------------------------------------------

## According to the previous section, we have a well-founded of the basic grammar of CUDA/C++

In the section, the combination of CUDA/C++ with Pytorch will be introduced as following:

- Define the `**CPP**` file to declare functions in CUDA

- Define the `**CUDA**` for the logical of your idea
  
- Insert your operator into Pytorch


Usually, we should have a folder named your `**operator**` and a folder names `cuda` inside. In the folder `**cuda**`, the `**cpp**`  description file is made for declaring **cuda function** and **cuda**
file, ending with `**.cu**`, defines for implementation of your operator.

Now, we should have following sturture (Example in my project):

```
SwitchNN/
├── cuda
│   ├── __init__.py
│   ├── run.sh
│   ├── setup.py
│   ├── switch.py
│   ├── switch_kernel.cpp
│   ├── switch_kernel.cu
│   ├── tempCodeRunnerFile.py
│   └── test.py
└── demo.py
```




