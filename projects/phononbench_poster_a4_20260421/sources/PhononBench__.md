# PhononBench__

![PhononBench___p1_0.png](PhononBench___files/PhononBench___p1_0.png)

![PhononBench___p1_1.png](PhononBench___files/PhononBench___p1_1.png)

# PhononBench：晶体声子谱分钟级快速计算平台

![PhononBench___p1_2.png](PhononBench___files/PhononBench___p1_2.png)

联系人：韩小琪 作者： 韩小琪1，高泽峰1,*，李文考1，郭朋杰1，卢仲毅1,* 联系方式：18586147404 单位：1中国人民大学物理学院 箱：hanxiaoqi@ruc.edu.cn 邮

## PhononBench平台

![PhononBench___p1_3.png](PhononBench___files/PhononBench___p1_3.png)

### PhononBench（phononbench.cn）是一个基于Web的 自动化声子计算平台，用户仅需上传晶体CIF文件，即

### 可在约两分钟内完成结构弛豫与声子计算，并返回声 子色散、力常数矩阵及弛豫结构等完整结果。平台自 发布以来已累计调用超过8000次，受到来自美国劳伦

### 斯伯克利国家实验室、东北大学、香港中文大学、清 华大学、北京大学、中国科学院及多所国内外高校与 企业的使用与关注，并在计算效率、稳定性与结果可

靠性方面获得积极反馈。

## PhononBench摘要

![PhononBench___p1_4.png](PhononBench___files/PhononBench___p1_4.png)

近年来，生成式人工智能在晶体材料设计中取得了显著进展，催生了基 于图神经网络、扩散模型以及大语言模型等多种生成方法。然而，现有 评估体系主要依赖稳定性–唯一性–新颖性（S.U.N.）框架，其中“稳定性” 通常基于热力学判据，难以充分反映材料实际存在所必需的动力学稳定 性。相比之下，基于第一性原理的声子谱计算是评估动力学稳定性的金 标准，但其高昂计算成本长期制约了大规模系统评估。本研究提出了首 个面向生成晶体动力学稳定性的大规模基准——PhononBench。借助具备 DFT精度的MatterSim原子间势，我们对7种主流晶体生成模型生成的 133,838个结构开展了高通量声子计算与稳定性分析。结果表明，当前生 成模型在动力学稳定性方面仍存在显著不足：在-0.1 THz阈值下，整体平 均稳定率仅为32.15%，最佳模型MatterGen也仅达到45.05%。在性质调控 生成（如带隙约束）与空间群控制生成任务中，稳定性同样受限，平均 水平分别仅约41.0%与44.7%。此外，我们筛选出32,995个在严格阈值-

0. 001 THz下于整个布里渊区内均保持稳定的晶体结构，为后续材料探索

提供了高可靠候选库。PhononBench系统揭示了当前晶体生成模型在动力 学稳定性方面的关键瓶颈，建立了面向物理可实现材料设计的重要评估 标准与分析框架。相关数据集、计算结果及高通量评估流程已开源发布， 并提供在线平台，实现分钟级快速声子预测。

## PhononBench结果

(1) PhononBench首次在近万晶体的大规模基准上系统对比了9种通用机器学习势函数，证实MatterSim-v1是最接近DFT精度且无系统偏差的势函数模型 (2)通过对133,838个AI生成晶体中108,843个成功弛豫结构的声子计算，发现7种主流生成模型的平均动力学稳定率仅为32.15% (3)进一步物理起源分析表明，AI生成晶体的动力学不稳定并非随机误差，而是由高电负性元素、低配位数、高化学复杂度及电子性质等系统性因素驱动 (4) PhononBench网页版提供了分钟级的声子谱计算服务，使DFT专家可以一键式使用，目前已经超过200所高校和科研单位使用

![PhononBench___p1_5.png](PhononBench___files/PhononBench___p1_5.png)

![PhononBench___p1_6.png](PhononBench___files/PhononBench___p1_6.png)

![PhononBench___p1_7.png](PhononBench___files/PhononBench___p1_7.png)
