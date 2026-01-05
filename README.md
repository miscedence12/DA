# Title: Domain Adaptation: Taxonomies, Methods, and Trends

Description:This project is part of our survey, we provide the original references and code links here for researchers to consult and use.

# Part 1:Standard Source-Available DA，SSADA

## 1、Single-Source Domain Adaptation，SSDA

### **Metric Learning

（1）DDC: Deep Domain Confusion: Maximizing for Domain Invariance

- Paper: https://arxiv.org/abs/1412.3474

（2）DAN: Learning Transferable Features with Deep Adaptation Networks

- Paper: https://proceedings.mlr.press/v37/long15

（3）SA: Unsupervised Visual Domain Adaptation Using Subspace Alignment

- Paper: https://openaccess.thecvf.com/content_iccv_2013/html/Fernando_Unsupervised_Visual_Domain_2013_ICCV_paper.html

（4）SDA: Subspace Distribution Alignment for Unsupervised Domain Adaptation

- Paper: https://www.bmva-archive.org.uk/bmvc/2015/papers/paper024/paper024.pdf

（5）CORAL: Return of Frustratingly Easy Domain Adaptation

- Paper: https://ojs.aaai.org/index.php/AAAI/article/view/10306

（6）Deep CORAL: Correlation Alignment for Deep Domain Adaptation

- Paper: https://link.springer.com/chapter/10.1007/978-3-319-49409-8_35

- Code: https://github.com/VisionLearningGroup/CORAL

（7）M-ADDA: Unsupervised Domain Adaptation with Deep Metric Learning

- Paper: https://link.springer.com/chapter/10.1007/978-3-030-30671-7_2

- Code: https://github.com/IssamLaradji/M-ADDA

### **Adversarial Learning

（1）DANN: Unsupervised domain adaptation by backpropagation

- Paper: http://proceedings.mlr.press/v37/ganin15

（2）ADDA: Adversarial discriminative domain adaptation

- Paper: https://openaccess.thecvf.com/content_cvpr_2017/html/Tzeng_Adversarial_Discriminative_Domain_CVPR_2017_paper.html

- Code: https://github.com/erictzeng/adda

（3）CDAN: Conditional adversarial domain adaptation

- Paper: https://proceedings.neurips.cc/paper/2018/hash/ab88b15733f543179858600245108dd8-Abstract.html

- Code: https://github.com/thuml/CDAN

（4）MADA: Multi-adversarial domain adaptation

- Paper: https://ojs.aaai.org/index.php/AAAI/article/view/11767

- Code: https://github.com/thuml/MADA

（5）DAAN: Transfer learning with dynamic adversarial adaptation network

- Paper: https://ieeexplore.ieee.org/abstract/document/8970703

- Code: https://github.com/jindongwang/transferlearning

（6）DADA: Dual adversarial domain adaptation

- Paper: https://arxiv.org/abs/2001.00153

- Code: https://github.com/yaoyueduzhen/UJDA

（7）TVT: Transferable Vision Transformer for Unsupervised Domain Adaptation

- Paper: https://openaccess.thecvf.com/content/WACV2023/html/Yang_TVT_Transferable_Vision_Transformer_for_Unsupervised_Domain_Adaptation_WACV_2023_paper.html

- Code: https://github.com/uta-smile/TVT

（8）VAADA: An unsupervised adversarial domain adaptation based on variational auto-encoder

- Paper: https://link.springer.com/article/10.1007/s10994-025-06760-x

### Self-Supervised Learning

（1）Self-ensembling for visual domain adaptation

- Paper: https://arxiv.org/abs/1706.05208

- Code: https://github.com/Britefury/self-ensemble-visual-domain-adapt

（2）RT-DATR: Real-time Unsupervised Domain Adaptive Detection Transformer with Adversarial Feature Alignment

- Paper: https://arxiv.org/abs/2504.09196

- Code: https://github.com/Jeremy-lf/RT-DATR

（3）CAN：Contrastive Adaptation Network for Unsupervised Domain Adaptation

- Paper: https://openaccess.thecvf.com/content_CVPR_2019/html/Kang_Contrastive_Adaptation_Network_for_Unsupervised_Domain_Adaptation_CVPR_2019_paper.html

