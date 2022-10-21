**2.1. Installation of drivers**

Install the OpenVino runtime package:
* https://docs.openvinotoolkit.org/

_To install OpenVino on Windows you may need to use compability mode Windows 7 for the installation executable._

**2.2. Setup the environment variables**

For the OpenVino 2022 version:
```
OpenVINO_DIR=/opt/intel/openvino_2022/runtime/cmake
```

For the OpenVino 2021 version (deprecated):
```
OPEN_VINO_PATH=/opt/intel/openvino_2021/
ngraph_DIR=/opt/intel/openvino_2021/deployment_tools/ngraph/cmake/
InferenceEngine_DIR=/opt/intel/openvino_2021/deployment_tools/inference_engine/share
```

---
Next part:
* [3. Build _CrazyAra_ binary](https://github.com/QueensGambit/CrazyAra/wiki/3.-Build-CrazyAra-binary)
