# PSMix: Robust Point Cloud Recognition through Spectral Domain Mixing

**ICML 2026** · Xin Wei, Qin Yang, Hongji Zhao, Fei Gao, Mingrui Zhu, Nannan Wang, and Xinbo Gao

**[Official PyTorch implementation → weixmath/PSMix](https://github.com/weixmath/PSMix)** · [Paper (PMLR)](https://proceedings.mlr.press/v306/wei26ad.html)

This repository is the original link listed in the paper. For source code, installation, and training and evaluation instructions, see the official implementation linked above.

## Overview

![PSMix architecture: point spectral mixing and spectral ratio label mixing](psmix-overview.png)

PSMix is a data augmentation method for robust 3D point cloud recognition. It uses the spherical harmonic transform to mix point clouds in the spectral domain, preserving global shape while varying local details. It also uses adversarial rotation optimization during training to improve robustness to changes in orientation. The paper evaluates PSMix on ModelNet-C and ScanObjectNN-C.

## Citation

```bibtex
@inproceedings{wei2026psmix,
  title     = {{PSMix}: Robust Point Cloud Recognition through Spectral Domain Mixing},
  author    = {Wei, Xin and Yang, Qin and Zhao, Hongji and Gao, Fei and
               Zhu, Mingrui and Wang, Nannan and Gao, Xinbo},
  booktitle = {Proceedings of the 43rd International Conference on Machine Learning},
  year      = {2026}
}
```