（4）CDCL: Cross-Domain Contrastive Learning for Unsupervised Domain Adaptation

- Paper: https://ieeexplore.ieee.org/abstract/document/9695359

（5）CSTrans: cross-subdomain transformer for unsupervised domain adaptation

- Paper: https://link.springer.com/article/10.1007/s40747-024-01709-4

（6）Probabilistic similarity preservation for distribution discrepancy reduction in domain adaptation

- Paper: https://www.sciencedirect.com/science/article/pii/S0952197625014289



## 2、Muti-Source Domain Adaptation，MSDA

### Passive Learning

（1）M3SDA: Moment matching for multi-source domain adaptation

- Paper: https://openaccess.thecvf.com/content_ICCV_2019/html/Peng_Moment_Matching_for_Multi-Source_Domain_Adaptation_ICCV_2019_paper.html

- Code: http://ai.bu.edu/M3SDA/

（2）ML-MSDA: Mutual learning network for multi-source domain adaptation

- Paper: https://arxiv.org/abs/2003.12944

（3）Aligning domain-specific distribution and classifier for cross-domain classification from multiple sources

- Paper: https://ojs.aaai.org/index.php/AAAI/article/view/4551

- Code:  https://github.com/easezyc/deep-transfer-learning

（4）SPS: Self-paced Supervision for Multi-source Domain Adaptation

- Paper: https://www.ijcai.org/proceedings/2022/0493.pdf

（5）DCTN: Deep cocktail network: Multi-source unsupervised domain adaptation with category shift

- Paper: https://openaccess.thecvf.com/content_cvpr_2018/html/Xu_Deep_Cocktail_Network_CVPR_2018_paper.html

（6）MDAN: Adversarial multiple source domain adaptation

- Paper: https://proceedings.neurips.cc/paper_files/paper/2018/hash/717d8b3d60d9eea997b35b02b6a4e867-Abstract.html

（7）DRT: Dynamic transfer for multi-source domain adaptation

- Paper: https://openaccess.thecvf.com/content/CVPR2021/papers/Li_Dynamic_Transfer_for_Multi-Source_Domain_Adaptation_CVPR_2021_paper.pdf

- Code: https://github.com/liyunsheng13/DRT

（8）C-AMDN: Multi-Source Domain Adaptation by Causal-Guided Adaptive Multimodal Diffusion Networks

- Paper: https://link.springer.com/article/10.1007/s11263-025-02401-x

### Active Learning

（1）Detective: Revisiting the domain shift and sample uncertainty in multi-source active domain transfer

- Paper: https://openaccess.thecvf.com/content/CVPR2024/html/Zhang_Revisiting_the_Domain_Shift_and_Sample_Uncertainty_in_Multi-source_Active_CVPR_2024_paper.html

- Code: https://github.com/wannature/Detective-A-Dynamic-Integrated-Uncertainty-Valuation-Framework

（2）GALA: A GlobAl-LocAl Approach for Multi-Source Active Domain Adaptation

- Paper: https://arxiv.org/abs/2510.22214

# Part 2: Source-Free Domain Adaptation，SFDA

## 1、Single-Source-Free Domain Adaptation，SSFDA

### Data generation

（1）Source-Free Domain Adaptation for Semantic Segmentation

- Paper: https://openaccess.thecvf.com/content/CVPR2021/html/Liu_Source-Free_Domain_Adaptation_for_Semantic_Segmentation_CVPR_2021_paper.html?ref=https://githubhelp.com

（2）Source-free unsupervised domain adaptation for cross-modality abdominal multi-organ segmentation

- Paper: https://www.sciencedirect.com/science/article/pii/S0950705122005743

（3）Source free domain adaptation for medical image segmentation with fourier style mining

- Paper: https://www.sciencedirect.com/science/article/pii/S1361841522001049

- Code: https://github.com/CityU-AIM-Group/SFDA-FSM

（4）Source-free domain adaptation with aligned transfer and self-supervised learning

- Paper: https://link.springer.com/article/10.1007/s10489-025-06777-8

- Code: https://github.com/AI-EXP-group/UDA-AI

（5）VDM-DA: Virtual Domain Modeling for Source Data-Free Domain Adaptation

