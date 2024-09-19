# Related Work 📚

Welcome to the **Related Work** section of our project!
Here, we've compiled a list of research papers, articles, and resources that are relevant to our project.
Feel free to explore these resources and contribute to the discussion! 📝💡

The list is divided into tiers based on their relevance &/Or interest:

## Tier 1: Conditioning diffusion models 🌟

- TODO: Look into mode collapse in denoising/diffusion processes

1. [Understanding and Improving Training-free Loss-based Diffusion Guidance](https://arxiv.org/abs/2403.12404v2)
    - Authors: Yifei Shen, Xinyang Jiang, Yezhen Wang, Yifan Yang, Dongqi Han, Dongsheng Li
    - [pdf](https://arxiv.org/pdf/2403.12404v2)
    - Comments: TODO

1. [No Training, No Problem: Rethinking Classifier-Free Guidance for Diffusion Models](https://arxiv.org/abs/2407.02687)
    - Authors: Seyedmorteza Sadat, Manuel Kansy, Otmar Hilliges, Romann M. Weber
    - [pdf](https://arxiv.org/pdf/2407.02687)
    - Comments: TODO

1. [Conditioning diffusion models by explicit forward-backward bridging](https://arxiv.org/abs/2405.13794)
    - Authors: Adrien Corenflos, Zheng Zhao, Simo Särkkä, Jens Sjölund, Thomas B. Schön.
    - [pdf](https://arxiv.org/pdf/2405.13794)
    - Comments: TODO

1. [Conditional Variational Diffusion Models](https://arxiv.org/abs/2312.02246)
    - Authors: Gabriel della Maggiora, Luis Alberto Croquevielle, Nikita Deshpande, Harry Horsley, Thomas Heinis, Artur Yakimovich
    - [pdf](https://arxiv.org/pdf/2312.02246)
    - Comments: TODO

1. [Universal guidance for diffusion models](https://arxiv.org/abs/2302.07121)
    - Authors: Arpit Bansal, Hong-Min Chu, Avi Schwarzschild, Soumyadip Sengupta, Micah Goldblum, Jonas Geiping, Tom Goldstein
    - Published: CVPR-Workshop 2023, [pdf](https://openaccess.thecvf.com/content/CVPR2023W/GCV/papers/Bansal_Universal_Guidance_for_Diffusion_Models_CVPRW_2023_paper.pdf)
    - Comments: Seems similar in spirit to Control-Net, Freedom, etc.
      Thus, inference & finetuning hack/approach.

1. [Inner Classifier-Free Guidance and Its Taylor Expansion for Diffusion Models](https://openreview.net/forum?id=0QAzIMq32X)
    - Authors: Shikun Sun, Longhui Wei, Zhicai Wang, Zixuan Wang, Junliang Xing, Jia Jia, Qi Tian
    - Published: ICLR 2024, [pdf](https://openreview.net/pdf?id=0QAzIMq32X)
    - Comments: 2nd order CFG, insights about conditional diffusion.

1. [CADS: Unleashing the Diversity of Diffusion Models through Condition-Annealed Sampling](https://openreview.net/forum?id=zMoNrajk2X)
    - Authors: Seyedmorteza Sadat, Jakob Buhmann, Derek Bradley, Otmar Hilliges, Romann M. Weber
    - Published: ICLR 2024, [pdf](https://openreview.net/pdf?id=zMoNrajk2X)
    - Comments: inference only afaiu

1. [Unveil Conditional Diffusion Models with Classifier-free Guidance: A Sharp Statistical Theory](https://arxiv.org/abs/2403.11968)
    - Authors: Hengyu Fu, Zhuoran Yang, Mengdi Wang, Minshuo Chen
    - [pdf](https://openreview.net/pdf?id=zMoNrajk2X)
    - Comments: Dense paper with a bunch of equations. Unclear if relevant insights.

---

1. [Add more]()
    - Authors:
    - Orgs:

[Go to top](./prior-work.md)

## Tier 2: Victor's interest 💡

- [Victor's interest pile](https://github.com/escorciav/genai-research-2024/blob/main/prior-work.md)

---

1. [Add more]()
    - Authors:
    - Orgs:

[Go to top](./prior-work.md)

## Tier 3: Diffusion Models for Inverse Problems 🌟

1. [Image Super-Resolution via Iterative Refinement](https://arxiv.org/abs/2104.07636)
    - Authors: Chitwan Saharia, Jonathan Ho, William Chan, Tim Salimans, David J. Fleet, Mohammad Norouzi
    - Orgs: Google Research
    - Domain: image super-resolution.

1. [Palette: Image-to-Image Diffusion Models](https://arxiv.org/abs/2111.05826)
    - Authors: Chitwan Saharia, William Chan, Huiwen Chang, Chris A. Lee, Jonathan Ho, Tim Salimans, David J. Fleet, Mohammad Norouzi
    - Orgs: Google Research
    - Domain: inpainting, decompression.

1. [Hierarchical Integration Diffusion Model for Realistic Image Deblurring](https://arxiv.org/abs/2305.12966)
    - Authors: Zheng Chen, Yulun Zhang, Ding Liu, Bin Xia, Jinjin Gu, Linghe Kong, Xin Yuan
    - Orgs: Shanghai Jiao Tong University, ETH Zürich, Bytedance Inc, Tsinghua University,Shanghai AI Laboratory, The University of Sydney, Westlake University.
    - Domain: image deblurring.
    - Published: NeurIPS, 2023 (Spotlight)
    - [Code](https://github.com/zhengchen1999/HI-Diff)
        - [pretrained models: G-Drive](https://drive.google.com/drive/folders/1X3oos6dmtDDo9IqC6SK5RiujMYE6Y22q?usp=drive_link)

1. [Prompt-tuning latent diffusion models for inverse problems](https://arxiv.org/abs/2310.01110)
    - Authors: Hyungjin Chung, Jong Chul Ye, Peyman Milanfar, Mauricio Delbracio
    - [ICLR'24 submission](https://openreview.net/forum?id=ckzglrAMsh), [pdf](https://arxiv.org/pdf/2310.01110)
    - Comments: TODO

1. [Edge-based Denoising Image Compression](https://arxiv.org/abs/2409.10978v1)
    - Authors: Ryugo Morita, Hitoshi Nishimura, Ko Watanabe, Andreas Dengel, Jinjia Zhou
    - Orgs: Hosei University (Japan), KDDI Research Inc. (Japan), Kaiserslautern-Landau & DFKI GmbH (Germany)
    - Comments: mentioned mode collapse

---

1. [Add more]()
    - Authors:
    - Orgs:

[Go to top](./prior-work.md)

## Tier 4: Textual Inversion ⚙️

1. [CLIP-VQDiffusion: Langauge Free Training of Text To Image generation using CLIP and vector quantized diffusion model](https://arxiv.org/abs/2403.14944v1)
    - Authors: Seungdae Han, Joohee Kim
    - Orgs: INFINIQ
    - [Code](https://github.com/INFINIQ-AI1/CLIPVQDiffusion)
    - Comments: Relevant prior work [LAFITE](https://arxiv.org/abs/2111.13792), [CLIP-GEN](https://arxiv.org/abs/2203.00386)

1. [Dreaming to Distill: Data-free Knowledge Transfer via DeepInversion](https://arxiv.org/abs/1912.08795)
    - Authors: Hongxu Yin, Pavlo Molchanov, Zhizhong Li, Jose M. Alvarez, Arun Mallya, Derek Hoiem, Niraj K. Jha, Jan Kautz
    - Orgs: NVIDIA, Princeton University, University of Illinois at Urbana-Champaign
    - [Code](https://github.com/NVlabs/DeepInversion)


1. [DreamBooth: Fine Tuning Text-to-Image Diffusion Models for Subject-Driven Generation](https://dreambooth.github.io/)
    - Authors: Nataniel Ruiz, Yuanzhen Li, Varun Jampani, Yael Pritch, Michael Rubinstein, Kfir Aberman
    - Orgs: Google Research

---

1. [Add more]()
    - Authors:
    - Orgs:

[Go to top](./prior-work.md)

## Tier H: Diffusion models get up to speed 🚀

> 🚧 TODO: paste Medhi's papers, plus relevant tutorials & videos that Victor used.

- CVPR Tutorial 1: Denoising Diffusion Models & Generative Learning Big Bang
    - Organizers: Karsten Kreis, Ruiqi Gao, Arash Vahdat.
    - [2022 Edition](https://cvpr2022-tutorial-diffusion-models.github.io/)
        - [Youtube video](https://www.youtube.com/watch?v=cS6JQpEY9cs)
    - [2023 Edition](https://cvpr2023-tutorial-diffusion-models.github.io/)
        - [Youtube video](https://www.youtube.com/watch?v=1d4r19GEVos)

- [Step-by-Step Diffusion: An Elementary Tutorial](https://arxiv.org/abs/2406.08929)

### Cookie cutter videos & posts

- [How I Understand Diffusion Models](https://www.youtube.com/watch?v=i2qSxMVeVLI), by Jia-Bin Huang

- [Diffusion blog posts saga](https://sander.ai/posts/), by Sander Dieleman.
    1. [Diffusion models are autoencoders](https://sander.ai/2022/01/31/diffusion.html)
    1. [Guidance: a cheat code for diffusion models](https://sander.ai/2022/05/26/guidance.html)
    1. [Perspectives on diffusion](https://sander.ai/2023/07/20/perspectives.html)
    1. [The geometry of diffusion guidance](https://sander.ai/2023/08/28/geometry.html)

- Other relevant blogs
    - [What are Diffusion Models?](https://lilianweng.github.io/posts/2021-07-11-diffusion-models/), by Lilian Weng.
    - [Diffusion-based deep generative models](https://jmtomczak.github.io/blog/10/10_ddgms_lvm_p2.html), by Jakub M. Tomczak.
    - [Score-based Models](http://yang-song.net/blog/2021/score/), by Yang Song.

### Tutorials & dense didactic material

- [Illustrated Diffusion](https://jalammar.github.io/illustrated-stable-diffusion/)
    - Authors: Jay Alammar

- [The Annotated Diffusion Model](https://huggingface.co/blog/annotated-diffusion)
    - Authors: Niels Rogge, Kashif Rasul

- [Tutorial on Diffusion Models for Imaging and Vision](https://arxiv.org/abs/2403.18103)
    - Authors: Stanley H. Chan

### Surveys

1. [State of the Art on Diffusion Models for Visual Computing](https://arxiv.org/abs/2310.07204)

---

1. [Add more]()
    - Authors:

[Go to top](./prior-work.md)

## Tier U: Uncategorized 📥

The following work hasn't been categorized, but it triggers an alarm among the keywords of interest:

`inverse problems`, `conditioning`, `personalization`, etc.

---

1. [Add more]()
    - Authors:
    - Orgs:

[Go to top](./prior-work.md)
