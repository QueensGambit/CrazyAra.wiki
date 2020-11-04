_CrazyAra_ can be build in different modes:
* `MODE_CRAZYHOUSE`: Build with crazyhouse only support" (default)
* `MODE_CHESS`: Build with chess + chess960 only support"
* `MODE_LICHESS`: Build with lichess variants support"
* `MODE_POMMERMAN`: Build with [Pommerman](https://www.pommerman.com/) support

and different neural network inference back-ends:
* `BACKEND_TENSORRT`: Build with TensorRT back-end (default)
* `BACKEND_MXNET`: Build with MXNet backend (Blas/IntelMKL/CUDA/TensorRT) support
* `BACKEND_TORCH`: Build with Torch backend (CPU/GPU) support

Only one of these mode can be active at a time with the exception that `BACKEND_MXNET` and `BACKEND_TENSORRT` can be active at a time.
By default the native TensorRT back-end without MXNet is used.

The CMake option `USE_RL` allows building the executable with reinforcement learning support and requires additional dependencies for exporting the generated data set.

For all options, please refer to [**CMakeLists.txt**](https://github.com/QueensGambit/CrazyAra/blob/master/engine/CMakeLists.txt).