- Paper: https://ieeexplore.ieee.org/abstract/document/9530705

（6）SoFA: Source-Data-Free Feature Alignment for Unsupervised Domain Adaptation

- Paper: https://openaccess.thecvf.com/content/WACV2021/html/Yeh_SoFA_Source-Data-Free_Feature_Alignment_for_Unsupervised_Domain_Adaptation_WACV_2021_paper.html

（7）3C-GAN: Model Adaptation: Unsupervised Domain Adaptation without Source Data

- Paper: https://arxiv.org/abs/2502.19316

（8）Source Data-free Unsupervised Domain Adaptation for Semantic Segmentation

- Paper: https://dl.acm.org/doi/abs/10.1145/3474085.3475384

（9）ProxyMix: Proxy-based Mixup training with label refinery for source-free domain adaptation (2023)

- Paper: https://www.sciencedirect.com/science/article/pii/S0893608023004240

- Code: https://github.com/YuheD/ProxyMix

### Self-Supervised Knowledge Distillation

（1）Unsupervised Black-Box Model Domain Adaptation for Brain Tumor Segmentation

- Paper: https://www.frontiersin.org/journals/neuroscience/articles/10.3389/fnins.2022.837646/full

（2）DINE: Domain Adaptation From Single and Multiple Black-Box Predictors

- Paper: https://openaccess.thecvf.com/content/CVPR2022/html/Liang_DINE_Domain_Adaptation_From_Single_and_Multiple_Black-Box_Predictors_CVPR_2022_paper.html

- Code: https://github.com/tim-learn/DINE

（3）Dreaming to Distill: Data-Free Knowledge Transfer via DeepInversion

- Paper: https://openaccess.thecvf.com/content_CVPR_2020/html/Yin_Dreaming_to_Distill_Data-Free_Knowledge_Transfer_via_DeepInversion_CVPR_2020_paper.html

- Code: https://github.com/NVlabs/DeepInversion

### Self-supervised Pseudo labeling

（1）SHOT：Do We Really Need to Access the Source Data? Source Hypothesis Transfer for Unsupervised Domain Adaptation

- Paper: https://proceedings.mlr.press/v119/liang20a.html

- Code:  https://github.com/tim-learn/SHOT

（2）Domain-Specific Batch Normalization for Unsupervised Domain Adaptation

- Paper: https://openaccess.thecvf.com/content_CVPR_2019/html/Chang_Domain-Specific_Batch_Normalization_for_Unsupervised_Domain_Adaptation_CVPR_2019_paper.html

（3）SHOT++：Source Data-Absent Unsupervised Domain Adaptation Through Hypothesis Transfer and Labeling Transfer

- Paper: https://ieeexplore.ieee.org/abstract/document/9512429

- Code: https://github.com/tim-learn/SHOT-plus

（4）CoWA: Confidence Score for Source-Free Unsupervised Domain Adaptation

- Paper: https://proceedings.mlr.press/v162/lee22c.html

- Code: https://github.com/Jhyun17/CoWA-JMDS

（5）CausalDA: Unified Source-Free Domain Adaptation

- Paper: https://arxiv.org/abs/2403.07601

- Code: https://github.com/tntek/source-free-domain-adaptation

（6）AFM-SFDA : Adaptive margin for unsupervised domain adaptation without source data

- Paper: https://www.sciencedirect.com/science/article/pii/S107731422500178X

（7）Generative Alignment of Posterior Probabilities for Source-Free Domain Adaptation

- Paper: https://openaccess.thecvf.com/content/WACV2023/html/Chhabra_Generative_Alignment_of_Posterior_Probabilities_for_Source-Free_Domain_Adaptation_WACV_2023_paper.html

## 2、Multi-Source-Free Domain Adaptation，MSFDA

### Source model selection and reweighting

（1）DECISION: Unsupervised Multi-Source Domain Adaptation Without Access to Source Data

- Paper: https://openaccess.thecvf.com/content/CVPR2021/html/Ahmed_Unsupervised_Multi-Source_Domain_Adaptation_Without_Access_to_Source_Data_CVPR_2021_paper.html

（2）CAiDA: Confident Anchor-Induced Multi-Source Free Domain Adaptation

