# Wander

## Learn to Drive, Then Drive to Learn: Re-Querying World-Model Experts for One Closed-Loop Policy

Yuhang Zhang<sup>1</sup>, Shiyu Fang<sup>1</sup>, Chengkai Xu<sup>1</sup>, Yiming Cui<sup>1</sup>, Jiaqi Liu<sup>2</sup>, Peng Hang<sup>1</sup>, Jian Sun<sup>1,*</sup>

<sup>1</sup> College of Transportation, Tongji University  
<sup>2</sup> Department of Computer Science, UNC Chapel Hill  
<sup>*</sup> Corresponding author

**[Paper (Camera-Ready)](paper/Wander.pdf)** | **Code: coming soon**

Wander trains scenario-specific world-model experts, distills them into one Transformer-MoE driving policy, and adapts it through **On-Policy Distillation (OPD)** on student-induced states.

![Wander framework](assets/framework.png)

On five CARLA tasks with privileged BEV inputs, OPD improves mean closed-loop success from **76.8% to 90.4%**.

## Code

Trust me, very SOOOOON.

## Citation

If you find this work useful, please cite:

```bibtex
@inproceedings{zhang2027wander,
  title     = {Learn to Drive, Then Drive to Learn: Re-Querying World-Model Experts for One Closed-Loop Policy},
  author    = {Zhang, Yuhang and Fang, Shiyu and Xu, Chengkai and Cui, Yiming and Liu, Jiaqi and Hang, Peng and Sun, Jian},
  booktitle = {Proceedings of the AAAI Conference on Artificial Intelligence},
  year      = {2027}
}
```
