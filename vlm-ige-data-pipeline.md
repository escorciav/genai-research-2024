# Compositional VLM via Synthetic Data

## Data

Full res: `/home/nfs/datasets/openimages-v7-full-res`

This one is resize, but as tar files: `/home/nfs/y.ouali2022/data/openimages`

## Reference

### [Harlequin](https://openreview.net/forum?id=EZYvU2oC6J)
- Published: in [CVPRW 2024](https://syndata4cv.github.io/)
- Authors:
- Organizations:
- Resources: [pdf](https://openreview.net/pdf?id=EZYvU2oC6J), [data](https://pypi.org/project/harlequin-dataset/)
- Comments
  - Propose a data pipeline Annotation Generation Engine (AGE) & (train? & eval) Image Generation Engine (IGE)
  - They use FLickr30k dataset as test-bed for AGE+IGE for the purpose of improving color detection.
    They use Flickr30k labels & [GLIGEN](#gligen) to implement their generation pipeline
  - They validate their pipeline in COCO-Ref, enocuraging results for VLM color binding.

### [Auto Cherry-Picker](https://yichengchen24.github.io/projects/autocherrypicker/)
- Published: ???? 2024
- Authors: Yicheng Chen, Xiangtai Li, Yining Li, Yanhong Zeng, Jianzong Wu, Xiangyu Zhao, Kai Chen
- Organizations:
- Resources: [pdf](https://arxiv.org/pdf/2406.20085), [code](https://github.com/yichengchen24/ACP)
- Comments: TODO

### [GLIGEN](https://gligen.github.io/)
- Published: CVPR 2023
- Authors:
- Organizations:
- Resources: [pdf](), [code]()
- Comments: TODO

### [DiffAugment](https://arxiv.org/abs/2401.01387)
- Published: [ECCVW 2024](https://syntheticdata4cv.wordpress.com/)
- Authors: Parul Gupta, Tuan Nguyen, Abhinav Dhall, Munawar Hayat, Trung Le, Thanh-Toan Do
- Organizations: Monash University, Indian Institute of Technology Ropar
- Resources: [pdf](https://arxiv.org/pdf/2401.01387), [code (TBD)](https://github.com/Parul-Gupta/DiffAugmentForLTVRR)
- Comments: TODO

### [BoxDiff](https://arxiv.org/abs/2307.10816)

- BoxDiff: Text-to-Image Synthesis with Training-Free Box-Constrained Diffusion
- Published: ICCV 2023
- Authors: Jinheng Xie, Yuexiang Li, Yawen Huang, Haozhe Liu, Wentian Zhang, Yefeng Zheng, Mike Zheng Shou
- Organizations: Show Lab @ NUS, Jarvis Lab @ Tencent, KAUST AI
- Resources: [pdf](https://arxiv.org/pdf/2307.10816), [code](https://github.com/showlab/BoxDiff)
- Comments: TODO

### [Expressive T2I Gen with rich text](https://rich-text-to-image.github.io/)

- Published: ICCV 2023
- Authors: Songwei Ge, Taesung Park, Jun-Yan Zhu, Jia-Bin Huang
- Organizations: UMD 🇺🇸, Adobe Research, CMU
- Resources: [pdf](https://openaccess.thecvf.com/content/ICCV2023/papers/Ge_Expressive_Text-to-Image_Generation_with_Rich_Text_ICCV_2023_paper.pdf)
- Comments
  - Interesting way to encode color, i.e., using unicodes/HEX

### [T2I-CompBench](https://karine-h.github.io/T2I-CompBench/)

- Published: NeurISP 2023
- Authors: Kaiyi Huang, Kaiyue Sun, Enze Xie, Zhenguo Li, Xihui Liu
- Organizations: University of Hong Kong, Noah’s Ark Lab @ Huawei
[pdf](https://arxiv.org/pdf/2307.06350), [code]()
- Comments
  - Benchmark & GORS model
  - GORS is a LORA fine-tuning
  - There is follow up (of benchmark? model? both?) available in project page.

### [InstanceDiffusion](https://people.eecs.berkeley.edu/~xdwang/projects/InstDiff/)

- Published: CVPR 2024
- Authors: Xudong Wang, Trevor Darrell, Sai Saketh Rambhatla, Rohit Girdhar, Ishan Misra
- Organizations: GenAI @ Meta, UC Berkeley
- Resources: [pdf](https://arxiv.org/pdf/2402.03290), [code](https://github.com/frank-xwang/InstanceDiffusion)
- Comments
  - Similar to GLIGEN but support masks, scribbles
  - Alledgedly good for attributes, but only tested on over a dozen of colors.

### [Inversion-Free Image Editing with Natural Language](https://sled-group.github.io/InfEdit/)

- Published: CVPR 2024
- Authors: Sihan Xu, Yidong Huang, Jiayi Pan, Ziqiao Ma, Joyce Chai
- Organizations: UMich, UC Berkeley
- Resources: [pdf](https://arxiv.org/pdf/2312.04965), [code](https://github.com/sled-group/InfEdit)
- Comments:
  - Hai is hammering at it ⚒️, as per 2023-10-21.

### [LLM-grounded Diffusion](https://llm-grounded-diffusion.github.io/)

- Published: TMLR 2024, arxiv 2023
- Authors: Long Lian, Boyi Li, Adam Yala, Trevor Darrell
- Organizations: UC Berkeley, UCSF
- Resources: [pdf](), [code](https://github.com/TonyLianLong/LLM-groundedDiffusion), [demo 🚧](https://huggingface.co/spaces/longlian/llm-grounded-diffusion)
- Comments: TODO


### [Massively Multimodal Masked Modeling](https://4m.epfl.ch/)

- Published: NeurISP 2024
- Authors: Roman Bachmann, Oğuzhan Fatih Kar, David Mizrahi, Ali Garjani, Mingfei Gao, David Griffiths, Jiaming Hu, Afshin Dehghan, Amir Zamir
- Organizations: EPFL, Apple
- Resources: [pdf](https://arxiv.org/pdf/2406.09406), [code](https://github.com/apple/ml-4m/), [demo 🤗](https://huggingface.co/spaces/EPFL-VILAB/4M)
- Comments:
  - Relevant as VLM, or to generate pseudo-annotations?

### [yet another paper]()

- Published: ???? 202?
- Authors:
- Organizations:
- Resources: [pdf](), [code]()
- Comments: TODO