- Paper: https://proceedings.neurips.cc/paper/2021/hash/168908dd3227b8358eababa07fcaf091-Abstract.html

- Code: https://github.com/Learning-group123/CAiDA

（3）CODA: Consistency-guided Multi-Source-Free Domain Adaptation

- Paper: https://www.sciencedirect.com/science/article/pii/S0952197624016555

- Code: https://github.com/Liuziyi1999/CODA

（4）DFMTrans: Make source-free transfer great: Dynamic uncertainty-driven confident fusion for multi-source-free domain adaptation

- Paper: https://www.sciencedirect.com/science/article/pii/S1566253525009212

- Code: https://github.com/chengnan1430/DFM-trans

（5）DATE: Discriminability and Transferability Estimation: A Bayesian Source Importance Estimation Approach for Multi-Source-Free Domain Adaptation

- Paper: https://ojs.aaai.org/index.php/AAAI/article/view/25946

- Code: https://github.com/zhyhan/DATE

（6）Bi-ATEN: Agile Multi-Source-Free Domain Adaptation

- Paper: https://ojs.aaai.org/index.php/AAAI/article/view/29272
- Code: https://github.com/TL-UESTC/Bi-ATEN

（7）MSA2C2：More will be better: Multi-source-free aggregation adaptation with confidence calibration for fault diagnosis

- Paper: https://www.sciencedirect.com/science/article/pii/S1474034625006639

### Source model collaboration and knowledge distillation

（1）KD3A: Unsupervised Multi-Source Decentralized Domain Adaptation via Knowledge Distillation

- Paper: https://ui.adsabs.harvard.edu/abs/2020arXiv201109757F/abstract

- Code: https://github.com/FengHZ/KD3A

（2）Multiple Source-Free Domain Adaptation Network Based on Knowledge Distillation for Machinery Fault Diagnosis

- Paper: https://ieeexplore.ieee.org/abstract/document/10174649

（3）UAD: Multi-Source-Free Domain Adaptation via Uncertainty-Aware Adaptive Distillation

- Paper: https://ieeexplore.ieee.org/abstract/document/10635548
- Code: https://github.com/YXSong000/UAD

（4）Adversarial Teacher-Student Learning for Unsupervised Domain Adaptation

- Paper: https://ieeexplore.ieee.org/abstract/document/8461682

（5）Domain Adaptive Ensemble Learning

- Paper: https://ieeexplore.ieee.org/abstract/document/9540778
- Code: https://github.com/KaiyangZhou/Dassl.pytorch

### Graph structure learning

（1）Non-IID Transfer Learning on Graphs

- Paper: https://ojs.aaai.org/index.php/AAAI/article/view/26231

- Code: https://github.com/junwu6/GRADE

（2）Graph Domain Adaptation via Theory-Grounded Spectral Regularization

- Paper: https://par.nsf.gov/biblio/10419613

- Code: https://github.com/Shen-Lab/GDA-SpecReg

（3）Aggregate to Adapt: Node-Centric Aggregation for Multi-Source-Free Graph Domain Adaptation

- Paper: https://dl.acm.org/doi/abs/10.1145/3696410.3714605

（4）Graph structure learning guided multi-source-free domain adaptation for mechanical fault diagnosis

- Paper: https://www.sciencedirect.com/science/article/pii/S1474034625006627

# Part 3: Survey Paper

（1）A Review of Deep Transfer Learning and Recent Advancements

- Paper: https://www.mdpi.com/2227-7080/11/2/40

（2）A Survey on Adversarial Domain Adaptation

- Paper: https://link.springer.com/article/10.1007/s11063-022-10977-5

（3）A Comprehensive Survey on Source-Free Domain Adaptation (2024)

- Paper: https://ieeexplore.ieee.org/abstract/document/10452835

（4）Domain Adaptation: A Survey

- Paper: https://link.springer.com/chapter/10.1007/978-981-19-7867-8_47

（5）Domain Adaptation: Challenges, Methods, Datasets, and Applications (2023)

- Paper: https://ieeexplore.ieee.org/abstract/document/10017290

（6）Multi-source Domain Adaptation in the Deep Learning Era: A Systematic Survey (2020)

- Paper: https://arxiv.org/abs/2002.12169

