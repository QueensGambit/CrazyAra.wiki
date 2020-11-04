

### Linux / Mac

```shell
export MXNET_PATH=<path_to_mxnet>/incubator-mxnet/
cd engine
mkdir build
cd build
cmake -DCMAKE_BUILD_TYPE=Release ..
make
```

### Windows

```shell
set MXNET_PATH=<path_to_mxnet>/incubator-mxnet/
set BLAZE_PATH=<path_to_blaze>/Blaze_3.6/
mkdir build
cd build
cmake -G "Visual Studio 15 2017 Win64" ..
msbuild CrazyAra.sln /p:Configuration=Release;Platform=x64 /maxcpucount
```