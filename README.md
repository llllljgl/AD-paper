# AD Paper Radar · 工业视觉异常检测论文清单

追踪工业视觉异常检测、缺陷定位和分割。论文按会议或期刊及年份分组，直接展示核心标签与中文方法简述。点击论文标题访问论文页面，右侧提供 PDF、Code 等补充链接。

## 论文清单

<!-- PAPER-LIST:START -->

**快速导航**

[AAAI 2027](#aaai-2027) · [AAAI 2026](#aaai-2026) · [ACMMM 2026](#acmmm-2026) · [CVPR 2026](#cvpr-2026) · [ECCV 2026](#eccv-2026) · [ICLR 2026](#iclr-2026) · [ICML 2026](#icml-2026) · [IJCAI 2026](#ijcai-2026) · [IJCV 2026](#ijcv-2026) · [Information Fusion 137 (2027) 104644 2027](#information-fusion-137-2027-104644-2027) · [NeurIPS 2026](#neurips-2026) · [Neurocomputing, 2026, Article 135866 2026](#neurocomputing-2026-article-135866-2026) · [TIP 2026](#tip-2026) · [TPAMI 2026](#tpami-2026) · [WACV 2027](#wacv-2027) · [arXiv 2026](#arxiv-2026)

已收录 **188 篇** · 待筛选 **13 篇**

### AAAI 2027

| 论文 (Paper) | 核心亮点 / 方法简述 | 链接 |
| :--- | :--- | :---: |
| **[ViPDA: Harness Pre-trained Visual Priors with Dual-Path Adaptation for Improved VLM Industrial Anomaly Detection](https://arxiv.org/abs/2612.18297)** | `视觉语言模型` `工业异常检测` ViPDA在冻结VLM中提取并路由视觉异常先验，经双路径增强工业异常检测，在MMAD与AnomalyCoT上验证跨域泛化。 | [PDF](https://arxiv.org/pdf/2612.18297) |
| **[Anomaly-Distilled Lightweight Transformers for Visual Anomaly Detection](https://arxiv.org/abs/2612.12232)** | `轻量蒸馏` `视觉异常检测` ADiT用多锚点蒸馏把小骨干网络的异常表征学得更紧凑，并在工业基准上验证检测性能，适合资源受限部署。 | [PDF](https://arxiv.org/pdf/2612.12232) · [Code](https://github.com/cnulab/ADiT) |

[↑ 返回导航](#论文清单)

### AAAI 2026

| 论文 (Paper) | 核心亮点 / 方法简述 | 链接 |
| :--- | :--- | :---: |
| **[CHIMERA: Controllable High-quality Image-Mask Extraction for Reliable Diffusion-based Anomaly Synthesis](https://doi.org/10.1609/aaai.v40i7.37511)** | `异常合成` `扩散模型` 自动构建带空间描述的工业数据，以轻量适配和掩码监督训练扩散模型生成位置可控的缺陷。 | [PDF](https://ojs.aaai.org/index.php/AAAI/article/download/37511/41473) |
| **[Anomagic: Crossmodal Prompt-driven Zero-shot Anomaly Generation](https://doi.org/10.1609/aaai.v40i7.37466)** | `异常生成` `零样本` 提出跨模态提示驱动的零样本异常生成，构建AnomVerse数据集，并在MVTec AD、VisA等工业数据上验证生成对下游异常检测的提升。 | [PDF](https://ojs.aaai.org/index.php/AAAI/article/download/37466/41428) · [Code](https://github.com/yuxin-jiang/Anomagic) |
| **[Point Cloud Segmentation of Integrated Circuits Package Substrates Surface Defects Using Causal Inference: Dataset Construction and Methodology](https://doi.org/10.1609/aaai.v40i6.42436)** | `三维点云` `缺陷分割` 面向集成电路封装基板表面缺陷，构建CPS3D-Seg点云分割数据集并基于因果推断提出CINet，为三维工业缺陷分割提供数据与基准参考。 | [PDF](https://ojs.aaai.org/index.php/AAAI/article/download/42436/46397) |
| **[Exploring High-order-aware Prompt Learning for Zero-shot Anomaly Detection](https://doi.org/10.1609/aaai.v40i13.38029)** | `零样本` `超图` 用超图建模图像块之间的高阶关系，再由多个提示专家生成更贴合潜在异常的文本表征。 | [PDF](https://ojs.aaai.org/index.php/AAAI/article/download/38029/41991) |
| **[CADiff: Context-Aware Diffusion for Controllable Anomaly Generation in Anomaly Detection](https://doi.org/10.1609/aaai.v40i12.37917)** | `异常合成` `扩散模型` 分别描述产品和缺陷，并控制合成区域及异常强度，生成更符合产品结构的训练图像。 | [PDF](https://ojs.aaai.org/index.php/AAAI/article/download/37917/41879) |
| **[Towards High-Resolution 3D Anomaly Detection: A Scalable Dataset and Real-Time Framework for Subtle Industrial Defects](https://doi.org/10.1609/aaai.v40i5.37328)** | `点云` `高分辨率` 提出高分辨率点云缺陷基准 MiniShift 和轻量 Simple3D 方法，用于检测工业零件表面的微小三维异常。 | [PDF](https://ojs.aaai.org/index.php/AAAI/article/download/37328/41290) · [Code](https://github.com/hustCYQ/MiniShift-Simple3D) |
| **[IAD-R1: Reinforcing Consistent Reasoning in Industrial Anomaly Detection](https://doi.org/10.1609/aaai.v40i8.37588)** | `多模态` `强化学习` 采用两阶段后训练，先提升视觉语言模型对工业缺陷的感知，再强化缺陷判断与解释的一致性。 | [PDF](https://ojs.aaai.org/index.php/AAAI/article/download/37588/41550) · [Code](https://github.com/Yanhui-Lee/IAD-R1) |
| **[MAU-GPT: Enhancing Multi-type Industrial Anomaly Understanding via Anomaly-aware and Generalist Experts Adaptation](https://doi.org/10.1609/aaai.v40i31.39889)** | `多模态` `工业基准` 用覆盖分类到推理任务的 MAU-Set 评估工业异常理解，并通过异常专家与通用专家适配多模态模型。 | [PDF](https://ojs.aaai.org/index.php/AAAI/article/download/39889/43850) |
| **[RcAE: Recursive Reconstruction Framework for Unsupervised Industrial Anomaly Detection](https://doi.org/10.1609/aaai.v40i13.38048)** | `无监督` `递归重建` 通过多轮自编码重建逐步抑制缺陷并恢复正常结构，改善单次重建容易丢失细节的问题。 | [PDF](https://ojs.aaai.org/index.php/AAAI/article/download/38048/42010) |
| **[Unsupervised Multi-View Visual Anomaly Detection via Progressive Homography-Guided Alignment](https://doi.org/10.1609/aaai.v40i4.37299)** | `多视角` `扩散模型` 用单应变换逐步对齐相邻视角的特征，再与正常原型比较，减少产品外观随拍摄角度变化导致的误报。 | [PDF](https://ojs.aaai.org/index.php/AAAI/article/download/37299/41261) |
| **[PromptMoE: Generalizable Zero-Shot Anomaly Detection via Visually-Guided Prompt Mixtures](https://doi.org/10.1609/aaai.v40i11.37842)** | `零样本` `混合专家` 根据待检图像动态组合多个正常和异常提示专家，用可组合语义提升对未见缺陷的适应性。 | [PDF](https://ojs.aaai.org/index.php/AAAI/article/download/37842/41804) |
| **[CASL: Curvature-Augmented Self-supervised Learning for 3D Anomaly Detection](https://doi.org/10.1609/aaai.v40i15.38226)** | `点云` `自监督` 把多尺度曲率作为点云重建的提示，使自监督表征能感知工业零件上的局部几何异常。 | [PDF](https://ojs.aaai.org/index.php/AAAI/article/download/38226/42188) · [Code](https://github.com/zyh16143998882/CASL) |
| **[AnoStyler: Text-Driven Localized Anomaly Generation via Lightweight Style Transfer](https://doi.org/10.1609/aaai.v40i18.38604)** | `零样本` `异常合成` 用类别和缺陷描述指导轻量风格迁移，在掩码指定的位置生成异常图像，并验证合成数据能辅助缺陷检测。 | [PDF](https://ojs.aaai.org/index.php/AAAI/article/download/38604/42566) · [Code](https://github.com/yulimso/AnoStyler) |
| **[Commonality in Few: Few-Shot Multimodal Anomaly Detection via Hypergraph-Enhanced Memory](https://doi.org/10.1609/aaai.v40i9.37636)** | `少样本` `超图` 用超图从少量正常图像中提取共有结构并写入记忆库，再利用结构关系检索三维质检参考。 | [PDF](https://ojs.aaai.org/index.php/AAAI/article/download/37636/41598) · [Code](https://github.com/Sunny5250/CIF) |
| **[AnomalyMoE: Towards a Language-free Generalist Model for Unified Visual Anomaly Detection](https://doi.org/10.1609/aaai.v40i6.42432)** | `混合专家` `逻辑异常` 用图像块、部件和全局三类专家分别处理结构、语义与逻辑异常，让同一个视觉模型覆盖多种质检场景。 | [PDF](https://ojs.aaai.org/index.php/AAAI/article/download/42432/46393) · [Code](https://github.com/CASIA-LMC-Lab/AnomalyMoE) |
| **[AD-FM: Multimodal LLMs for Anomaly Detection via Multi-Stage Reasoning and Fine-Grained Reward Optimization](https://doi.org/10.1609/aaai.v40i18.38548)** | `多模态` `强化学习` 引导模型先确定可疑区域再做细查，用分类与定位奖励训练更细粒度的工业缺陷推理。 | [PDF](https://ojs.aaai.org/index.php/AAAI/article/download/38548/42510) |
| **[Quality-Aware Language-Conditioned Local Auto-Regressive Anomaly Synthesis and Detection](https://doi.org/10.1609/aaai.v40i18.38592)** | `异常合成` `自回归` 按文本要求在正常图像的局部自回归生成缺陷，再根据图文匹配质量给合成样本加权以训练检测器。 | [PDF](https://ojs.aaai.org/index.php/AAAI/article/download/38592/42554) · [Code](https://github.com/neymarql/QARAD) |
| **[AdaptCLIP: Adapting CLIP for Universal Visual Anomaly Detection](https://doi.org/10.1609/aaai.v40i6.42404)** | `CLIP` `零样本` 交替训练视觉和文本适配器，并把正常参考图和待检图的上下文与残差一起用于比较，支持在目标域免微调检测。 | [PDF](https://ojs.aaai.org/index.php/AAAI/article/download/42404/46365) · [Code](https://github.com/gaobb/AdaptCLIP) |
| **[AnomalyPainter: Vision-Language-Diffusion Synergy for Realistic and Diverse Unseen Industrial Anomaly Synthesis](https://doi.org/10.1609/aaai.v40i7.37501)** | `异常合成` `扩散模型` 用视觉语言模型描述缺陷并从纹理库选取材料纹理，引导扩散模型在正常工业图像上生成多样缺陷。 | [PDF](https://ojs.aaai.org/index.php/AAAI/article/download/37501/41463) |

[↑ 返回导航](#论文清单)

### ACMMM 2026

| 论文 (Paper) | 核心亮点 / 方法简述 | 链接 |
| :--- | :--- | :---: |
| **[AggCLIP: Aggregating CLIP for Zero-Shot Multimodal Anomaly Detection](https://arxiv.org/abs/2611.24643)** | `零样本异常检测` `多模态` AggCLIP用CLIP融合点云与RGB进行零样本多模态缺陷定位，在MVTec 3D-AD和Eyecandies上验证，适合关注三维工业异常检测的读者。 | [PDF](https://arxiv.org/pdf/2611.24643) |
| **[Perturb, Aggregate then Reconstruct: Consensus Aggregation and Fourier-Attended Multi-Decoders for Reconstruction-based Multi-View Anomaly Detection](https://arxiv.org/abs/2611.12477)** | `多视角异常检测` `重建` 提出特征扰动与共识聚合的多解码器重建框架，在Real-IAD多视角工业异常检测上完成像素级定位评估，值得关注。 | [PDF](https://arxiv.org/pdf/2611.12477) · [Code](https://github.com/SpatialAILab/PAR_mvad) |

[↑ 返回导航](#论文清单)

### CVPR 2026

| 论文 (Paper) | 核心亮点 / 方法简述 | 链接 |
| :--- | :--- | :---: |
| **[Dual-Prototype-Guided Multi-task Learning for Unsupervised Anomaly Detection and Classification](https://openaccess.thecvf.com/content/CVPR2026/html/Luo_Dual-Prototype-Guided_Multi-task_Learning_for_Unsupervised_Anomaly_Detection_and_Classification_CVPR_2026_paper.html)** | `多任务` `原型学习` 分别建立正常原型和类别原型，把正常与异常线索从类别特征中分离，用于联合检测和分类。 | [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Luo_Dual-Prototype-Guided_Multi-task_Learning_for_Unsupervised_Anomaly_Detection_and_Classification_CVPR_2026_paper.pdf) |
| **[SubspaceAD: Training-Free Few-Shot Anomaly Detection via Subspace Modeling](https://openaccess.thecvf.com/content/CVPR2026/html/Lendering_SubspaceAD_Training-Free_Few-Shot_Anomaly_Detection_via_Subspace_Modeling_CVPR_2026_paper.html)** | `少样本` `免训练` 用少量正常图像的基础模型特征建立子空间，再据此判断待检特征偏离正常模式的程度。 | [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Lendering_SubspaceAD_Training-Free_Few-Shot_Anomaly_Detection_via_Subspace_Modeling_CVPR_2026_paper.pdf) · [Code](https://github.com/CLendering/SubspaceAD) |
| **[From Attraction to Equilibrium: Physics-Inspired Semantic Gravitons for Zero-Shot Anomaly Detection](https://openaccess.thecvf.com/content/CVPR2026/html/Pan_From_Attraction_to_Equilibrium_Physics-Inspired_Semantic_Gravitons_for_Zero-Shot_Anomaly_CVPR_2026_paper.html)** | `零样本` `视觉语言模型` 引入可学习的语义中介，通过局部吸引与平衡机制对齐图像块和文本，改善跨类别零样本检测。 | [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Pan_From_Attraction_to_Equilibrium_Physics-Inspired_Semantic_Gravitons_for_Zero-Shot_Anomaly_CVPR_2026_paper.pdf) |
| **[GPFlow: Gaussian Prototype Probability Flow for Unsupervised Multi-Modal Anomaly Detection](https://openaccess.thecvf.com/content/CVPR2026/html/Li_GPFlow_Gaussian_Prototype_Probability_Flow_for_Unsupervised_Multi-Modal_Anomaly_Detection_CVPR_2026_paper.html)** | `多模态` `高斯原型` 以高斯原型描述正常特征的分布，引入概率流思想约束多模态重建，缓解模型把缺陷也重建出来的问题。 | [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Li_GPFlow_Gaussian_Prototype_Probability_Flow_for_Unsupervised_Multi-Modal_Anomaly_Detection_CVPR_2026_paper.pdf) |
| **[Defect Cue-Preserved Structural Feature Refinement for Few-Shot Anomaly Detection](https://openaccess.thecvf.com/content/CVPR2026/html/Jiang_Defect_Cue-Preserved_Structural_Feature_Refinement_for_Few-Shot_Anomaly_Detection_CVPR_2026_paper.html)** | `少样本` `特征重建` 在特征提取早期放大微弱缺陷线索，再引导重建和边界细化，减少小缺陷在深层特征中被抹去。 | [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Jiang_Defect_Cue-Preserved_Structural_Feature_Refinement_for_Few-Shot_Anomaly_Detection_CVPR_2026_paper.pdf) |
| **[DLVP-CLIP: Enhancing Fine-Grained Zero-Shot Anomaly Detection via Dynamic Local Visual Prompting](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_DLVP-CLIP_Enhancing_Fine-Grained_Zero-Shot_Anomaly_Detection_via_Dynamic_Local_Visual_CVPR_2026_paper.html)** | `零样本` `CLIP` 从待检图像动态选择关键区域作为局部视觉提示，再联合优化两种模态的表示以定位细小缺陷。 | [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Zhang_DLVP-CLIP_Enhancing_Fine-Grained_Zero-Shot_Anomaly_Detection_via_Dynamic_Local_Visual_CVPR_2026_paper.pdf) |
| **[Complementary Prototype Mapping for Efficient Multimodal Anomaly Detection](https://openaccess.thecvf.com/content/CVPR2026/html/Zhao_Complementary_Prototype_Mapping_for_Efficient_Multimodal_Anomaly_Detection_CVPR_2026_paper.html)** | `多模态` `原型学习` 用互补原型约束模态间映射，减少同一模态可能对应多个正常外观时引起的匹配歧义。 | [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Zhao_Complementary_Prototype_Mapping_for_Efficient_Multimodal_Anomaly_Detection_CVPR_2026_paper.pdf) |
| **[Multi-Prototype Compactness and Boundary-Aware Synthesis for Unsupervised Anomaly Detection](https://openaccess.thecvf.com/content/CVPR2026/html/Liao_Multi-Prototype_Compactness_and_Boundary-Aware_Synthesis_for_Unsupervised_Anomaly_Detection_CVPR_2026_paper.html)** | `仅正常样本` `多原型` 用多个语义原型表示正常特征，并在正常分布的边界附近生成异常，以学习更清晰的区分边界。 | [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Liao_Multi-Prototype_Compactness_and_Boundary-Aware_Synthesis_for_Unsupervised_Anomaly_Detection_CVPR_2026_paper.pdf) |
| **[Hyperbolic Defect Feature Synthesis for Few-Shot Defect Classification](https://openaccess.thecvf.com/content/CVPR2026/html/Li_Hyperbolic_Defect_Feature_Synthesis_for_Few-Shot_Defect_Classification_CVPR_2026_paper.html)** | `少样本` `异常合成` 用双曲空间中的少量缺陷原型合成训练特征，并通过分层对比约束保留不同缺陷类型的结构。 | [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Li_Hyperbolic_Defect_Feature_Synthesis_for_Few-Shot_Defect_Classification_CVPR_2026_paper.pdf) |
| **[Geometry-Aligned and Anomaly-Aware Reconstruction for 3D Anomaly Detection](https://openaccess.thecvf.com/content/CVPR2026/html/Wu_Geometry-Aligned_and_Anomaly-Aware_Reconstruction_for_3D_Anomaly_Detection_CVPR_2026_paper.html)** | `点云` `扩散重建` 沿点云表面法向加入噪声，并为异常区域引入正常参考，减少三维扩散重建中的几何失真。 | [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Wu_Geometry-Aligned_and_Anomaly-Aware_Reconstruction_for_3D_Anomaly_Detection_CVPR_2026_paper.pdf) |
| **[Omni-AD: A Large-scale and Versatile Benchmark for Industrial Anomaly Detection](https://openaccess.thecvf.com/content/CVPR2026/html/Shi_Omni-AD_A_Large-scale_and_Versatile_Benchmark_for_Industrial_Anomaly_Detection_CVPR_2026_paper.html)** | `工业基准` `视觉问答` 构建覆盖多行业与产品类别的 Omni-AD 基准，同时评估传统异常检测和多模态模型的问答与定位能力。 | [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Shi_Omni-AD_A_Large-scale_and_Versatile_Benchmark_for_Industrial_Anomaly_Detection_CVPR_2026_paper.pdf) |
| **[FastRef: Fast Prototype Refinement for Few-shot Industrial Anomaly Detection](https://openaccess.thecvf.com/content/CVPR2026/html/Li_FastRef_Fast_Prototype_Refinement_for_Few-shot_Industrial_Anomaly_Detection_CVPR_2026_paper.html)** | `少样本` `原型学习` 测试时从待检图像提取信息更新正常原型，再用最优传输抑制异常特征混入，适合正常参考图很少的场景。 | [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Li_FastRef_Fast_Prototype_Refinement_for_Few-shot_Industrial_Anomaly_Detection_CVPR_2026_paper.pdf) |
| **[Hunting Normality from Query Sample via Residual Learning for Generalist Anomaly Detection](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_Hunting_Normality_from_Query_Sample_via_Residual_Learning_for_Generalist_CVPR_2026_paper.html)** | `通用异常检测` `残差学习` 提出残差代理引导的通用异常检测框架，在MVTec AD与VisA工业图像上做少样本异常定位。 | [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_Hunting_Normality_from_Query_Sample_via_Residual_Learning_for_Generalist_CVPR_2026_paper.pdf) |
| **[Anomaly as Non-Conformity via Training-Free Graph Laplacian Energy Minimization](https://openaccess.thecvf.com/content/CVPR2026/html/Seo_Anomaly_as_Non-Conformity_via_Training-Free_Graph_Laplacian_Energy_Minimization_CVPR_2026_paper.html)** | `工业异常检测` `图拉普拉斯` 提出免训练图拉普拉斯能量最小化，以查询块偏离正常流形的更新幅度作为异常分数，并在MVTec-AD与VisA上验证检测与定位性能。 | [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Seo_Anomaly_as_Non-Conformity_via_Training-Free_Graph_Laplacian_Energy_Minimization_CVPR_2026_paper.pdf) |
| **[InvAD: Inversion-based Reconstruction-Free Anomaly Detection with Diffusion Models](https://openaccess.thecvf.com/content/CVPR2026/html/Sakai_InvAD_Inversion-based_Reconstruction-Free_Anomaly_Detection_with_Diffusion_Models_CVPR_2026_paper.html)** | `扩散模型` `反演检测` InvAD用DDIM反演在潜空间加噪替代重建，直接在MVTecAD、VisA、MPDD等工业基准上做图像级检测与像素级定位，并提速约两倍，值得关注其免重建范式。 | [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Sakai_InvAD_Inversion-based_Reconstruction-Free_Anomaly_Detection_with_Diffusion_Models_CVPR_2026_paper.pdf) |
| **[A Semantically Disentangled Unified Model for Multi-category 3D Anomaly Detection](https://openaccess.thecvf.com/content/CVPR2026/html/Kim_A_Semantically_Disentangled_Unified_Model_for_Multi-category_3D_Anomaly_Detection_CVPR_2026_paper.html)** | `三维异常检测` `统一模型` 该文提出语义解耦的统一重建模型，缓解多类别3D异常检测中的类别纠缠，在Real3D-AD与Anomaly-ShapeNet上验证，值得关注其统一建模思路。 | [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Kim_A_Semantically_Disentangled_Unified_Model_for_Multi-category_3D_Anomaly_Detection_CVPR_2026_paper.pdf) |
| **[Reasoning-Driven Anomaly Detection and Localization with Image-Level Supervision](https://openaccess.thecvf.com/content/CVPR2026/html/Jin_Reasoning-Driven_Anomaly_Detection_and_Localization_with_Image-Level_Supervision_CVPR_2026_paper.html)** | `工业异常检测` `视觉语言模型` 利用 MLLM 自回归推理中的异常 token 与注意力响应，在仅图像级监督下生成像素级异常图，面向工业缺陷检测与定位。 | [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Jin_Reasoning-Driven_Anomaly_Detection_and_Localization_with_Image-Level_Supervision_CVPR_2026_paper.pdf) |
| **[Anomaly-Related Residual Fields for Cross-domain Anomaly Detection](https://openaccess.thecvf.com/content/CVPR2026/html/Gao_Anomaly-Related_Residual_Fields_for_Cross-domain_Anomaly_Detection_CVPR_2026_paper.html)** | `扩散残差` `跨域检测` 该方法用扩散残差演化场分离异常信号，并通过跨域场对齐迁移检测器，在MVTec、VisA等工业缺陷数据集上验证。 | [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Gao_Anomaly-Related_Residual_Fields_for_Cross-domain_Anomaly_Detection_CVPR_2026_paper.pdf) |
| **[AnomalyVFM -- Transforming Vision Foundation Models into Zero-Shot Anomaly Detectors](https://openaccess.thecvf.com/content/CVPR2026/html/Fucka_AnomalyVFM_--_Transforming_Vision_Foundation_Models_into_Zero-Shot_Anomaly_Detectors_CVPR_2026_paper.html)** | `零样本检测` `视觉基础模型` 把视觉基础模型经LoRA适配与合成缺陷图训练成零样本工业异常检测器，在9个工业检测集上评测，可作为零样本VFM方案参考。 | [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Fucka_AnomalyVFM_--_Transforming_Vision_Foundation_Models_into_Zero-Shot_Anomaly_Detectors_CVPR_2026_paper.pdf) |
| **[GS-CLIP: Zero-shot 3D Anomaly Detection by Geometry-Aware Prompt and Synergistic View Representation Learning](https://openaccess.thecvf.com/content/CVPR2026/html/Deng_GS-CLIP_Zero-shot_3D_Anomaly_Detection_by_Geometry-Aware_Prompt_and_Synergistic_CVPR_2026_paper.html)** | `零样本3D异常检测` `多视图融合` GS-CLIP用几何先验提示与渲染/深度双视图融合做零样本3D工业异常检测，在MVTec3D-AD等四个数据集验证定位分割。 | [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Deng_GS-CLIP_Zero-shot_3D_Anomaly_Detection_by_Geometry-Aware_Prompt_and_Synergistic_CVPR_2026_paper.pdf) |
| **[MMR-AD: A Large-Scale Multimodal Dataset for Benchmarking General Anomaly Detection with Multimodal Large Language Models](https://openaccess.thecvf.com/content/CVPR2026/html/Yao_MMR-AD_A_Large-Scale_Multimodal_Dataset_for_Benchmarking_General_Anomaly_Detection_CVPR_2026_paper.html)** | `多模态` `工业基准` 构建覆盖工业异常等场景的多模态训练和评测数据，用推理标注与强化学习训练异常检测基线 Anomaly-R1。 | [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Yao_MMR-AD_A_Large-Scale_Multimodal_Dataset_for_Benchmarking_General_Anomaly_Detection_CVPR_2026_paper.pdf) |
| **[Hierarchical Point-Patch Fusion with Adaptive Patch Codebook for 3D Shape Anomaly Detection](https://openaccess.thecvf.com/content/CVPR2026/html/Kang_Hierarchical_Point-Patch_Fusion_with_Adaptive_Patch_Codebook_for_3D_Shape_CVPR_2026_paper.html)** | `点云` `局部特征` 联合建模三维部件级和点级特征，借助自适应局部码本计算异常分数，定位工业零件的形状缺陷。 | [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Kang_Hierarchical_Point-Patch_Fusion_with_Adaptive_Patch_Codebook_for_3D_Shape_CVPR_2026_paper.pdf) |
| **[UniSpector: Towards Universal Open-set Defect Recognition via Spectral-Contrastive Visual Prompting](https://openaccess.thecvf.com/content/CVPR2026/html/Kim_UniSpector_Towards_Universal_Open-set_Defect_Recognition_via_Spectral-Contrastive_Visual_Prompting_CVPR_2026_paper.html)** | `开放集` `视觉提示` 用空间与频谱特征构造可迁移的视觉提示，并提出开放集缺陷定位基准 Inspect Anything。 | [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Kim_UniSpector_Towards_Universal_Open-set_Defect_Recognition_via_Spectral-Contrastive_Visual_Prompting_CVPR_2026_paper.pdf) |
| **[Back to Point: Exploring Point-Language Models for Zero-Shot 3D Anomaly Detection](https://openaccess.thecvf.com/content/CVPR2026/html/Li_Back_to_Point_Exploring_Point-Language_Models_for_Zero-Shot_3D_Anomaly_CVPR_2026_paper.html)** | `零样本` `点云` 直接利用预训练点语言模型处理三维点云，探索如何在保留原生几何信息的情况下进行零样本缺陷检测。 | [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Li_Back_to_Point_Exploring_Point-Language_Models_for_Zero-Shot_3D_Anomaly_CVPR_2026_paper.pdf) |
| **[FB-CLIP: Fine-Grained Zero-Shot Anomaly Detection with Foreground-Background Disentanglement](https://openaccess.thecvf.com/content/CVPR2026/html/Hu_FB-CLIP_Fine-Grained_Zero-Shot_Anomaly_Detection_with_Foreground-Background_Disentanglement_CVPR_2026_paper.html)** | `零样本` `CLIP` 融合多种文本表征，并分离图像前景和背景，减少背景干扰对细粒度零样本缺陷定位的影响。 | [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Hu_FB-CLIP_Fine-Grained_Zero-Shot_Anomaly_Detection_with_Foreground-Background_Disentanglement_CVPR_2026_paper.pdf) · [Code](https://github.com/Xi-Mu-Yu/FB-CLIP) |
| **[One-to-More: High-Fidelity Training-Free Anomaly Generation with Attention Control](https://openaccess.thecvf.com/content/CVPR2026/html/Rao_One-to-More_High-Fidelity_Training-Free_Anomaly_Generation_with_Attention_Control_CVPR_2026_paper.html)** | `免训练` `异常合成` 利用注意力控制从少量缺陷示例生成更多逼真异常图像，降低工业检测模型依赖真实缺陷样本的程度。 | [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Rao_One-to-More_High-Fidelity_Training-Free_Anomaly_Generation_with_Attention_Control_CVPR_2026_paper.pdf) · [Code](https://github.com/echrao/O2MAG) |
| **[VisualAD: Language-Free Zero-Shot Anomaly Detection via Vision Transformer](https://openaccess.thecvf.com/content/CVPR2026/html/Hou_VisualAD_Language-Free_Zero-Shot_Anomaly_Detection_via_Vision_Transformer_CVPR_2026_paper.html)** | `零样本` `视觉 Transformer` 在冻结的视觉 Transformer 中学习正常和异常两个视觉标记，无需文本分支即可对未见类别检测和定位。 | [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Hou_VisualAD_Language-Free_Zero-Shot_Anomaly_Detection_via_Vision_Transformer_CVPR_2026_paper.pdf) · [Code](https://github.com/7HHHHH/VisualAD) |
| **[MoECLIP: Patch-Specialized Experts for Zero-shot Anomaly Detection](https://openaccess.thecvf.com/content/CVPR2026/html/Park_MoECLIP_Patch-Specialized_Experts_for_Zero-shot_Anomaly_Detection_CVPR_2026_paper.html)** | `零样本` `CLIP` 按图像块动态选择 LoRA 专家，为不同局部特征提供专门适配，同时保留 CLIP 对未见类别的迁移能力。 | [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Park_MoECLIP_Patch-Specialized_Experts_for_Zero-shot_Anomaly_Detection_CVPR_2026_paper.pdf) · [Code](https://github.com/CoCoRessa/MoECLIP) |
| **[Towards an Incremental Unified Multimodal Anomaly Detection: Augmenting Multimodal Denoising From an Information Bottleneck Perspective](https://openaccess.thecvf.com/content/CVPR2026/html/Long_Towards_an_Incremental_Unified_Multimodal_Anomaly_Detection_Augmenting_Multimodal_Denoising_CVPR_2026_paper.html)** | `持续学习` `多模态` 用 Mamba 解码器分离不同物体的特征，并借助信息瓶颈去掉冗余模态信息，以适应新增类别。 | [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Long_Towards_an_Incremental_Unified_Multimodal_Anomaly_Detection_Augmenting_Multimodal_Denoising_CVPR_2026_paper.pdf) |
| **[AG-VAS: Anchor-Guided Zero-Shot Visual Anomaly Segmentation with Large Multimodal Models](https://openaccess.thecvf.com/content/CVPR2026/html/Qu_AG-VAS_Anchor-Guided_Zero-Shot_Visual_Anomaly_Segmentation_with_Large_Multimodal_Models_CVPR_2026_paper.html)** | `零样本` `多模态` 在多模态模型中学习分割、正常和异常三个锚点，并对齐像素特征，支持未见类别的异常分割。 | [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Qu_AG-VAS_Anchor-Guided_Zero-Shot_Visual_Anomaly_Segmentation_with_Large_Multimodal_Models_CVPR_2026_paper.pdf) |
| **[RAID: Retrieval-Augmented Anomaly Detection](https://openaccess.thecvf.com/content/CVPR2026/html/Cai_RAID_Retrieval-Augmented_Anomaly_Detection_CVPR_2026_paper.html)** | `检索增强` `参考图像` 把检索到的正常参考图用于异常检测，减少直接对齐时因同类产品外观变化和匹配误差产生的噪声。 | [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Cai_RAID_Retrieval-Augmented_Anomaly_Detection_CVPR_2026_paper.pdf) |
| **[Towards Open-Vocabulary Industrial Defect Understanding with a Large-Scale Multimodal Dataset](https://openaccess.thecvf.com/content/CVPR2026/html/Ni_Towards_Open-Vocabulary_Industrial_Defect_Understanding_with_a_Large-Scale_Multimodal_Dataset_CVPR_2026_paper.html)** | `工业数据集` `图文对齐` 发布工业缺陷图文数据集 IMDD-1M，包含细粒度位置与严重程度描述，可用于训练开放词汇质检模型。 | [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Ni_Towards_Open-Vocabulary_Industrial_Defect_Understanding_with_a_Large-Scale_Multimodal_Dataset_CVPR_2026_paper.pdf) |
| **[UniMMAD: Unified Multi-Modal and Multi-Class Anomaly Detection via MoE-Driven Feature Decompression](https://openaccess.thecvf.com/content/CVPR2026/html/Zhao_UniMMAD_Unified_Multi-Modal_and_Multi-Class_Anomaly_Detection_via_MoE-Driven_Feature_CVPR_2026_paper.html)** | `多模态` `多类别` 先压缩不同模态的输入，再按类别和模态选择专家重建特征，让一个模型处理多种缺陷检测设置。 | [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Zhao_UniMMAD_Unified_Multi-Modal_and_Multi-Class_Anomaly_Detection_via_MoE-Driven_Feature_CVPR_2026_paper.pdf) · [Code](https://github.com/yuanzhao-CVLAB/UniMMAD) |
| **[ADSeeker: A Knowledge-Grounded Reasoning Framework for Industry Anomaly Detection and Reasoning](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_ADSeeker_A_Knowledge-Grounded_Reasoning_Framework_for_Industry_Anomaly_Detection_and_CVPR_2026_paper.html)** | `多模态` `检索增强` 构建工业缺陷视觉知识库，根据待检图像检索相似案例与文档，让模型结合领域证据做质检推理。 | [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Zhang_ADSeeker_A_Knowledge-Grounded_Reasoning_Framework_for_Industry_Anomaly_Detection_and_CVPR_2026_paper.pdf) |
| **[Bidirectional Multimodal Prompt Learning with Scale-Aware Training for Few-Shot Multi-Class Anomaly Detection](https://openaccess.thecvf.com/content/CVPR2026/html/Lee_Bidirectional_Multimodal_Prompt_Learning_with_Scale-Aware_Training_for_Few-Shot_Multi-Class_CVPR_2026_paper.html)** | `少样本` `多类别` 让文本提示与图像提示双向交换类别语义和样本细节，在同一模型中处理少样本多类别缺陷检测。 | [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Lee_Bidirectional_Multimodal_Prompt_Learning_with_Scale-Aware_Training_for_Few-Shot_Multi-Class_CVPR_2026_paper.pdf) |

[↑ 返回导航](#论文清单)

### ECCV 2026

| 论文 (Paper) | 核心亮点 / 方法简述 | 链接 |
| :--- | :--- | :---: |
| **[MATCH: Flow Matching for Multi-View Anomaly Detection](https://eccv.ecva.net/virtual/2026/poster/4872)** | `多视角` `流匹配` 以流匹配建模工业物体的多视角特征，在 Real-IAD 上验证跨视角识别异常的能力。 | [PDF](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/7811.pdf) · [Code](https://github.com/m-kruse98/MATCH) |
| **[Global Logic and Local Search: Dual-Stream Multimodal In-Context Learning for Verifiable Industrial Anomaly Detection](https://eccv.ecva.net/virtual/2026/poster/5200)** | `免训练` `多模态` 用全局分支核对部件与检验规则，用局部分支搜索细粒度图像证据，让缺陷判断可以追溯到具体区域。 | [PDF](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/9365.pdf) |
| **[O-VAD: Industrial Video Anomaly Detection through Object-Centric Tracking and Reasoning](https://eccv.ecva.net/virtual/2026/poster/4659)** | `工业视频` `对象跟踪` 跟踪生产视频中各物体的状态变化，再沿时间轨迹推理异常，适合检测静态图像难以识别的工序错误。 | [PDF](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/6897.pdf) |
| **[DeMuS: Learning Decoupled Matching and Scoring for Batch Zero-Shot Industrial Anomaly Detection](https://eccv.ecva.net/virtual/2026/poster/3717)** | `零样本` `批内互评分` 把部件对齐和异常评分拆成两个学习目标，在正常参考较少且产品姿态变化时减少错误匹配。 | [PDF](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/2743.pdf) · [Code](https://github.com/evoLonation/DeMuS) |
| **[FuDU: A Fuzzy Dual-dimension Uncertainty Framework for Streaming Active Learning in Industrial Defect Detection](https://eccv.ecva.net/virtual/2026/poster/5087)** | `工业质检` `主动学习` 同时估计整图和缺陷框的不确定性，用模糊推理选出值得人工复核和标注的流式样本。 | [PDF](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/8772.pdf) |
| **[ArcAD: Anomaly-Rectified Calibration for Cold-Start Supervised Anomaly Detection](https://eccv.ecva.net/virtual/2026/poster/5146)** | `冷启动` `监督检测` 针对正常样本和缺陷样本都有限的质检启动阶段，校准异常预测以利用少量缺陷样本的判别信息。 | [PDF](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/9081.pdf) · [Code](https://github.com/LGC-AD/ArcAD) |
| **[HLRAD: High-dimensional Latent Representation for Unified Anomaly Detection](https://eccv.ecva.net/virtual/2026/poster/5190)** | `统一模型` `高维表征` 从高维潜表示出发处理多类别异常，研究如何在统一模型中保留不同产品的正常结构和局部信息。 | [PDF](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/9286.pdf) |
| **[CMDS-AD: Cross-Modal Dual-Stream Decoupling for Few-Shot Anomaly Detection](https://eccv.ecva.net/virtual/2026/poster/3629)** | `少样本` `RGB 与点云` 拆分跨模态双流特征，利用三维几何补充 RGB 中难辨别的缺陷，在 MVTec 3D-AD 和 Eyecandies 上评估。 | [PDF](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/2269.pdf) · [Code](https://github.com/Junhaocai27/CMDS-AD) · [Code](https://github.com/junhaocai27/cmds-ad) |
| **[VarProtoAD: Variational Prototype-Conditioned Prompting for Zero-Shot Anomaly Detection](https://eccv.ecva.net/virtual/2026/poster/3553)** | `零样本` `变分原型` 从视觉特征中发现原型，并以原型为条件优化文本提示，提高对未见类别的零样本适应性。 | [PDF](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/1956.pdf) |
| **[Rethinking Continual Anomaly Detection on the Edge: Benchmarking Under Realistic Industrial Conditions](https://eccv.ecva.net/virtual/2026/poster/3516)** | `持续学习` `边缘部署` 用持续漂移和边缘设备实测评估质检模型，并给出基于冻结 DINOv3 和局部记忆检索的免训练基线。 | [PDF](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/1778.pdf) · [Code](https://github.com/continue-edge-ai-lab/rethinking-continual-ad) |
| **[Fast Dynamic Prototypes for Unsupervised Anomaly Detection and Localization](https://eccv.ecva.net/virtual/2026/poster/3350)** | `动态原型` `多类别` 动态生成与待检图像相关的正常原型，用于多类别无监督缺陷检测和定位，简化隐式重建过程。 | [PDF](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/1084.pdf) |
| **[Defect-aware Hybrid Prompt Optimization for Zero-Shot Multi-type Anomaly Detection and Segmentation](https://eccv.ecva.net/virtual/2026/poster/5970)** | `零样本` `缺陷类型` 把可读的细粒度缺陷描述与可学习提示词结合，让模型同时判断缺陷类型和分割异常区域。 | [PDF](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/14874.pdf) |
| **[LogiCo: A Unified Framework for Logical and Structural Anomaly Detection](https://eccv.ecva.net/virtual/2026/poster/3604)** | `逻辑异常` `结构异常` 以部件为单位重建特征并捕捉部件间关系，让同一模型同时处理表面缺陷和装配逻辑错误。 | [PDF](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/2164.pdf) · [Code](https://github.com/cnulab/LogiCo) |
| **[UniScale: Arbitrary-Scale Anomaly Generation](https://eccv.ecva.net/virtual/2026/poster/4322)** | `异常合成` `多尺度` 通过先生成后融合的去噪过程合成不同尺寸的工业缺陷，覆盖从细小斑点到较大缺陷的尺度变化。 | [PDF](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/5377.pdf) |
| **[BAAF: Universal Transformation of One-Class Classifiers for Unsupervised Image Anomaly Detection](https://eccv.ecva.net/virtual/2026/poster/5489)** | `无监督` `单类分类` 利用自助采样聚合过滤少量且异质的异常样本，将需要纯正常训练数据的单类检测器用于混杂数据。 | [PDF](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/10950.pdf) |
| **[EGVLR: Evidence-Grounded Vision–Language Reinforcement for Anomaly Reasoning](https://eccv.ecva.net/virtual/2026/poster/4683)** | `强化学习` `证据定位` 训练视觉语言模型依据可定位的图像证据推理异常，减少工业缺陷诊断中解释与图像区域不一致的情况。 | [PDF](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/7001.pdf) |
| **[Beyond Common Sense: Grounding Logical Anomaly Detection in Inspection Criteria](https://eccv.ecva.net/virtual/2026/poster/4468)** | `逻辑异常` `检验规则` 让模型逐条核查显式检验标准，并按规则分配强化学习奖励，用于判断装配或布局是否违反规范。 | [PDF](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/6072.pdf) |
| **[IMMoE: Incomplete Multi-View Anomaly Detection via Mixture of View Experts Fusion](https://eccv.ecva.net/virtual/2026/poster/3989)** | `多视角` `缺失视图` 融合可用视角的专家特征以处理视图缺失，并从 Real-IAD 构建不完整多视角的检测基准。 | [PDF](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/3994.pdf) · [Code](https://github.com/HULEI7/IMMoE) |
| **[GroundingAnomaly: Spatially-Grounded Diffusion for Few-Shot Anomaly Synthesis](https://eccv.ecva.net/virtual/2026/poster/3947)** | `少样本` `异常合成` 用像素级语义图引导扩散模型，在指定位置生成缺陷，为工业异常检测扩充训练样本。 | [PDF](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/3800.pdf) |
| **[ReFP-AD: Rectified Flow Preconditioning for Energy-Based Anomaly Detection](https://eccv.ecva.net/virtual/2026/poster/5380)** | `能量模型` `整流流` 用整流流重新参数化高维视觉嵌入，使正常特征更便于做密度估计，并在 MVTec AD 和 VisA 上验证。 | [PDF](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/10303.pdf) · [Code](https://github.com/CLendering/ReFP-AD) |
| **[DeCo: Zero-Shot Anomaly Generation through Decoupling and Recoupling](https://eccv.ecva.net/virtual/2026/poster/4318)** | `零样本` `异常合成` 将缺陷结构与原产品纹理解耦，再和新产品的正常外观融合，生成迁移到目标产品上的缺陷。 | [PDF](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/5370.pdf) |
| **[DeCoFlow: Structural Decomposition of Normalizing Flows for Continual Anomaly Detection](https://eccv.ecva.net/virtual/2026/poster/4729)** | `持续学习` `归一化流` 冻结可复用的流模型基础部分，把新任务的更新限制在独立低秩适配器中，缓解持续质检里的遗忘。 | [PDF](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/7227.pdf) |
| **[Robust Zero-shot Anomaly Detection under Limited Auxiliary Anomaly Priors](https://eccv.ecva.net/virtual/2026/poster/5411)** | `零样本异常检测` `视觉语言模型` DIVE利用浅层与深层文本嵌入注入和解耦机制，提升辅助异常先验有限时的零样本缺陷检测与分割，并在多个工业数据集上验证。 | [PDF](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/10478.pdf) · [Code](https://github.com/zhouf-ecnu/dive) |
| **[A Comprehensive Analysis about Unsupervised Outlier Detection for Images](https://eccv.ecva.net/virtual/2026/poster/5320)** | `无监督异常检测` `工业检测` 针对无监督视觉离群检测依赖预训练特征的问题，利用内在分布先验增强特征判别性，并在含工业检测的多个基准上评估。 | [PDF](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/9947.pdf) |
| **[Anomaly Factory 3D: A Modular Framework for Diverse Pseudo-Anomaly Synthesis in Unsupervised 3D Anomaly Detection](https://eccv.ecva.net/virtual/2026/poster/4995)** | `三维点云` `伪异常合成` 提出模块化三维点云伪异常合成框架AF3AD，通过局部PCA框内的参数化形变生成几何缺陷预设，扩展无监督三维异常检测训练数据。 | [PDF](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/8357.pdf) · [Code](https://github.com/vpc-ccg/AF3AD) |
| **[Proximity-CLIP: Text-Guided Semantic Proximity Learning for Zero-Shot Anomaly Detection](https://eccv.ecva.net/virtual/2026/poster/4954)** | `零样本检测` `视觉语言模型` Proximity-CLIP 用视觉校准语义邻近度与异常查询模块做零样本异常检测，并在 MVTec、VisA 等工业数据集上验证定位与分类，适合参考其跨域工业落地方式。 | [PDF](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/8183.pdf) |
| **[DeltaDeno: Zero-Shot Anomaly Generation via Delta-Denoising Attribution](https://eccv.ecva.net/virtual/2026/poster/4406)** | `异常生成` `零样本` 免训练零样本扩散生成缺陷并定位，在MVTec AD与VisA上验证生成质量及下游检测增益，可供零样本缺陷合成与检测参考。 | [PDF](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/5776.pdf) |
| **[CL-Anomaly: Layer-Adaptive Mixture-of-Experts with Multimodal Large Language Model for Continual Learning in Anomaly Detection](https://eccv.ecva.net/virtual/2026/poster/3905)** | `持续学习` `工业缺陷检测` 提出层自适应混合专家与私有LoRA的MLLM持续学习框架，在多工业2D/3D缺陷数据集上完成类别增量与跨模态异常检测评测。 | [PDF](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/3639.pdf) |
| **[PADFormer: Pose-agnostic Anomaly Detection from Sparse View Images](https://eccv.ecva.net/virtual/2026/poster/3474)** | `姿态无关检测` `掩码重建` PADFormer用ViT跨视角掩码重建正常图像，无需3D重建即可在稀疏视角下检测工业产品异常，并兼顾少样本设定，值得关注其高效姿态无关检测思路。 | [PDF](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/1579.pdf) |

[↑ 返回导航](#论文清单)

### ICLR 2026

| 论文 (Paper) | 核心亮点 / 方法简述 | 链接 |
| :--- | :--- | :---: |
| **[Foundation Visual Encoders Are Secretly Few-Shot Anomaly Detectors](https://proceedings.iclr.cc/paper_files/paper/2026/hash/9e47a0bc530cc88b09b7670d2c130a29-Abstract-Conference.html)** | `少样本` `视觉基础模型` 在视觉基础模型的嵌入空间学习投影，利用图像特征偏离自然图像分布的程度做跨类别少样本检测。 | [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/9e47a0bc530cc88b09b7670d2c130a29-Paper-Conference.pdf) · [Code](https://github.com/ymxlzgy/FoundAD) |
| **[PIRN: Prototypical-based Intra-modal Reconstruction with Normality Communication for Multi-modal Anomaly Detection.](https://proceedings.iclr.cc/paper_files/paper/2026/hash/f7e7fabd73b3df96c54a320862afcb78-Abstract-Conference.html)** | `少样本` `RGB 与点云` 为 RGB 和三维模态建立正常原型，并在重建时交换正常线索，缓解少样本下跨模态对齐不可靠的问题。 | [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/f7e7fabd73b3df96c54a320862afcb78-Paper-Conference.pdf) |
| **[JUDO: A Juxtaposed Domain-Oriented Multimodal Reasoner for Industrial Anomaly QA](https://proceedings.iclr.cc/paper_files/paper/2026/hash/92a7a03e1c716970848a4a86cc8243ee-Abstract-Conference.html)** | `多模态` `视觉问答` 并排比较正常参考图和待检图以定位缺陷，再通过监督微调和强化学习提升工业异常问答能力。 | [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/92a7a03e1c716970848a4a86cc8243ee-Paper-Conference.pdf) · [Code](https://github.com/woodavid31/JUDO) |
| **[MRAD: Zero-Shot Anomaly Detection with Memory-Driven Retrieval](https://proceedings.iclr.cc/paper_files/paper/2026/hash/4c12e97f2e05304a451e18c9c945036f-Abstract-Conference.html)** | `零样本` `记忆库` 将辅助数据的图像级和像素级特征存入记忆库，通过相似检索为新类别预测异常分数和位置。 | [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/4c12e97f2e05304a451e18c9c945036f-Paper-Conference.pdf) · [Code](https://github.com/CROVO1026/MRAD) |

[↑ 返回导航](#论文清单)

### ICML 2026

| 论文 (Paper) | 核心亮点 / 方法简述 | 链接 |
| :--- | :--- | :---: |
| **[Remove the Ambiguity: Few-shot Multimodal Anomaly Detection Using Crossmodal Feature Replacer](https://proceedings.mlr.press/v306/guo26ai.html)** | `少样本` `多模态` 先进行 RGB 与三维特征的双向重建，再用高置信正常特征替换不可靠区域，避免模糊重建干扰缺陷判断。 | [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/guo26ai/guo26ai.pdf) |
| **[Memory-Distilled Selection for Noise-Robust Anomaly Detection](https://proceedings.mlr.press/v306/safarov26a.html)** | `抗噪训练` `记忆库` 随机抽样构建多个局部记忆库，用它们对正常模式的一致性识别受污染训练样本，并在工业基准上验证。 | [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/safarov26a/safarov26a.pdf) · [Code](https://github.com/SirojbekSafarov/MeDS) |
| **[Is Task-Specific Training Necessary for Anomaly Detection?](https://proceedings.mlr.press/v306/zhang26ck.html)** | `免训练` `多类别` 从正常图像建立局部特征库，用多层检索匹配待检图像块，检验多类别工业异常检测能否省去任务训练。 | [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhang26ck/zhang26ck.pdf) · [Code](https://github.com/longkukuhi/RAD) |
| **[CoGeoAD: Hierarchical Color-Geometric Fusion with Multi-View Attention for Zero-Shot 3D Anomaly Detection](https://proceedings.mlr.press/v306/xu26bg.html)** | `零样本` `三维质检` 将多视角的颜色和几何信息对齐，用分层融合同时检测纹理和结构缺陷，在 MVTec 3D-AD 与 Eyecandies 上评估。 | [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/xu26bg/xu26bg.pdf) |
| **[Mixture Prototype Flow Matching for Open-Set Supervised Anomaly Detection](https://proceedings.mlr.press/v306/wang26ht.html)** | `开放集异常检测` `流匹配` 提出高斯混合原型流匹配建模正常特征多模态分布，在MVTec AD等工业缺陷集评测，对开放集异常检测有参考价值。 | [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wang26ht/wang26ht.pdf) |
| **[Anomaly-Preference Image Generation](https://proceedings.mlr.press/v306/wang26hs.html)** | `缺陷合成` `扩散生成` 提出异常偏好优化APO，以真实缺陷为参考生成多样异常图像，在MVTec工业数据集上提升检测与定位性能，可供缺陷合成研究参考。 | [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wang26hs/wang26hs.pdf) |

[↑ 返回导航](#论文清单)

### IJCAI 2026

| 论文 (Paper) | 核心亮点 / 方法简述 | 链接 |
| :--- | :--- | :---: |
| **[GRASP: Enhancing Zero-Shot Multi-Modal Anomaly Detection via Geometric Refinement and Semantic Prompting](https://ijcai.org/proceedings/2026/185)** | `零样本` `多模态` 用频域变换从点云构造深度输入，再融合局部视觉证据与文本提示，定位 RGB 中不易察觉的结构缺陷。 | [PDF](https://ijcai.org/proceedings/2026/0185.pdf) |

[↑ 返回导航](#论文清单)

### IJCV 2026

| 论文 (Paper) | 核心亮点 / 方法简述 | 链接 |
| :--- | :--- | :---: |
| **[FedDyMem: Efficient Federated Learning with Dynamic Memory and Memory-Reduce for Unsupervised Image Anomaly Detection](https://doi.org/10.1007/s11263-026-03125-2)** | `联邦学习` `记忆库` 联邦无监督图像异常检测方法，用动态记忆库共享替代参数传输并做记忆压缩；在含工业产品的六类数据集上验证，适合关注隐私保护下工业缺陷检测的读者。 | — |
| **[ResAD++: Towards Class Agnostic Anomaly Detection via Residual Feature Learning](https://doi.org/10.1007/s11263-026-02885-1)** | `跨类别` `残差特征` 匹配正常参考并用特征差构造残差，再学习跨类别的正常残差分布，支持对未见类别直接检测。 | [PDF](https://link.springer.com/content/pdf/10.1007/s11263-026-02885-1.pdf) · [Code](https://github.com/xcyao00/ResAD) |
| **[Learning Feature Inversion for Multi-class Anomaly Detection under General-purpose COCO-AD Benchmark](https://doi.org/10.1007/s11263-026-02809-z)** | `特征反演` `多类异常检测` 提出InvAD特征反演重建框架，用空间风格调制提升多类无监督工业缺陷检测，配合COCO-AD新基准与阈值敏感指标，可在MVTec AD、VisA上验证。 | — |
| **[The MVTec AD 2 Dataset: Advanced Scenarios for Unsupervised Anomaly Detection](https://doi.org/10.1007/s11263-026-02743-0)** | `工业基准` `微小缺陷` 扩展 MVTec 基准，覆盖透明件、重叠件、微小缺陷和特殊光照，并提供光照变化场景用于测试鲁棒性。 | [PDF](https://link.springer.com/content/pdf/10.1007/s11263-026-02743-0.pdf) |

[↑ 返回导航](#论文清单)

### Information Fusion 137 (2027) 104644 2027

| 论文 (Paper) | 核心亮点 / 方法简述 | 链接 |
| :--- | :--- | :---: |
| **[Fuse Before Reconstruct: A Novel Reconstruction Paradigm for Multimodal Industrial Anomaly Detection](https://arxiv.org/abs/2611.24541)** | `多模态` `三维异常检测` 该文提出先融合再重建范式，联合图像与点云特征做工业异常检测，在MVTec 3D-AD和Eyecandies上验证有效。 | [PDF](https://arxiv.org/pdf/2611.24541) |

[↑ 返回导航](#论文清单)

### NeurIPS 2026

| 论文 (Paper) | 核心亮点 / 方法简述 | 链接 |
| :--- | :--- | :---: |
| **[GATE-AD: Graph Attention Network Encoding for Few-Shot Industrial Visual Anomaly Detection](https://neurips.cc/virtual/2026/poster/151322)** | `少样本` `图注意力` 把局部图像特征建成近邻图，用图注意力重建正常的邻域关系，以重建误差检测缺陷。 | [Code](https://github.com/gthpapadopoulos/GATE-AD) |
| **[UniDG: Unified Defect Generation via Defect-Context Editing](https://neurips.cc/virtual/2026/poster/154905)** | `异常合成` `编辑模型` 整理正常图、异常图、掩码和描述的配对数据，以编辑方式生成多种场景的缺陷并支持下游检测训练。 | — |
| **[AirIAD: Agentic Iterative Reasoning for Industrial Anomaly Detection](https://neurips.cc/virtual/2026/poster/153593)** | `智能体` `多模态` 让模型迭代调用局部放大和知识检索工具，交叉核对视觉与语义证据，逐步细化缺陷诊断。 | [Code](https://github.com/FisherYuuri/AirIAD) |
| **[M3-AD: Reflection-aware Multi-modal, Multi-category, and Multi-dimensional Benchmark and Framework for Industrial Anomaly Detection](https://neurips.cc/virtual/2026/poster/149620)** | `工业基准` `多模态` 提供用于训练和评估工业质检模型反思能力的数据，并让模型在初次判断不可靠时重新检查和修正结果。 | — |
| **[An Efficient Cross-modal Feature Reconstruction Model for Multimodal Multi-class Anomaly Detection](https://neurips.cc/virtual/2026/poster/153426)** | `多模态` `多类别` 重建 RGB 与三维之间的互补特征，减少多类别模型把异常特征也准确重建而导致漏检的情况。 | — |
| **[Towards Generalizable 3D Anomaly Detection via Relational Inconsistency Modeling](https://neurips.cc/virtual/2026/poster/152419)** | `三维质检` `几何一致性` 用人为构造的几何关系破坏训练模型，让它通过邻域结构不一致识别不同类别零件的三维缺陷。 | — |
| **[Towards Explainable Industrial Anomaly Detection via Knowledge-Guided Latent Reasoning](https://neurips.cc/virtual/2026/poster/151471)** | `可解释性` `知识检索` 检索产品类别的缺陷知识，用熵引导模型在潜空间迭代推理，并动态补入更有信息的局部图像特征。 | — |
| **[One Language-Free Foundation Model Is Enough for Universal Vision Anomaly Detection](https://neurips.cc/virtual/2026/poster/149035)** | `视觉基础模型` `跨域` 用纯视觉基础模型同时处理多领域异常检测，并为不同特征分布分开学习参数以减轻互相干扰。 | [Code](https://github.com/gaobb/UniADet) |
| **[Align3D-AD: Cross-Modal Feature Alignment and Dual-Prompt Learning for Zero-shot 3D Anomaly Detection](https://neurips.cc/virtual/2026/poster/152960)** | `零样本` `三维质检` 通过跨模态对齐与双提示学习，缩小点云投影视图与 RGB 预训练表征的差距，用于三维缺陷定位。 | — |
| **[SF-DST: Adapting Vision-Language Models for Anomaly Detection via Asymmetric Modulation and A-LoRA](https://neurips.cc/virtual/2026/poster/151642)** | `视觉语言模型` `频域` 在空间特征之外加入离散余弦频域分支，并以低秩适配增强模型对工业图像中细微异常的感知。 | — |
| **[TED: Text-Axis Evidence Decomposition for Prompted Anomaly Localization](https://neurips.cc/virtual/2026/poster/155802)** | `CLIP异常检测` `缺陷定位` TED用文本轴证据分解对CLIP异常定位的后处理打分，区分真实缺陷与难负样本，在MVTec、VisA等工业数据集上提升像素级定位，值得阅读。 | — |
| **[FACETS: Cross-Granularity Vision--Language Modeling for 3D Anomaly Detection](https://neurips.cc/virtual/2026/poster/154063)** | `3D异常检测` `视觉语言模型` 提出面向3D点云的视觉语言异常检测框架，融合点级与块级特征及语言语义，实现多类别统一检测并提升异常定位。 | — |
| **[Beyond Normal References: Discriminative Few-Shot Anomaly Detection](https://neurips.cc/virtual/2026/poster/153262)** | `少样本异常检测` `工业缺陷检测` 提出内在偏差学习的少样本异常检测IDEAL，用正常与异常参照建模可泛化偏差，在MVTec、VisA等工业数据集上跨域评测，值得一读。 | — |
| **[Nature3D-AD: Geometry-Aware Feature Learning for Natural-Growth 3D Anomaly Detection](https://neurips.cc/virtual/2026/poster/151961)** | `3D点云` `异常检测` 提出几何感知特征学习用于3D异常检测，含农业点云新数据集，并在Anomaly-ShapeNet等工业数据上验证，可参考其曲率密度编码与几何注意力设计。 | — |
| **[TokenCLIP: Token-wise Prompt Learning for Zero-shot Anomaly Detection](https://neurips.cc/virtual/2026/poster/151659)** | `零样本异常检测` `提示学习` TokenCLIP用正交文本子空间与最优传输动态对齐视觉token，提升零样本异常检测的细粒度表征，并在MVTec、VisA等工业缺陷基准上验证。 | — |
| **[Topology-Aware Optimal Transport for Source-Free Test-Time Adaptation in Anomaly Segmentation](https://neurips.cc/virtual/2026/poster/150154)** | `异常分割` `测试时自适应` 用持续拓扑与最优传输生成稳定伪标签做无源测试时自适应异常分割，并在MVTec 3D-AD等2D/3D基准评测，适合关注工业缺陷分割与域偏移鲁棒性。 | — |
| **[Flow Mismatching: Unsupervised Anomaly Detection via Velocity Discrepancies in Flow Matching Models](https://neurips.cc/virtual/2026/poster/148833)** | `流匹配` `无监督异常检测` 该文利用流匹配模型的流速不一致进行无监督异常检测，无需重建或特征记忆库，在MVTec-AD和VisA上验证，为工业表面缺陷检测提供新思路。 | [Code](https://github.com/ShengzheC/Flow-Mismatching) |
| **[EvoInspect: A Unified Self-Evolving Multi-Agent Framework for Industrial Hardware Inspection](https://neurips.cc/virtual/2026/poster/148609)** | `工业缺陷检测` `多智能体` 提出记忆增强多智能体框架，通过自适应修复策略与双通道蒸馏实现工业缺陷检测与跨场景自进化。 | — |
| **[DART: Domain-Agnostic Residual Transfer for Generalist Anomaly Detection](https://neurips.cc/virtual/2026/poster/152532)** | `跨域` `特征残差` 把特征残差拆为异常相关部分和领域相关部分，使正常与异常参考带来的判别线索更容易跨域迁移。 | [arXiv](https://arxiv.org/abs/2611.08271) |
| **[InCLAD: A Continual Learning Benchmark for Industrial Visual Anomaly Detection](https://neurips.cc/virtual/2026/poster/139535)** | `持续学习` `半监督` 将不同工业零件组织成连续到达的任务，比较多种任务顺序下模型学习新零件时保留旧检测能力的程度。 | [PDF](https://arxiv.org/pdf/2610.15032) |

[↑ 返回导航](#论文清单)

### Neurocomputing, 2026, Article 135866 2026

| 论文 (Paper) | 核心亮点 / 方法简述 | 链接 |
| :--- | :--- | :---: |
| **[CMRC: Consistent Multi-level Representation Calibration for Cross-Domain Zero-Shot Anomaly Detection](https://arxiv.org/abs/2612.16016)** | `零样本异常检测` `跨域校准` CMRC在校准像素、图像与语义多层表示以提升跨域零样本异常检测性能，可用于工业表面缺陷检测。 | [PDF](https://arxiv.org/pdf/2612.16016) |

[↑ 返回导航](#论文清单)

### TIP 2026

| 论文 (Paper) | 核心亮点 / 方法简述 | 链接 |
| :--- | :--- | :---: |
| **[Hierarchical Dense Aggregation Network for Few-Shot Metal Surface Defect Segmentation](https://doi.org/10.1109/tip.2026.3728632)** | `少样本` `金属表面` 用正常与缺陷先验引导分割，再聚合多层特征抑制噪声，同时发布带像素标注的金属表面缺陷基准。 | — |
| **[UAD: A Unified Model for Zero-Shot Anomaly Detection](https://doi.org/10.1109/tip.2026.3718433)** | `零样本检测` `工业缺陷` UAD以语义一致性与结构偏差联合建模做零样本异常检测，在17个数据集含MVTec、VisA等工业缺陷集上验证检测与分割，适合跨域缺陷检测参考。 | — |
| **[Region-Prompt-Guided Anomaly Detection With Entropy-Based Consistency Modeling](https://doi.org/10.1109/tip.2026.3709516)** | `工业异常检测` `逆蒸馏` 该文提出RPGAD，用双路径区域能量生成提示并结合逆蒸馏重建与原型对比最优传输，在多个工业基准上做多类异常检测与定位，阅读价值在于跨类语义混淆与像素相似失败的建模思路。 | — |
| **[Fine-Grained Enhancement Convolutional Diffusion Transformer for Unsupervised Anomaly Detection](https://doi.org/10.1109/tip.2026.3709502)** | `扩散模型` `无监督` 在无监督异常检测中结合卷积细节增强与扩散 Transformer，作者实现提供了 MVTec AD 的评测配置。 | [Code](https://github.com/Mazeqi/FECDTAD) |
| **[Dual-Masked and Discriminative Reconstruction for Unified Vision Anomaly Detection](https://doi.org/10.1109/tip.2026.3687095)** | `多类别` `双掩码` 用互补掩码防止网络直接复制输入，并用合成异常训练判别器，以区分正常和异常的重建误差。 | [Code](https://github.com/gaobb/D2Rec) |
| **[Advancing Pre-Trained Teacher: Towards Robust Feature Discrepancy for Anomaly Detection](https://doi.org/10.1109/tip.2026.3683277)** | `知识蒸馏` `异常合成` 提出两阶段工业异常检测框架AAND：先以残差异常放大增强教师特征差异，再反向蒸馏训练学生重建正常模式，在MVTecAD、VisA与MVTec3D-RGB验证，适合关注知识蒸馏鲁棒性者阅读。 | [Code](https://github.com/Hui-design/AAND) |
| **[“Stones From Other Hills Can Polish Jade”: Zero-Shot Anomaly Synthesis via Cross-Domain Anomaly Injection](https://doi.org/10.1109/tip.2026.3675432)** | `异常合成` `零样本` 面向工业图像异常检测的零样本异常合成新范式，用跨域真实异常注入实现免训练伪异常生成，并构建域无关异常数据集，可作为缺陷合成与工业评测参考。 | — |
| **[Adapting Domain-Aware Knowledge to Vision-Language Model for Zero-Shot Anomaly Detection](https://doi.org/10.1109/tip.2026.3671665)** | `零样本异常检测` `视觉语言模型` DACLIP利用域感知知识适应策略与可学习域感知提示增强CLIP，用于跨域零样本异常检测，并在工业与医学基准上验证。 | — |
| **[Few-Shot Strip Steel Surface Defect Segmentation via Pre-Trained Variational Auto-Encoder-Based Latent Gaussian Process Regression](https://doi.org/10.1109/tip.2026.3671617)** | `少样本` `带钢表面` 结合预训练变分自编码器和潜空间高斯过程回归，用少量标注样本分割带钢表面缺陷。 | — |
| **[Accurate Industrial Anomaly Detection and Localization Using Weakly-Supervised Residual Transformers](https://doi.org/10.1109/tip.2026.3659337)** | `弱监督` `特征残差` 用弱标注异常样本训练残差 Transformer，在降低像素级标注成本的同时学习检测和定位工业缺陷。 | [Code](https://github.com/BeJane/WeakREST) |
| **[Improving Unsupervised Ultrasonic Image Anomaly Detection via Frequency-Spatial Feature Filtering and Gaussian Mixture Modeling](https://doi.org/10.1109/tip.2026.3659292)** | `超声无损检测` `无监督异常检测` 提出频空特征滤波与高斯混合建模的无监督超声芯片缺陷检测，并发布UltraChip基准，可参考其频域去噪与跨域评估思路。 | — |
| **[FocusPatch AD: Few-Shot Multi-Class Anomaly Detection With Unified Keywords Patch Prompts](https://doi.org/10.1109/tip.2025.3646861)** | `少样本` `局部提示` 将异常状态关键词匹配到图像中的相关局部区域，减少全局图文对齐受背景干扰导致的误报。 | — |
| **[XMatchAD: A Cross-Modal Matching Perspective on Reconstruction-Based Anomaly Detection](https://doi.org/10.1109/tip.2026.3718437)** | `多类别` `特征重建` 用跨模态匹配建模重建差异，并融合多尺度高频特征，改善多类别检测中细小缺陷边界模糊的问题。 | [PDF](https://arxiv.org/pdf/2607.23658) |

[↑ 返回导航](#论文清单)

### TPAMI 2026

| 论文 (Paper) | 核心亮点 / 方法简述 | 链接 |
| :--- | :--- | :---: |
| **[PCBClip: Vision-Language Defect Detection Model for Low-Sample Inspection Systems](https://doi.org/10.1109/tpami.2026.3711750)** | `PCB 质检` `少标注` 用局部图像块生成候选区域，以领域文本提示和正常样本约束减少少量粗标注对 PCB 缺陷检测的影响。 | — |
| **[Learning Topology-Aware Representations via Test-Time Adaptation for Anomaly Segmentation](https://doi.org/10.1109/tpami.2026.3710196)** | `测试时适应` `异常分割` TopoTTA用持续同调生成拓扑伪标签引导测试时适应，在多个工业2D/3D基准上提升异常分割F1，值得关注其结构一致性思路。 | — |
| **[Unification of Closed-Open Industrial Detection Scenarios: New Large-Scale Benchmarks, Challenges and Baselines](https://doi.org/10.1109/tpami.2026.3680569)** | `工业缺陷检测` `多模态基准` 该文构建百万样本的工业开闭集缺陷检测多模态基准MMIOC-1M，并提出文本-视觉提示网络RTVPNet，可供工业缺陷检测与视觉语言模型研究参考。 | — |
| **[ZUMA: Training-Free Zero-Shot Unified Multimodal Anomaly Detection](https://doi.org/10.1109/tpami.2026.3658856)** | `零样本` `多模态` 通过跨域校准缩小 CLIP 与点云表征之间的差距，直接利用纹理和三维结构开展免训练异常检测。 | — |
| **[MuSc-V2: Zero-Shot Multimodal Industrial Anomaly Classification and Segmentation With Mutual Scoring of Unlabeled Samples](https://doi.org/10.1109/tpami.2026.3688174)** | `零样本` `多模态` 通过无标签样本之间的局部相似性互相评分，并融合二维与三维异常图以找回单一模态容易漏检的缺陷。 | [PDF](https://arxiv.org/pdf/2511.10047) · [Code](https://github.com/HUST-SLOW/MuSc-V2) |

[↑ 返回导航](#论文清单)

### WACV 2027

| 论文 (Paper) | 核心亮点 / 方法简述 | 链接 |
| :--- | :--- | :---: |
| **[Embedding Predictive Adaptation and Refinement for Multi-Modal Industrial Anomaly Detection](https://arxiv.org/abs/2611.09521)** | `多模态异常检测` `记忆库` EPAR通过掩码嵌入预测和VIC正则自适应编码器，并引入噪声抑制网络细化异常图，在MVTec 3D-AD和Eyecandies上提升多模态工业异常检测性能。 | [PDF](https://arxiv.org/pdf/2611.09521) |
| **[Spatiotemporal Dynamics-Aware Industrial Anomaly Detection and Reasoning](https://arxiv.org/abs/2611.08080)** | `工业异常检测` `多模态大模型` 该文用多模态大模型加光流关键帧做工业动态缺陷的时空异常检测与推理，适合关注动态工业异常评测者阅读。 | [PDF](https://arxiv.org/pdf/2611.08080) · [Code](https://github.com/racercode/Mustard) |

[↑ 返回导航](#论文清单)

### arXiv 2026

| 论文 (Paper) | 核心亮点 / 方法简述 | 链接 |
| :--- | :--- | :---: |
| **[Budgeted Memory Updates and Selective High-Resolution Refinement for Few-Shot Industrial Anomaly Detection](https://arxiv.org/abs/2612.16943)** | `少样本检测` `缺陷定位` 面向少样本工业视觉异常检测，以预算化记忆库更新与选择性高分辨率细化提升图像和像素级缺陷定位，并在VisA上完成系统对比。 | [PDF](https://arxiv.org/pdf/2612.16943) |
| **[When Can Pseudo Anomalies Replace Real Ones? The AnomSwap Benchmark for Visual Anomaly Detection and Localization](https://arxiv.org/abs/2612.16332)** | `伪异常` `异常定位` AnomSwap基准考察工业检测中伪异常能否替代真实缺陷训练检测与定位模型，具评测参考价值。 | [PDF](https://arxiv.org/pdf/2612.16332) |
| **[Layer-Wise Analysis of SAM 2.1 Hiera-B+ Visual Encoder Representations for Flow-Based Anomaly Localization](https://arxiv.org/abs/2612.14147)** | `工业异常定位` `归一化流` 冻结 SAM 2.1 视觉编码器配合逐层归一化流，在 MVTec AD 上分析工业缺陷定位的层选择与成本权衡。 | [PDF](https://arxiv.org/pdf/2612.14147) |
| **[CompActAD: Composition-Activated Nearest-Neighbor Matching for Language-Free Few-Shot Visual Anomaly Detection](https://arxiv.org/abs/2612.14091)** | `少样本异常检测` `工业检测` 无语言的少样本工业视觉异常检测，用视觉词袋补足逻辑异常；可在多域基准上对比语言方法，值得阅读。 | [PDF](https://arxiv.org/pdf/2612.14091) |
| **[PointSimAD: Training-free Zero-shot 3D Anomaly Detection via Intrinsic Self-similarity](https://arxiv.org/abs/2612.10611)** | `零样本` `三维点云` 免训练零样本点云异常检测，利用结构指纹与对象内相似性定位缺陷，适合数据稀缺工业检测。 | [PDF](https://arxiv.org/pdf/2612.10611) |
| **[IntraRec: Untrained 3D Anomaly Detection via Intra-Instance Structural Recurrence](https://arxiv.org/abs/2612.10232)** | `三维点云` `零样本/免训练` IntraRec利用单一测试件内部结构重复性，免训练实现工业点云三维异常检测与定位，值得关注。 | [PDF](https://arxiv.org/pdf/2612.10232) |
| **[Task- and Domain-Knowledge-Guided Regression Geometry and Scale-Guided Assignment for Industrial Defect Detection](https://arxiv.org/abs/2612.10162)** | `工业缺陷检测` `框回归` 以标注几何先验改造框回归网格与尺度分配，在合成革工业缺陷检测数据集上验证定位提升。 | [PDF](https://arxiv.org/pdf/2612.10162) |
| **[Adapt to the Light, Not to the Defects: Anchored Threshold Recalibration for Visual Anomaly Detection](https://arxiv.org/abs/2612.09701)** | `工业视觉异常检测` `阈值校准` 面向工业视觉异常检测的光照鲁棒阈值校准法，可缓解固定阈值误报问题。 | [PDF](https://arxiv.org/pdf/2612.09701) |
| **[When Visual Adaptation Erodes Text Anchors: Cross-Model Anchor Sharing for Zero-Shot Anomaly Detection](https://arxiv.org/abs/2612.05319)** | `零样本异常检测` `CLIP` CoMAS通过跨模型共享文本锚点抑制视觉适应造成的锚点侵蚀，在15个工业与医学数据集上提升零样本检测与定位。 | [PDF](https://arxiv.org/pdf/2612.05319) |
| **[OWA-LAD: Open-World Agentic Component Modeling for Training-Free Logical Anomaly Detection](https://arxiv.org/abs/2612.04956)** | `逻辑异常检测` `开放世界` OWA-LAD面向工业逻辑与结构异常检测，自动发现部件并构建掩码，无需训练即在MVTec LOCO AD等方面取得优异表现。 | [PDF](https://arxiv.org/pdf/2612.04956) |
| **[PhysTan: Physical Reference Geometry for Training-Free Few-Shot Multimodal 3D Anomaly Detection](https://arxiv.org/abs/2612.04157)** | `少样本` `多模态3D` PhysTan利用物理参考几何与局部重建进行无需训练的少样本多模态3D异常检测，在MVTec 3D-AD和Eyecandies上验证了图像与几何异常定位效果。 | [PDF](https://arxiv.org/pdf/2612.04157) |
| **[Data-Usage Protocols in Industrial Anomaly Detection: A Critical Review of Comparison Boundaries and Deployment Requirements](https://arxiv.org/abs/2612.03819)** | `工业异常检测` `评测协议` 本文提出十二字段数据使用协议，规范工业异常检测基准比较与部署报告；并在MVTec上量化少样本/零样本检测器的可复现性与误报校准需求，适合作为评测与部署参考。 | [PDF](https://arxiv.org/pdf/2612.03819) |
| **[PRESS-AD: PCA Residuals for Encoder Supervision and Scoring in Few-Shot Industrial Anomaly Detection](https://arxiv.org/abs/2612.03160)** | `少样本` `PCA残差` 用PCA残差监督编码器并作为评分准则的少样本工业异常检测方法，在MVTec-AD和VisA上验证检测与定位，可关注其无独立检测头的设计。 | [PDF](https://arxiv.org/pdf/2612.03160) |
| **[SelectIAD: An Expert-Inspired Agent for Task-Adaptive Model Selection in Industrial Anomaly Detection](https://arxiv.org/abs/2612.03071)** | `模型选择` `工业检测` 提出专家式LLM智能体，在VisA等工业数据集上自适应选择异常检测器，可参考其模型选择评估思路。 | [PDF](https://arxiv.org/pdf/2612.03071) |
| **[Revisiting Few-Shot Multimodal Anomaly Detection without Heuristic Pre- and Post-Processing](https://arxiv.org/abs/2612.02050)** | `多模态异常检测` `少样本` 提出无启发式预/后处理的少样本多模态异常检测方法，在MVTec 3D-AD与Eyecandies上验证定位性能，值得关注其多模态缺陷合成与评测思路。 | [PDF](https://arxiv.org/pdf/2612.02050) |
| **[Antithetic Flow-Matching Residuals for Multi-Class Anomaly Detection](https://arxiv.org/abs/2612.01546)** | `流匹配` `多类异常检测` 用对偶噪声流匹配残差做多类工业异常检测，在 MVTec AD、VisA、BTAD 上验证，值得关注其免类别标签与推理速度。 | [PDF](https://arxiv.org/pdf/2612.01546) · [Code](https://github.com/Vshayan/Antithetic-Flow-Matching) |
| **[ShiftBench: A Robustness Benchmark for Industrial Visual Anomaly Detection under Distribution Shift](https://arxiv.org/abs/2612.00491)** | `工业异常检测` `鲁棒性基准` ShiftBench 构建工业异常检测分布偏移鲁棒性基准，涵盖多种偏移与工业类别，可用于评估检测与定位可靠性。 | [PDF](https://arxiv.org/pdf/2612.00491) |
| **[ReTTT-AD: Test-Time Training Neighborhood Prediction for Zero-Shot Anomaly Detection](https://arxiv.org/abs/2611.41558)** | `零样本` `异常定位` 提出基于测试时训练的邻域预测零样本异常检测方法，在14个基准的工业与医学异常定位实验上验证，适合阅读其局部上下文建模思路。 | [PDF](https://arxiv.org/pdf/2611.41558) |
| **[DecisionAD: Training-Free Anomaly Detection with Consistent Answers and Visual Evidence](https://arxiv.org/abs/2611.41111)** | `零样本异常检测` `视觉语言模型` 无需训练的视觉语言决策式异常检测器，可在工业图像上给出带证据图的异常判定，并在五个工业数据集上取得较高图像级AUROC，适合关注零样本工业检测落地。 | [PDF](https://arxiv.org/pdf/2611.41111) |
| **[Capacity-equilibrium reconstruction for multi-class anomaly detection in image-based inspection](https://arxiv.org/abs/2611.39483)** | `多类异常检测` `重建` 提出容量均衡重建CER方法，通过注意力与分层补偿提升多类工业图像异常检测的精度与敏感度。 | [PDF](https://arxiv.org/pdf/2611.39483) |
| **[Unlocking Dense Vision Foundation Models for Training-Free Few-Shot Anomaly Detection via Position-Debiased Piecewise-Linear Manifolds](https://arxiv.org/abs/2611.35541)** | `少样本异常检测` `免训练` 提出免训练少样本工业异常检测框架 DPLM-AD，通过位置去偏分段线性流形建模分离外观与空间细化，并在 MVTec-AD、VisA 等工业基准验证效果。 | [PDF](https://arxiv.org/pdf/2611.35541) |
| **[ADClaw: A Programmable Visual Agent for Industrial Anomaly Detection and Understanding](https://arxiv.org/abs/2611.34591)** | `工业异常检测` `视觉智能体` ADClaw用可执行代码智能体反复检验异常假设，免微调即可在2D/3D工业检测基准上定位缺陷，并兼具异常理解能力，值得阅读。 | [PDF](https://arxiv.org/pdf/2611.34591) |
| **[Beyond Isolated Patch Matching: Dual-Scale Common-Mode Suppression for Training-Free Few-Shot Anomaly Detection](https://arxiv.org/abs/2611.38044)** | `少样本` `免训练` 该文提出双尺度共模抑制的免训练少样本异常检测，在MVTec-AD与VisA上验证，可关注其抑制干扰、提升缺陷可分性的思路。 | [PDF](https://arxiv.org/pdf/2611.38044) |
| **[One Subspace Is Not Enough: LocalSubspaceAD for Training-Free Few-Shot Anomaly Detection](https://arxiv.org/abs/2611.32424)** | `少样本检测` `子空间建模` 将基础模型patch特征聚类为多个局部子空间，免训练实现少样本工业异常检测，并在MVTec AD、VisA、Real-IAD上验证图像与像素级异常评分。 | [PDF](https://arxiv.org/pdf/2611.32424) |
| **[Inspect Before You Decide: Evidence-Guided Visual Search for Industrial Anomaly Detection](https://arxiv.org/abs/2611.29551)** | `多模态大模型` `工业异常检测` EVAD用MCTS引导MLLM逐步搜索细粒度视觉证据，在多个工业异常检测任务上验证有效，值得关注其证据推理思路。 | [PDF](https://arxiv.org/pdf/2611.29551) |
| **[SCRA-CLIP: Spherical-Contextual Representation Adaptation for Zero-Shot Anomaly Detection](https://arxiv.org/abs/2611.29545)** | `零样本检测` `视觉语言模型` SCRA-CLIP用球面原型提示与上下文偏差适配CLIP做零样本异常检测定位，并在工业与医学基准验证，适合工业视觉跨域检测参考。 | [PDF](https://arxiv.org/pdf/2611.29545) |
| **[Analyzing Multi-Layer Visual Representations of Large Vision-Language Models for Anomaly Detection](https://arxiv.org/abs/2611.27128)** | `LVLM特征分析` `MVTec AD` 分析 LVLM 多层视觉表示对异常检测的影响，并在 MVTec AD/LOCO 上评估工业图像缺陷，为层选择提供经验参考。 | [PDF](https://arxiv.org/pdf/2611.27128) |
| **[Effectiveness of Synthetic Defects for Anomaly Detection in Industrial Small Load Carriers](https://arxiv.org/abs/2611.26868)** | `合成缺陷` `工业异常检测` 评估程序噪声合成缺陷在工业周转箱图像上用于异常检测的效果，并比较MVTec AD与真实SLC数据集的性能差距。 | [PDF](https://arxiv.org/pdf/2611.26868) |
| **[EviRef: Evidence-Specific Memories for Logical Anomaly Detection across Capture Conditions](https://arxiv.org/abs/2611.19172)** | `逻辑异常检测` `工业检测` EviRef为逻辑异常检测按证据族建立独立参考记忆，无需训练，在VID-AD与MVTec LOCO AD工业场景验证，可读其多证据约束思路。 | [PDF](https://arxiv.org/pdf/2611.19172) |
| **[CASCADE: Constraint-Aware SCAffolded DEcomposition for Logical Anomaly Detection](https://arxiv.org/abs/2611.13820)** | `逻辑异常检测` `视觉语言模型` 提出免训练约束感知视觉支架分解框架，用LVLM在MVTec-LOCO与VID-AD上验证逻辑异常检测，提升少样本性能。 | [PDF](https://arxiv.org/pdf/2611.13820) |
| **[TIRAD: Text-guided Image Residual Learning for Generalist Anomaly Detection](https://arxiv.org/abs/2611.12023)** | `多模态` `残差学习` TIRAD用文本残差门控图像残差做通用异常检测，并在工业基准上验证，可作为多模态工业异常检测的参考。 | [PDF](https://arxiv.org/pdf/2611.12023) |
| **[TripletAD: Weakly Supervised Anomaly Detection in Embedding Space with Rare Anomalies and Scarce Labels](https://arxiv.org/abs/2611.10352)** | `弱监督` `嵌入空间` TripletAD用三元组间隔嵌入与软惩罚实现弱监督异常检测，在MVTec-AD稀疏标签下优于基线，可参考其稀缺标签利用思路。 | [PDF](https://arxiv.org/pdf/2611.10352) |
| **[Fault-Guided Cross-Layer Prediction for Unsupervised Anomaly Detection](https://arxiv.org/abs/2611.08140)** | `无监督异常检测` `特征预测` 利用冻结ViT各层之间特征预测的不可传递信息来检测工业产品缺陷，并在多个工业数据集上验证了定位与分类性能。 | [PDF](https://arxiv.org/pdf/2611.08140) |
| **[How Far Can Untrained Neural Networks Go in Anomaly Detection? From Tables to Pixels](https://arxiv.org/abs/2611.08136)** | `无训练异常检测` `工业图像` 提出PRISM，用固定随机非线性特征配合正常参考马氏距离打分，在MVTec AD和VisA上做图像级异常检测与像素定位，值得关注无训练基线。 | [PDF](https://arxiv.org/pdf/2611.08136) · [Code](https://github.com/ideal-lab-sejong/PRISM_T) |
| **[Bounded AUKS: A Novel Evaluation Metric for Anomaly Detection via Bounded Area Under the Kolmogorov--Smirnov Curve](https://arxiv.org/abs/2611.04754)** | `评估指标` `工业异常检测` 针对工业异常检测中AUROC等指标饱和问题，提出有界AUKS部分积分指标，衡量正常与异常分数分布可分性，并在MVTec AD和VisA上验证。 | [PDF](https://arxiv.org/pdf/2611.04754) |
| **[VerdictAD: Few-Shot Anomaly Detection via Decision-Guided Refinement](https://arxiv.org/abs/2611.02654)** | `少样本异常检测` `工业视觉` 提出免训练决策引导细化框架，用全局与局部判决修正少样本异常分数与异常图，可即插即用地增强现有工业检测器。 | [PDF](https://arxiv.org/pdf/2611.02654) · [Code](https://github.com/sgstq0811/VerdictAD-Jev-AD) |
| **[Reproducing INP-Former: Reconstructing Intrinsic Normal Prototypes for Industrial Anomaly Detection](https://arxiv.org/abs/2611.01230)** | `工业异常检测` `方法复现` 复现基于内在正常原型与重建解码器的多类工业异常检测方法，在MVTec AD和VisA上验证并扩展到更难数据集，分析原型数量与辅助损失影响。 | [PDF](https://arxiv.org/pdf/2611.01230) |
| **[Beyond CLIP: Calibrated (Few-Shot) Defect Detection With System One Decision Models](https://arxiv.org/abs/2610.41199)** | `少样本` `概率校准` 用每类少量参考图做制造质检，自动改进分类文本描述，并校准缺陷概率以辅助判定。 | [PDF](https://arxiv.org/pdf/2610.41199) |
| **[Cross-Encoder Anchor Refinement for Zero-Shot Anomaly Detection](https://arxiv.org/abs/2610.39727)** | `零样本` `特征融合` 在构建正常和异常原型前融合卷积与视觉 Transformer 的局部特征，用于跨类别的细粒度异常定位。 | [PDF](https://arxiv.org/pdf/2610.39727) |
| **[Prototype-Guided Dynamic Domain Modulation and a Large-Scale Multi-SKU Benchmark for Shampoo Bottle Surface Defect Detection](https://arxiv.org/abs/2610.38194)** | `表面缺陷` `跨产品` 提出多款洗发水瓶表面缺陷基准 Bottle-SKU，并用产品原型动态调整检测模型，以适应不同瓶型的外观差异。 | [PDF](https://arxiv.org/pdf/2610.38194) |
| **[SGDB: Semantic-Geometric Decoupling and Evidence Binding for Logical Anomaly Detection](https://arxiv.org/abs/2610.34897)** | `逻辑异常` `MVTec LOCO` 分开识别零件和测量几何属性，再依据明确规则判断装配配置是否异常，并给出可追溯的告警证据。 | [PDF](https://arxiv.org/pdf/2610.34897) · [Code](https://github.com/Qybc/SGDB) |
| **[Do Words Matter? What Text Contributes to Few and Full-Shot Vision-Language Anomaly Detection](https://arxiv.org/abs/2610.34610)** | `视觉语言模型` `提示词` 通过理论分析和替换实验拆解文本提示在视觉语言异常检测中的作用，并在工业基准上检验类别锚点几何的影响。 | [PDF](https://arxiv.org/pdf/2610.34610) |
| **[Real-Time Conveyor Belt Defect Detection via Edge TPU-Accelerated YOLOv11 on Raspberry Pi 5](https://arxiv.org/abs/2610.34304)** | `表面缺陷` `边缘部署` 把量化后的 YOLOv11n 部署到 Raspberry Pi 5 和 Coral Edge TPU，用于输送带表面缺陷的实时检测。 | [PDF](https://arxiv.org/pdf/2610.34304) |
| **[Agentic Ensemble with Vision-Language Models for Visual Anomaly Detection](https://arxiv.org/abs/2610.28560)** | `视觉语言模型` `集成` 用视觉语言模型判断多个检测器意见不一致的样本，再选择如何融合图像分数和像素异常图。 | [PDF](https://arxiv.org/pdf/2610.28560) |

[↑ 返回导航](#论文清单)

<!-- PAPER-LIST:END -->