（7）Source-free unsupervised domain adaptation: A survey (2024)

- Paper: https://www.sciencedirect.com/science/article/pii/S0893608024001540

（8）Transfer Adaptation Learning: A Decade Survey (2022)

- Paper: https://ieeexplore.ieee.org/abstract/document/9802910

（9）A review of recent advances and strategies in transfer learning (2025)

- Paper: https://link.springer.com/article/10.1007/s13198-024-02684-2

（10）Transfer learning in robotics: An upcoming breakthrough? A review of promises and challenges(2024)

- Paper: https://journals.sagepub.com/doi/full/10.1177/02783649241273565



# Part 4: Results

### Results on digit datasets

| Category |  Methods  | M→U  | U→M  | S→M  | Avg  |
| :------: | :-------: | :--: | :--: | :--: | :--: |
|  SSADA   |   DANN    | 77.1 | 73.0 | 73.9 | 74.6 |
|          |   ADDA    | 89.4 | 90.1 | 76.0 | 85.1 |
|          |   CDAN    | 93.9 | 96.9 | 88.5 | 93.1 |
|          |  CDAN+E   | 95.6 | 98.0 | 89.2 | 94.3 |
|          |  M-ADDA   | 95.2 | 94.0 |  -   | 94.6 |
|          |   TVT*    | 98.2 | 99.4 | 99.0 | 98.9 |
|          |  VAADA1   | 91.5 | 97.3 | 89.9 | 92.9 |
|          |  VAADA2   | 85.5 | 84.5 | 76.1 | 82.0 |
|          | CSTrans*  | 98.1 | 98.8 | 97.7 | 98.2 |
|  SSFDA   | SHOT-IM** | 91.9 | 96.8 | 89.6 | 92.8 |
|          |  SHOT**   | 98.0 | 98.4 | 98.9 | 98.4 |
|          | SHOT-IM++ | 98.4 | 97.7 | 98.5 | 98.2 |
|          |  SHOT++   | 98.4 | 97.8 | 98.9 | 98.4 |
|          |    GAP    | 97.6 | 98.4 | 99.1 | 98.4 |



### Results on Office-31

| Category |  Methods  | A→W  | D→W  |  W→D  | A→D  | D→A  | W→A  | Avg  |
| :------: | :-------: | :--: | :--: | :---: | :--: | :--: | :--: | :--: |
|  SSADA   | ResNet50  | 68.4 | 96.7 | 99.3  | 68.9 | 62.5 | 60.7 | 76.1 |
|          |   DANN    | 82.0 | 96.9 | 99.1  | 79.7 | 68.2 | 67.4 | 82.2 |
|          |   CDAN    | 93.1 | 98.2 | 100.0 | 89.8 | 70.1 | 68.0 | 86.6 |
|          |  CDAN+E   | 94.1 | 98.6 | 100.0 | 92.9 | 71.0 | 69.3 | 87.7 |
|          |   MADA    | 90.0 | 97.4 | 99.6  | 87.8 | 70.3 | 66.4 | 85.2 |
|          |   DSAN    | 93.6 | 98.3 | 100.0 | 90.2 | 73.5 | 74.8 | 88.4 |
|          |   DADA    | 94.5 | 98.7 | 100.0 | 93.6 | 69.5 | 71.5 | 88.0 |
|          |   TVT*    | 96.4 | 99.4 | 100.0 | 96.4 | 84.9 | 86.1 | 93.9 |
|          |   ACAN1   | 93.5 | 98.5 | 100.0 | 90.4 | 73.7 | 70.3 | 87.7 |
|          |   ACAN2   | 93.3 | 98.9 | 100.0 | 90.8 | 73.6 | 72.7 | 88.2 |
|          |   ACAN3   | 94.1 | 98.7 | 100.0 | 91.4 | 75.8 | 74.6 | 89.1 |
|          | CSTrans*  | 96.6 | 99.1 | 100.0 | 98.4 | 85.6 | 85.8 | 94.3 |
|          |    PSP    | 95.9 | 99.9 | 100.0 | 96.9 | 78.3 | 77.8 | 91.5 |
|  SSFDA   |   SHOT    | 90.1 | 98.4 | 99.9  | 94.0 | 74.7 | 74.3 | 88.6 |
|          |  SHOT++   | 90.4 | 98.7 | 99.9  | 94.3 | 76.2 | 75.8 | 89.2 |
|          |  CoNMix   | 94.0 | 98.1 | 100.0 | 88.8 | 77.2 | 75.2 | 88.9 |
|          |  C-SFDA   | 93.9 | 98.8 | 99.7  | 96.2 | 77.3 | 77.9 | 90.5 |
|          | UCON-SFDA | 95.4 | 98.9 | 100.0 | 94.8 | 77.1 | 77.1 | 90.6 |
|          |   TPDS    | 94.5 | 98.7 | 99.8  | 97.1 | 75.7 | 75.5 | 90.5 |
|          |  CADRN50  | 94.7 | 98.6 | 100.0 | 95.6 | 76.9 | 77.7 | 90.6 |
|          | CADTrans* | 97.6 | 99.3 | 99.8  | 97.8 | 81.7 | 81.7 | 93.0 |



