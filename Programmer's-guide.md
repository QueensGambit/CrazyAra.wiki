Programmer's guide
------------------

Thanks for your interest in this repository as a programmer.

## First steps

* It's recommended to open the source code of this repository with an integrated development environment (IDE).
The IDE which is mainly used for developing this project is [Pycharm](https://www.jetbrains.com/pycharm/).
_But you can also use a different IDE such as [spyder](https://www.spyder-ide.org/) or advanced text editors like [vim](https://www.vim.org/) or [Notepad++](https://notepad-plus-plus.org/)._

* Make sure you have installed the dependencies by following the [installation guide](https://github.com/QueensGambit/CrazyAra/wiki/Installation-Guide).

* Copy and rename the `DeepCrazyhouse/configs/main_config_sample.py` to `DeepCrazyhouse/configs/main_config.py` and adjust the paths to the correct location on your file system. The first entries to change are `model_architecture_dir` and `model_weights_dir`.

* The most important source files of this project are the files which are included in a release.

* You can find more details about the code structure in the following [README.md](https://github.com/QueensGambit/CrazyAra/blob/master/DeepCrazyhouse/src/README.md#L10).

* If you want to create a PR which includes jupyter notebook files, make sure that you don't commit the output of the cells by using the script `ipynb_output_filter.py` of the following repository. T
  * https://github.com/toobaz/ipynb_output_filter

The repository includes instructions on how to set-up an automatic workflow.
