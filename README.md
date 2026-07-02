# Demo2Tutorial-Unofficial

<div align="center">

**Unofficial PyTorch Reproduction of**  
# Demo2Tutorial: From Human Experience to Multimodal Software Tutorials

[CVPR 2026 / arXiv 2026]  
![Python](https://img.shields.io/badge/Python-3.10%2B-blue) ![PyTorch](https://img.shields.io/badge/PyTorch-2.x-ee4c2c) ![License](https://img.shields.io/badge/License-MIT-green) ![Status](https://img.shields.io/badge/Unofficial-Reproduction-orange)

[Paper](https://arxiv.org/abs/2606.03951) · [Project / Reference](https://github.com/showlab/Demo2Tutorial) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Bai_Demo2Tutorial_From_Human_Experience_to_Multimodal_Software_Tutorials_CVPR_2026_paper.pdf) · [Issues](https://github.com/StaryMoon/Demo2Tutorial-Unofficial/issues)

</div>

> This is an **unofficial** implementation maintained by [@StaryMoon](https://github.com/StaryMoon). If this repository helps your reading, reproduction, or course project, please consider giving it a star and following my GitHub profile.

## Paper / Project Preview

<p align="center">
  <img src="assets/paper-preview.png" alt="Demo2Tutorial-Unofficial paper or project page preview" width="900">
</p>

<sub>Image source: public paper/project page screenshot, [Project / Reference](https://github.com/showlab/Demo2Tutorial). Captured/organized on 2026-07-02. This repository is unofficial and is not affiliated with the paper authors.</sub>

## At a Glance

| Item | Details |
|---|---|
| Paper | Demo2Tutorial: From Human Experience to Multimodal Software Tutorials |
| Venue / Source | CVPR 2026 / arXiv 2026 |
| Focus | This repository organizes a PyTorch implementation for Demo2Tutorial: From Human Experience to Multimodal Software Tutorials, focusing on multimodal software tutorial generation... |
| Repository type | Unofficial PyTorch reproduction starter |
| Local entry point | `python scripts/smoke_test.py` |



## News

- **2026-06-10**: Initial public release with model interfaces, configuration, smoke test, and reproduction roadmap.

## Overview

This repository organizes a PyTorch implementation for **Demo2Tutorial: From Human Experience to Multimodal Software Tutorials**, focusing on multimodal software tutorial generation from screen recordings and action traces. The codebase is structured like a standard research repository so that each paper component can be replaced, tested, and extended independently.

Main goals:

- provide a clean PyTorch module layout for the paper;
- keep training, inference, evaluation, and configuration entry points explicit;
- track paper-reported metrics separately from local reproduction logs;
- make it easy for contributors to fill in missing paper-specific details.

## Repository Structure

```text
Demo2Tutorial-Unofficial/
├── configs/
│   └── default.yaml
├── scripts/
│   └── smoke_test.py
├── src/demo2tutorial_unofficial/
│   ├── __init__.py
│   └── model.py
├── README.md
├── requirements.txt
└── pyproject.toml
```

## Installation

```bash
git clone https://github.com/StaryMoon/Demo2Tutorial-Unofficial.git
cd Demo2Tutorial-Unofficial
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

For CUDA-enabled experiments, install the PyTorch build matching your CUDA version from the official PyTorch website before installing the rest of the dependencies.

## Quick Check

Run the minimal forward-pass check:

```bash
python scripts/smoke_test.py
```

Expected output:

```text
output: (...)
loss: ...
```

This confirms that the package import path, model interface, and tensor flow are working.

## Data Preparation

Create a local data directory:

```bash
mkdir -p data checkpoints outputs
```

Recommended layout:

```text
data/
├── train/
├── val/
└── test/
```

Dataset-specific converters will be added under `scripts/` as the reproduction becomes more complete. Please do not commit private datasets, downloaded checkpoints, or generated outputs.

## Training

Current minimal module usage:

```python
import torch
from demo2tutorial_unofficial import StarterConfig, UnofficialModel, reconstruction_loss

config = StarterConfig(hidden_dim=128, num_layers=2, num_heads=4)
model = UnofficialModel(config)
optimizer = torch.optim.AdamW(model.parameters(), lr=1e-4)

x = torch.randn(2, 3, 64, 64)
token_ids = torch.randint(0, config.vocab_size, (2, 8))
target = torch.zeros(2, config.output_dim)

pred = model(x, token_ids=token_ids)
loss = reconstruction_loss(pred, target)
loss.backward()
optimizer.step()
```

Full training scripts will be added as paper-specific datasets and loss terms are implemented.

## Inference

```python
import torch
from demo2tutorial_unofficial import UnofficialModel

model = UnofficialModel().eval()
with torch.no_grad():
    x = torch.randn(1, 3, 64, 64)
    y = model(x)
print(y.shape)
```

## Evaluation

Planned evaluation entry points:

```bash
python scripts/smoke_test.py
# future:
# python scripts/evaluate.py --config configs/default.yaml --ckpt checkpoints/model.pt
```

Metrics and protocols will follow the original paper as closely as possible. Paper-reported values and local reproduction values should be kept in separate columns.

## Paper Results

For copyright and license clarity, this repository links to the original paper figures and tables instead of redistributing screenshots copied from the PDF. The table below tracks the paper-reported result locations so readers can quickly compare against future local logs.

| Result Type | Paper Location | Source |
|---|---|---|
| Main quantitative comparison | Main paper tables | Original paper / project page |
| Ablation study | Ablation section | Original paper / project page |
| Qualitative examples | Main paper figures and supplement | Original paper / project page |

## Reproduction Log

| Date | Config | Dataset Split | Metric | Value | Notes |
|---|---|---|---:|---:|---|
| 2026-06-10 | `configs/default.yaml` | smoke check | forward pass | ok | package interface validation |

## Implementation Status

- [x] Package layout and install metadata
- [x] Core PyTorch module interfaces
- [x] Config file and smoke test
- [ ] Dataset-specific preprocessing
- [ ] Paper-specific losses and heads
- [ ] Training script
- [ ] Evaluation script
- [ ] Model zoo / checkpoints
- [ ] Reproduction logs

## Model Zoo

| Model | Checkpoint | Config | Notes |
|---|---|---|---|
| default | TBA | `configs/default.yaml` | compact implementation interface |

## Citation

If you find this repository useful, please cite the original paper:

```bibtex
@article{demo2tutorialunofficial,
  title = {Demo2Tutorial: From Human Experience to Multimodal Software Tutorials},
  author = {Zechen Bai, Zhiheng Chen, Yiqi Lin, Kevin Qinghong Lin, Difei Gao, Xiangwu Guo, Xin Wang, Mike Zheng Shou},
  year = {2026},
  note = {CVPR 2026 / arXiv 2026}
}
```

## Acknowledgements

- Thanks to the authors of **Demo2Tutorial: From Human Experience to Multimodal Software Tutorials** for the original research.
- This repository is inspired by standard open-source PyTorch research codebases.
- The implementation is unofficial and all paper names, datasets, and trademarks belong to their respective owners.

## License

This repository is released under the MIT License. The original paper, datasets, official code, and project assets remain governed by their own licenses.

## Keywords

gui-agent, multimodal-tutorial, screen-recording, software-agent, pytorch, cvpr-2026, unofficial-pytorch, reproduction
