<h1 align="center"> Policy Entropy Manipulation </h1>

This repository contains the **official implementation** of **"Revisiting Stochastic Noise of Policy Entropy In Reinforcement Learning"** based on [HARL](https://github.com/PKU-MARL/HARL). 





## Installation

### Install PER

Detailed instruction is in [HARL](https://github.com/PKU-MARL/HARL) repository.

```shell
conda create -n harl python=3.8
conda activate harl
# Install pytorch>=1.9.0 (CUDA>=11.0) manually
git clone https://github.com/anonymous5281/per.git
cd per
pip install -e .
```




## Usage

### Training on Existing Environments

To train an algorithm on a provided environment, please follow `examples/train_PEM.sh`

```shell
python train_PEM.py --algo PEMhappo --env smacv2 --exp_name test --beta -0.3
```
