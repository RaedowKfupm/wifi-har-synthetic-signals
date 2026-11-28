# Synthetic Signals: Augmenting WiFi-Based Human Activity Recognition

A team research project from the KAUST Academy AI Program (2025). We adapted a published diffusion model for radio signals, **RF-Diffusion**, to generate synthetic WiFi signal data, then used that data to augment a small real dataset and train an activity-recognition classifier.

> **Note:** The source code is not available. This repository documents the project through its poster and this write-up.

![Project poster](poster.png)

[View the poster as a PDF](poster.pdf)

## The problem

WiFi-based Human Activity Recognition (HAR) detects what people are doing from changes in wireless signals. It is a non-intrusive, privacy-preserving alternative to cameras and wearables, with uses in healthcare monitoring, elderly assistance and smart homes.

Robust HAR models need large, diverse datasets. Collecting WiFi data is easy, but labelling and preparing it for training is slow and labour-intensive.

## Our approach

We adapted **RF-Diffusion** ([Chi et al., ACM MobiCom 2024](https://arxiv.org/abs/2404.09140)), a diffusion model designed for generating RF signals, to produce realistic synthetic WiFi samples. The pipeline:

1. **Data collection** from WiFi transmitters and receivers
2. **Preprocessing** into the original dataset
3. **Diffusion synthesis** to generate augmented samples
4. **Combining** real and synthetic data
5. **Training a downstream classifier** for activity recognition
6. **Evaluating** both the generated signals and the classifier

## Results

Synthetic signal quality: **SSIM 0.95**, **FID 12.3**.

| Method | SNR (dB) | Accuracy (%) | FID ↓ |
| --- | --- | --- | --- |
| RF-Diffusion (adapted) | 28.5 | 95.2 | 12.3 |
| GAN-based | 24.1 | 87.6 | 18.7 |
| VAE-based | 21.8 | 82.3 | 25.1 |
| Traditional | 19.2 | 76.8 | 31.4 |

Compared with the strongest baseline (GAN-based), the diffusion approach gave a **7.6-point accuracy gain**, a **34% FID reduction** and a **4.4 dB SNR improvement**.

## Future work

- **Multi-band extension:** support wider frequency ranges
- **Real-time generation:** optimise for low-latency applications
- **Few-shot learning:** reduce how much real data is needed

## Team

- Raed Abumostafa (team lead)
- Abdullah Alnaqbi
- Ahemad Fatani
- Abdulmajeed Alqarni

**Supervisor:** Mubashar Muhammed

### My role

I led the team: I coordinated tasks across our four members, ran our meetings, and was the main point of contact with our mentor on progress and next steps.

## Acknowledgements

The diffusion model is based on:

> Guoxuan Chi, Zheng Yang, Chenshu Wu, Jingao Xu, Yuchong Gao, Yunhao Liu, Tony Xiao Han. **RF-Diffusion: Radio Signal Generation via Time-Frequency Diffusion.** ACM MobiCom 2024. [arXiv:2404.09140](https://arxiv.org/abs/2404.09140)

Thanks to KAUST Academy and our supervisor for their support throughout the program.
