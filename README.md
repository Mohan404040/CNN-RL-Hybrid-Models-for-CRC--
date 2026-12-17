# Reinforcement Learning for Adaptive CNN Training | Colorectal Histopathology

<div align="center">

<a href="https://github.com/Mohan404040"><img src="https://github.com/Mohan404040.png?size=110" width="95" alt="Mohan V S GitHub profile avatar" /></a>

**Mohan V S** · AI & Robotics · Dayananda Sagar University, Bengaluru

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Inter&size=19&duration=3400&pause=1000&color=2F81F7&center=true&vCenter=true&width=730&lines=Deep%20Learning%20%2B%20Reinforcement%20Learning;Adaptive%20Learning%20Rate%20Research)](https://git.io/typing-svg)

[GitHub](https://github.com/Mohan404040) · [LinkedIn](https://www.linkedin.com/in/mohan077/) · [Portfolio](https://mohan-v-s-aiml-portfolio.lovable.app/)

</div>

---

 ![Python](https://img.shields.io/badge/Python-Research_Toolkit-3776AB?logo=python&logoColor=white) ![Focus](https://img.shields.io/badge/Focus-AI%2FML-4C78A8) ![RL](https://img.shields.io/badge/RL-PPO%20%7C%20A2C%20%7C%20DQN%20%7C%20SAC-7957D5)

## Research objective
Can a reinforcement-learning controller adapt a CNN's **learning rate during training** and improve training dynamics for colorectal histopathology classification? This project explores RL-guided optimization on Kather 2016 tissue images, rather than treating RL as a replacement for the image classifier.

## Experimental design
- **Vision backbones:** DenseNet121, MobileNetV2, ResNet and EfficientNetB4.
- **RL approaches explored:** DQN, PPO, A2C and Soft Actor-Critic (SAC).
- **Feedback loop:** observe training/validation behaviour → choose an LR adjustment → continue CNN training → evaluate the outcome.

### Notebook index
The implementation notebooks are in [`CNN-RL_Hybrid_Models_for_CRC-main/`](CNN-RL_Hybrid_Models_for_CRC-main/), including:

| Notebook | Experiment |
|---|---|
| `DENSENET+SAC.ipynb` | DenseNet + SAC |
| `DenseNet+DQN.ipynb` | DenseNet + DQN |
| `DenseNet121+A2C_.ipynb` | DenseNet + A2C |
| `mobile+DQN.ipynb` | MobileNet + DQN |
| `MobileNet+PPO.ipynb` | MobileNet + PPO |
| `MobileNetV2+SAC.ipynb` | MobileNet + SAC |
| `resnet+ppo.ipynb` | ResNet + PPO |
| `efficientB4+A2C.ipynb` | EfficientNetB4 + A2C |

## Reported findings
The academic project evidence records a **PPO–ConvNeXt experiment** with **98.3% training** and **96.8% validation** accuracy. That value is reported from the project evidence, **not presented as a fresh benchmark run or an independently verified result of every notebook in this repository**.

## How to explore
Open the relevant notebook in Colab/Kaggle, connect the Kather 2016 dataset and verify the notebook's paths, package versions, and compute settings before running. Compare results only under matched train/validation splits.

## Scope and limitations
Research prototype for computational histopathology, not a clinical diagnostic product. Training conditions and RL configurations can vary between notebooks.

## Researcher
**Mohan V S** · AI & Robotics · Dayananda Sagar University. See also the [CNN baseline repository](https://github.com/Mohan404040/CNN_BASELINE_MODLES_FOR_CRC-).

[GitHub](https://github.com/Mohan404040) · [LinkedIn](https://www.linkedin.com/in/mohan077/) · [Portfolio](https://mohan-v-s-aiml-portfolio.lovable.app/)