| Category |  Methods   |  W   |   D   |  A   | Avg  |
| :------: | :--------: | :--: | :---: | :--: | :--: |
|   MSDA   |   M3SDA    | 99.4 | 96.2  | 55.4 | 83.7 |
|          |    SPS     | 99.3 | 100.0 | 73.8 | 91.0 |
|          |   C-AMDN   | 99.9 | 100.0 | 75.9 | 91.9 |
|  MSFDA   |  DECISION  | 98.4 | 99.6  | 75.4 | 91.1 |
|          |   CaiDA    | 98.9 | 99.8  | 75.8 | 89.8 |
|          |    KD3A    | 99.0 | 100.0 | 69.5 | 89.5 |
|          |   CRediT   | 98.9 | 99.8  | 76.3 | 91.7 |
|          |    CODA    | 98.9 | 99.8  | 76.7 | 91.8 |
|          | DFM-Trans* | 99.3 | 100.0 | 86.0 | 95.1 |



### Results on ImageCLEF-DA

| Category | Methods  | I→P  | P→I  | I→C  | C→I  | C→P  | P→C  | Avg  |
| :------: | :------: | :--: | :--: | :--: | :--: | :--: | :--: | :--: |
|  SSADA   | ResNet50 | 74.8 | 83.9 | 91.5 | 78.0 | 65.5 | 91.2 | 80.7 |
|          |   DANN   | 75.0 | 86.2 | 96.2 | 87.0 | 74.3 | 91.5 | 85.0 |
|          |   CDAN   | 76.7 | 90.6 | 97.0 | 90.5 | 74.5 | 93.5 | 87.1 |
|          |   MADA   | 75.0 | 87.9 | 96.0 | 88.8 | 75.2 | 92.2 | 85.8 |
|          |   DAAN   | 78.3 | 91.3 | 94.4 | 88.0 | 73.5 | 94.3 | 86.6 |
|          |   DADA   | 79.0 | 93.2 | 98.2 | 92.3 | 77.8 | 95.0 | 89.3 |
|          |   DSAN   | 80.2 | 93.3 | 97.2 | 93.8 | 80.8 | 95.9 | 90.2 |
|          |  ACAN1   | 80.3 | 93.8 | 97.7 | 93.4 | 79.3 | 97.0 | 90.3 |
|          |  ACAN2   | 80.5 | 94.0 | 97.9 | 93.3 | 80.5 | 96.6 | 90.5 |
|          |  ACAN3   | 80.0 | 93.1 | 97.0 | 93.3 | 80.5 | 95.7 | 89.9 |
|          |   PSP    | 82.5 | 95.6 | 97.5 | 94.9 | 82.1 | 96.5 | 91.5 |
|          | CSTrans* | 82.0 | 97.2 | 98.2 | 97.0 | 80.0 | 98.2 | 92.1 |



### Results on Office-Home

