
Installation Guide
------------------

First download `CrazyAra_X.X.X.zip` file and extract it:
* https://github.com/QueensGambit/CrazyAra/releases

CrazyAra's main component is a neural network which is used to find promising moves and to evaluate a given position. The neural network weights are stored in as a `model-*.params`-file which is downloadable in the release section.
Put the `model-*.params`-file in the `CrazyAra_X.X.X/model/params/` directory.
The `CrazyAra_X.X.X/model/symbol/` directory should contain a model `.json` file which has the same name prefix as `.params` and describes the network architecture.

The code is based on python. For running we recommend using a python 3 environment by either downloading it from:
* https://www.python.org/

If you're a developer it's recommended to install anaconda python 3 which brings many default packages and a jupyter notebook environment. 
* https://anaconda.org/anaconda/python

or miniconda which is a more compact version of anaconda:
* https://conda.io/miniconda.html

CrazyAra uses MXNET as it's Deep Learning Framework.

Please follow the installation instructions on:
* https://mxnet.apache.org/install/

You must install a version >= 1.3.1 otherwise you will get an error when loading neural network weights like:

`MXNetError: Cannot find argument 'count_include_pad'`

If you have an Intel-CPU it's recommended to install the mkl-version MXNET via:
`pip install mxnet-mkl==1.X.X` (where X stands for the version number).
If you have also a NVIDIA graphics card please use
`pip install mxnet-cu92mkl==1.X.X` (for this you must have CUDA (https://developer.nvidia.com/cuda-zone) and preferably CUDNN (https://developer.nvidia.com/cudnn) configured on your system).

It's recommended to install the most recent mxnet verison on your system.
You can check which is the most recent version on:
https://pypi.org/project/mxnet/

#### Verifying a working MXNET-Installation

After installing `mxnet`. You can check if it works correctly using the following commands on your `terminal/cmd.exe`

```
python
from mxnet import nd
nd.array(((1,2,3),(5,6,7)))
```
this should result in an output like this
```
[[ 1.  2.  3.]
 [ 5.  6.  7.]]
<NDArray 2x3 @cpu(0)>
```
* Trouble-Shooting:
If this doesn't work you might need to install `cython` as well by typing:
`pip install cython`

The remaining dependency packages are python-chess by niklasf (https://github.com/niklasf/python-chess) which can be installed via:
`pip install python-chess`
and numpy `pip install numpy`

#### Verifying a working environment
![terminal_uci](https://raw.githubusercontent.com/QueensGambit/CrazyAra/master/etc/media/wiki/Install_Guide/crazyara_uci_interface.png)


Next you can type: ``isready`` and should see the following output:
```
isready
self.symbol_path: ./model/symbol/model-1.25948-0.589-symbol.json
self.params_path: ./model/params/model-1.25948-0.589-0246.params
readyok
```
To start a prediction type
`position startpos`
and then `go`.

After some time you should get an output like this:
```
info nps 29 time 8782
info score cp 110 depth 9 nodes 257 time 8782 pv e2e4 e7e6 d2d4 d7d5 e4e5 g8e7 g1f3
bestmove e2e4
```

If you want to play against CrazyAra or let it play against other engines you can install Cute-Chess (https://cutechess.com/, https://github.com/cutechess/cutechess)
which is a graphical chess interface.

### Adding CrazyAra as an engine in CuteChess

After installing CuteChess go to `Tools - > Settings`
As the command you selected you python executable file.
For the working directory select the downloaded release directory.

![add_engine](https://raw.githubusercontent.com/QueensGambit/CrazyAra/master/etc/media/wiki/Install_Guide/cutechess_add_engine.png)

If everything is successful you should see the following settings under

`Configure Engine Tab->Advanced`

![engine_settings](https://raw.githubusercontent.com/QueensGambit/CrazyAra/master/etc/media/wiki/Install_Guide/engine_settings.png)

If the evaluation for one move takes too long on your hardware you can decrease the value for:

`nb_playouts_empty_pockets` and `nb_playouts_filled_pockets`.

For a more detailed description about the eninge settings please visit:

https://github.com/QueensGambit/CrazyAra/wiki/Engine-settings

For starting a new game select `Game -> New` and choose `crazyhouse` as the variant.
![start_new_game](https://raw.githubusercontent.com/QueensGambit/CrazyAra/master/etc/media/wiki/Install_Guide/start_new_game.png)

_If you run into any issue feel free to create a Github-Issue._