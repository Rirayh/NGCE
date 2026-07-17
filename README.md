# Multi-View Graph Clustering via Node-Guided Contrastive Encoding

Official PyTorch implementation of **Multi-View Graph Clustering via Node-Guided Contrastive Encoding (NGCE)**, published at ICML 2025.

Yazhou Ren, Junlong Ke, Zichen Wen, Tianyi Wu, Yang Yang, Xiaorong Pu, and Lifang He

[[Paper](https://proceedings.mlr.press/v267/ren25a.html)] [[PDF](https://raw.githubusercontent.com/mlresearch/v267/main/assets/ren25a/ren25a.pdf)]

## Abstract

Multi-view clustering has gained significant attention for integrating multi-view information in multimedia applications. With the growing complexity of graph data, multi-view graph clustering (MVGC) has become increasingly important. Existing methods primarily use graph neural networks (GNNs) to encode structural and feature information, but applying GNNs within contrastive learning poses specific challenges, such as integrating graph data with node features and handling both homophilic and heterophilic graphs. To address these challenges, this paper introduces Node-Guided Contrastive Encoding (NGCE), a novel MVGC approach that leverages node features to guide embedding generation. NGCE enhances compatibility with GNN filtering, effectively integrates homophilic and heterophilic information, and strengthens contrastive learning across views. Extensive experiments demonstrate its robust performance on six homophilic and heterophilic multi-view benchmark datasets.

## Requirements

The released environment uses PyTorch 2.0.0 with CUDA 11.8. Install the dependencies with:

```bash
pip install -r requirements.txt
```

## Data and pretrained models

- Download the benchmark datasets from [Google Drive](https://drive.google.com/drive/folders/1oPAd6qOTARHk3nbYLRGKJbjbHtGEPCe0?usp=drive_link) and place them in `./data/`.
- Download the trained model files from [Google Drive](https://drive.google.com/drive/folders/1jdFKhcLkcsLNGYKygU-fw8zODCmvZZBL?usp=drive_link) and place them in `./pkl/`.

## Usage

The default configuration trains NGCE on DBLP:

```bash
python NGCE.py
```

To run another dataset, change `matadata` in `NGCE.py` to one of `acm`, `dblp`, `imdb`, `chameleon`, `texas`, or `wisconsin`. Dataset-specific hyperparameters are provided in `settings.py`.

## Citation

If this work is useful in your research, please cite:

```bibtex
@inproceedings{pmlr-v267-ren25a,
  title     = {Multi-View Graph Clustering via Node-Guided Contrastive Encoding},
  author    = {Ren, Yazhou and Ke, Junlong and Wen, Zichen and Wu, Tianyi and Yang, Yang and Pu, Xiaorong and He, Lifang},
  booktitle = {Proceedings of the 42nd International Conference on Machine Learning},
  pages     = {51421--51435},
  year      = {2025},
  volume    = {267},
  series    = {Proceedings of Machine Learning Research},
  publisher = {PMLR},
  url       = {https://proceedings.mlr.press/v267/ren25a.html}
}
```