|  Methods   | A→C  | A→P  | A→R  | C→A  | C→P  | C→R  | P→A  | P→C  | P→R  | R→A  | R→C  | R→P  | Avg  |
| :--------: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: |
|  ResNet50  | 34.9 | 50.0 | 58.0 | 37.4 | 41.9 | 46.2 | 38.5 | 31.2 | 60.4 | 53.9 | 41.2 | 59.9 | 46.1 |
|    DANN    | 45.6 | 59.3 | 70.1 | 47.0 | 58.5 | 60.9 | 46.1 | 43.7 | 68.5 | 63.2 | 51.8 | 76.8 | 57.6 |
|   CDAN+E   | 54.6 | 74.1 | 78.1 | 63.0 | 72.2 | 74.1 | 61.6 | 52.3 | 79.1 | 72.3 | 57.3 | 82.8 | 68.5 |
| CDTrans-S* | 60.6 | 79.5 | 82.4 | 75.6 | 81.0 | 82.3 | 72.5 | 56.7 | 84.4 | 77.0 | 59.1 | 85.5 | 74.7 |
| CDTrans-B* | 68.8 | 85.0 | 86.9 | 81.5 | 87.1 | 87.3 | 79.6 | 63.3 | 88.2 | 82.0 | 66.0 | 90.6 | 80.5 |
|   SliDA    | 52.8 | 72.3 | 77.2 | 63.5 | 72.3 | 73.3 | 64.8 | 52.2 | 79.7 | 72.4 | 57.8 | 82.8 | 68.4 |
|    TVT*    | 74.9 | 86.8 | 89.5 | 82.8 | 88.0 | 88.3 | 79.8 | 71.9 | 90.1 | 85.5 | 74.6 | 90.6 | 83.6 |
|   ACAN2    | 54.2 | 71.4 | 77.9 | 63.9 | 70.9 | 71.5 | 63.9 | 60.1 | 80.5 | 74.4 | 60.4 | 83.9 | 69.4 |
|   ACAN3    | 56.0 | 69.7 | 76.9 | 64.5 | 71.8 | 70.9 | 64.2 | 60.7 | 78.4 | 74.4 | 61.0 | 83.4 | 69.3 |
|    TPDS    | 59.3 | 80.3 | 82.1 | 70.6 | 79.4 | 80.9 | 69.8 | 56.8 | 82.1 | 74.5 | 61.2 | 85.3 | 73.5 |
|    PSP     | 61.5 | 78.5 | 83.3 | 69.6 | 78.4 | 80.7 | 70.9 | 56.6 | 83.8 | 74.9 | 64.7 | 84.8 | 74.0 |
|  CSTrans*  | 76.0 | 90.2 | 91.0 | 84.8 | 91.1 | 90.2 | 83.0 | 73.0 | 91.5 | 86.1 | 75.1 | 92.4 | 85.4 |
|  CADRN50   | 59.9 | 81.3 | 83.6 | 70.5 | 79.4 | 80.4 | 69.4 | 58.7 | 84.9 | 74.6 | 60.6 | 85.8 | 74.1 |
| CADTrans*  | 64.3 | 87.8 | 86.3 | 82.5 | 91.8 | 88.4 | 80.3 | 60.8 | 88.9 | 82.5 | 76.8 | 90.5 | 81.7 |



| Category |  Methods   |  Ar  |  Cl  |  Pr  |  Rw  | Avg  |
| :------: | :--------: | :--: | :--: | :--: | :--: | :--: |
|   MSDA   |   M3SDA    | 67.2 | 63.5 | 79.1 | 79.4 | 72.3 |
|          | Detective  | 86.0 | 86.9 | 91.8 | 95.2 | 89.9 |
|          |   C-AMDN   | 76.3 | 66.2 | 87.1 | 84.6 | 78.6 |
|  MSFDA   |  DECISION  | 73.3 | 58.7 | 82.9 | 84.0 | 74.7 |
|          |   CaiDA    | 70.3 | 55.0 | 83.0 | 80.7 | 72.2 |
|          |    DATE    | 75.2 | 60.9 | 85.2 | 84.0 | 76.3 |
|          |  Bi-ATEN*  | 76.7 | 61.6 | 85.2 | 84.7 | 77.1 |
|          |   CRediT   | 75.6 | 62.1 | 84.8 | 85.3 | 77.0 |
|          | DFM-Trans* | 88.3 | 78.5 | 93.6 | 92.6 | 88.3 |
|          |    CODA    | 74.4 | 61.1 | 85.7 | 84.2 | 76.4 |

