
Model architecture
------------------

In CrazyAra v0.2.0 a newly designed architecture was used which is called **RISE** for short.

It incorporates new ideas and techniques described in recent papers for Deep Learning in Computer Vision.

| | | 
|:--------|:-------|
| **R**esneXt      | He et al. - 2015 - Deep Residual Learning for Image Recognition.pdf - https://arxiv.org/pdf/1512.03385.pdf
|            | Xie et al. - 2016 - Aggregated Residual Transformations for Deep Neurarl Networks - http://arxiv.org/abs/1611.05431|
| **I**nception | Szegedy et al. - 2015 - Rethinking the Inception Architecture for ComputerVision - https://arxiv.org/pdf/1512.00567.pdf)
|       | Szegedy et al. - 2016 - Inception-v4, Inception-ResNet and the Impact of Residual Connections on Learning - https://arxiv.org/pdf/1602.07261.pdf)|
| **S**queeze | Hu et al. - 2017 - Squeeze-and-Excitation Networks - https://arxiv.org/pdf/1709.01507.pdf)|
| **E**xcitation | Hu et al. - 2017 - Squeeze-and-Excitation Networks - https://arxiv.org/pdf/1709.01507.pdf)|

The proposed model architecture has fewer parameters, faster inference and training time while maintaining an equal amount of depth
compared to the architecture proposed by DeepMind (19 residual layers with 256 filters).
On our 10,000 games benchmark dataset it achieved a lower validation error using the same learnig rate and optimizer settings.

| RISE-Architecture (CrazyAra v0.2)            |  Vanilla-Resnet Architecture(CrazyAra v0.1)                                     |
:-------------------------:|:-------------------------:
![lr-schedule](https://raw.githubusercontent.com/QueensGambit/CrazyAra/master/etc/media/wiki/CrazyAra_v02/architecture/Rise_Architecture.png)  |  ![lr-schedule](https://raw.githubusercontent.com/QueensGambit/CrazyAra/master/etc/media/wiki/CrazyAra_v02/architecture/alpha_zero_model_7x256_compact.png)

