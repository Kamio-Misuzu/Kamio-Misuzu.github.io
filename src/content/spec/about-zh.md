# 曾智尊 <span class="resume-name-en">Zhizun Zeng</span>

深圳大学计算机科学与技术硕士生，本科毕业于桂林电子科技大学人工智能专业。研究方向以视频世界模型为主，也关注多模态学习和医学影像分析，并具备模型评测、推理优化与端侧部署经验。

## 教育经历

<div class="edu-list">

<article class="edu-card">
<div class="edu-marker" aria-hidden="true"></div>
<div class="edu-body">
<h3 class="edu-school">深圳大学</h3>
<p class="edu-degree">计算机与软件学院 · 计算机科学与技术 · 硕士</p>
<div class="edu-meta">
<span class="edu-pill edu-pill-date">2026.09 – 2029.06</span>
<span class="edu-pill edu-pill-loc">广东深圳</span>
</div>
</div>
</article>

<article class="edu-card">
<div class="edu-marker" aria-hidden="true"></div>
<div class="edu-body">
<h3 class="edu-school">桂林电子科技大学</h3>
<p class="edu-degree">人工智能学院 · 人工智能 · 本科</p>
<div class="edu-meta">
<span class="edu-pill edu-pill-date">2022.09 – 2026.06</span>
<span class="edu-pill edu-pill-loc">广西桂林</span>
</div>
<p class="edu-degree">GPA 4.45 / 5 · 专业前 2% · 获推免资格</p>
</div>
</article>

</div>

## 研究兴趣

<div class="interest-tags">
<span class="interest-tag">视频世界模型</span>
<span class="interest-tag">Reward Model</span>
<span class="interest-tag">强化学习</span>
<span class="interest-tag">VLM</span>
<span class="interest-tag">MLLM</span>
<span class="interest-tag">Diffusion Models</span>
<span class="interest-tag">Flow Matching</span>
<span class="interest-tag">医学图像分割</span>
<span class="interest-tag">多模态学习</span>
</div>

## 实习经历

<div class="news-list">
<article class="news-card"><h3 class="news-title">南京开为网络科技有限公司</h3><p class="news-meta">2026.07 - 2026.09 · 南京 · 科研实习生 · 图像生成组（大模型评测）</p></article>
</div>

## 论文与投稿

### 第一作者 / 学生一作

<div class="publication-list">
<details class="publication-card">
<summary class="publication-summary">
<span>
<h3 class="publication-title">MSConvFormer: A Multi-Scale Depthwise Convolution Transformer for Medical Time Series Classification</h3>
<p class="publication-authors">Zhizun Zeng, Jiamin Guan, Zilong Shao, Wei Zhang</p>
<p class="publication-venue">Arabian Journal for Science and Engineering (AJSE) (JCR-Q2) · 第一作者 · 已录用 · <time datetime="2026">2026</time></p>
</span>
<span class="publication-cue">详情</span>
</summary>
<div class="publication-body" lang="en">
<h4 lang="zh">摘要</h4>
<p>Medical time series such as electroencephalography (EEG) and electrocardiography (ECG) encode diagnostic information across multiple temporal scales. Transformer models capture long-range dependencies but provide limited explicit inductive bias for scale-specific local morphology, whereas convolutional networks extract local patterns efficiently but may be constrained in modelling sequence-wide dependencies. We present MSConvFormer, a hybrid classifier combining Multi-Scale Temporal Convolution (MSTC) blocks with a Transformer encoder. Parallel depthwise-separable convolutions with different kernel sizes and dilation rates extract multi-scale temporal features, while feature fusion and residual connections integrate local representations. The Transformer models sequence-wide dependencies, attention-based temporal pooling aggregates informative features, and latent-space Manifold Mixup provides training regularisation. Experiments on three public EEG and ECG benchmarks show that MSConvFormer achieves subject-independent macro-F1 scores of 84.68%, 55.72% and 84.45% on APAVA, ADFTD and PTB, respectively, with 57.89% accuracy on the three-class ADFTD task. Local five-seed comparisons with HM-BiTCN and Medformer show higher mean accuracy and macro-F1 across all three datasets, although probability-ranking metrics exhibit trade-offs. A unified NVIDIA RTX 4090 benchmark further demonstrates faster median and P95 inference than five Transformer comparators. These results highlight the classification effectiveness and inference efficiency of MSConvFormer under the evaluated protocols, while broader clinical generalisation requires further validation.</p>
</div>
</details>

<details class="publication-card">
<summary class="publication-summary">
<span>
<h3 class="publication-title">DMKformer: A Dual-Path Routing Transformer with Hybrid Mamba and KAN for Medical Time Series</h3>
<p class="publication-authors">Zhizun Zeng, Qiuyuan Gan, Wei Zhang, Yujie Li</p>
<p class="publication-venue">Signal, Image and Video Processing，2026。（JCR-Q3） · 第一作者 · 录用</p>
</span>
<span class="publication-cue">详情</span>
</summary>
<div class="publication-body">
<h4>Abstract</h4>
<p>Transformer has shown great potential in modeling global dependencies in sequential data, research on Transformer-based variant architectures for medical time series analysis has attracted growing attention. However, challenges remain in capturing complex local patterns and long-term dependencies in medical time series due to their high-dimensional nonlinearities and temporal correlations. To address this, we propose a Transformer model DMKformer which incorporates a new feature fusion strategy named 2R-Attention. Specifically, on the basis of the original Transformer, we adopt the STAR and the self-attention structure to enhance the ability of the attention module to capture and utilize the information of long-term dependencies in the global signal. Meanwhile, a one-dimensional DWC module is introduced to improve local information capture and reduce overfitting. Additionally, we employ Mamba to optimize FFN for long sequences and utilize a KAN network to strengthen classification capabilities. We conduct extensive experiments on three publicly available datasets under both subject-independent and subject-dependent settings. The experimental results demonstrate that our method outperforms 11 benchmark models, achieving an average F1 score improvement of 2%, validating its effectiveness.</p>
<div class="publication-links">
<a class="publication-link-disabled" href="https://link.springer.com/article/10.1007/s11760-026-05188-7">
  Paper
</a>

<details class="publication-bibtex-details">
<summary class="publication-resource">BibTeX</summary>
<pre class="publication-bibtex"><code>@article{Zeng2026DmkformerAD,
  title={Dmkformer: a dual-path routing Transformer with hybrid Mamba and KAN for medical time series},
  author={Zhizun Zeng and Qiuyuan Gan and Wei Zhang and Yujie Li},
  journal={Signal, Image and Video Processing},
  year={2026},
  url={https://api.semanticscholar.org/CorpusID:286478032}
}</code></pre>
</details>
</div>
</div>
</details>

<details class="publication-card">
<summary class="publication-summary">
<span>
<h3 class="publication-title">GA-YOLOv8: A Road Defect Detection Model Based on Improved YOLOv8</h3>
<p class="publication-authors">ZhiZun Zeng, RongJie Liu, YongHang Huang, YuJie Li, BenYing Tan</p>
<p class="publication-venue">VSIP 2025。（EI-Core/ACM） · 第一作者 · 录用</p>
</span>
<span class="publication-cue">详情</span>
</summary>
<div class="publication-body">
<h4>Abstract</h4>
<p>Timely and accurate detection of pavement defects is essential for maintaining road safety. Traditional manual detection methods are labor-intensive, costly, and inefficient. To address the challenges posed by various defect scales, complex backgrounds, and subtle visibility of defects, this paper proposes an enhanced pavement defect detection model, GA-YOLOv8s, based on YOLOv8s. Our approach contains several key improvements. First, we add an additional P6 layer to YOLOv8s, thus introducing a multi-scale detection strategy that enables the model to capture deeper semantic features and improve the detection of small targets such as cracks. Second, we propose the C2f-GDC module, which maintains the model’s ability to extract fine-grained features, especially for small defects such as cracks, while reducing GFLOPs. Finally, we integrate the Adaptive Graphic Channel Attention (AGCA) mechanism to improve cross-layer feature fusion to effectively balance deep semantic information and shallow geometric details. Experimental results show that the mAP value is improved by 3.5% compared to the YOLOv8s model. Compared with other algorithms, the method proposed in this paper performs better in small and mild damage detection.</p>
<div class="publication-links">
<a class="publication-link-disabled" href="https://dl.acm.org/doi/10.1145/3708568.3708574">
  Paper
</a>

<details class="publication-bibtex-details">
<summary class="publication-resource">BibTeX</summary>
<pre class="publication-bibtex"><code>@inproceedings{10.1145/3708568.3708574,
author = {Zeng, ZhiZun and Liu, RongJie and Huang, YongHang and Li, YuJie and Tan, BenYing},
title = {GA-YOLOv8: A Road Defect Detection Model Based on Improved YOLOv8},
year = {2025},
isbn = {9798400709647},
publisher = {Association for Computing Machinery},
address = {New York, NY, USA},
url = {https://doi.org/10.1145/3708568.3708574},
doi = {10.1145/3708568.3708574},
booktitle = {Proceedings of the 2024 6th International Conference on Video, Signal and Image Processing},
pages = {36–41},
numpages = {6},
keywords = {Object Detection, Cross-Layer Feature Fusion, C2f-GDC Module, Adaptive Graphic Channel Attention (AGCA)},
series = {VSIP '24}
}</code></pre>
</details>
</div>
</div>
</details>

<details class="publication-card">
<summary class="publication-summary">
<span>
<h3 class="publication-title">MamKanformer: A hybrid Mamba and KAN model based on Medformer for Medical Time-Series Classification</h3>
<p class="publication-authors">Zhizun Zeng, Qiuyuan Gan, Zhoukun Yan, Wei Zhang</p>
<p class="publication-venue">CAIT 2024。（EI-Core/IEEE） · 第一作者 · 录用</p>
</span>
<span class="publication-cue">详情</span>
</summary>
<div class="publication-body">
<h4>Abstract</h4>
<p>The rapid advancements in sensing technology and artificial intelligence have spurred a substantial number of novel demands and challenges within the realm of medical time series analysis. Notably, the effective extraction and utilization of the long-term and short-term dependency relationships, along with the features at various granularities encapsulated within high-dimensional and multivariate time series, have emerged as one of the pressing issues that demand immediate resolution. To address these, we propose a deep learning model MamKanformer for multichannel EEG signal processing. The model firstly solves the problem of long-short term dependencies which are difficult to be modeled effectively by Feed Forward in Transformer by using Mamba architecture. Subsequently, Kan is utilized to capture the critical feature information of different granularities contained in the time series data to assist in enhancing the output of the model. Finally, extensive experiments conducted on three public datasets have effectively verified the efficacy of the method proposed in this paper. Specifically, the MamKanformer model has demonstrated a superior performance over the other 11 baselines. It has achieved an average top ranking across all six metrics within the three datasets, which unequivocally attests to the outstanding capabilities of our proposed method.</p>
<div class="publication-links">
<a class="publication-link-disabled" href="https://ieeexplore.ieee.org/document/10962940">
  Paper
</a>

<details class="publication-bibtex-details">
<summary class="publication-resource">BibTeX</summary>
<pre class="publication-bibtex"><code>@INPROCEEDINGS{10962940,
  author={Zeng, Zhizun and Gan, Qiuyuan and Yan, Zhoukun and Zhang, Wei},
  booktitle={2024 5th International Conference on Computers and Artificial Intelligence Technology (CAIT)}, 
  title={MamKanformer: A hybrid Mamba and KAN model based on Medformer for Medical Time-Series Classification}, 
  year={2024},
  volume={},
  number={},
  pages={212-217},
  keywords={Deep learning;Time series analysis;Brain modeling;Transformers;Feature extraction;Electroencephalography;Stability analysis;Feeds;Artificial intelligence;Signal resolution;EEG;multivariate time series;Transformer;Mamba;Kan},
  doi={10.1109/CAIT64506.2024.10962940}}</code></pre>
</details>
</div>
</div>
</details>
</div>

### 合作作者

<div class="publication-list">
<details class="publication-card">
<summary class="publication-summary"><span><h3 class="publication-title">AdaCARLA: Adaptive Optimization for Self-supervised Contrastive Learning for Time Series Anomaly Detection</h3><p class="publication-venue">ICONIP 2026 · CCF-C · 第二作者 · 摘要展示录用</p></span><span class="publication-cue">+</span></summary>
<div class="publication-body"><figure class="publication-acceptance"><a href="/publications/adacarla-iconip-2026-acceptance.png" target="_blank" rel="noopener"><img src="/publications/adacarla-iconip-2026-acceptance.png" alt="AdaCARLA 获 ICONIP 2026 摘要展示录用的邮件通知" width="2040" height="1005" loading="lazy" decoding="async" /></a><figcaption>ICONIP 2026 摘要展示录用通知（点击查看原图）</figcaption></figure></div>
</details>

<details class="publication-card">
<summary class="publication-summary">
<span>
<h3 class="publication-title">Gaze Estimation based on Visual State Space Model with Hybrid Features</h3>
<p class="publication-authors">Yujie Li, Rongjie Liu, Zhizun Zeng, Ziwen Wang, Yuhang Hong, Benying Tan</p>
<p class="publication-venue">ACM Transactions on Sensor Networks，2025。（JCR-Q1/CCF-B） · 学生二作 · 录用</p>
</span>
<span class="publication-cue">详情</span>
</summary>
<div class="publication-body">
<h4>Abstract</h4>
<p>Visual State Space Model (denoted as VMamba), a vision-based model proposed to introduce Mamba into computer vision, has shown strong performance in recent work on computer vision tasks. However, the performance of VMamba in gaze estimation is still to be explored. In this paper, we propose two VMamba-based gaze estimation approaches: GazeVM-Pure based on pure VMamba and GazeVM-Hybrid based on hybrid VMamba. GazeVM-Pure is used to estimate gaze direction according to the original VMamba structure. GazeVM-Hybrid combines Convolutional Neural Network (CNN) and VMamba, where the Visual State Space (VSS) Block (the core module of VMamba) is used as a complementary component of the CNN. In GazeVM-Hybrid, the convolutional layers of ResNet-34 are used to learn local feature maps from face images, and VSS Block is used to capture global relations from feature maps. The experimental results show that GazeVM-Hybrid exhibits superior performance compared with existing state-of-the-art techniques with a nearly 0.11 decrease in angle error compared with Static Transformer Temporal Differential Network (STTDN) on the EyeDiap dataset.</p>
<div class="publication-links">
<a class="publication-link-disabled" href="https://dl.acm.org/doi/10.1145/3765746">
  Paper
</a>

<details class="publication-bibtex-details">
<summary class="publication-resource">BibTeX</summary>
<pre class="publication-bibtex"><code>@article{10.1145/3765746,
author = {Li, Yujie and Liu, Rongjie and Zeng, Zhizun and Wang, Ziwen and Hong, Yuhang and Tan, Benying},
title = {Gaze Estimation Based on Visual State Space Model with Hybrid Features},
year = {2025},
publisher = {Association for Computing Machinery},
address = {New York, NY, USA},
issn = {1550-4859},
url = {https://doi.org/10.1145/3765746},
doi = {10.1145/3765746},
note = {Just Accepted},
journal = {ACM Trans. Sen. Netw.},
month = sep,
keywords = {Gaze Estimation, State Space Model, VMamba, Hybrid Model}
}</code></pre>
</details>
</div>
</div>
</details>
</div>

## 项目经历

<div class="publication-list">
<details class="publication-card">
<summary class="publication-summary"><span><h3 class="publication-title">基于轻量化神经网络的实时道路安全检测系统</h3><p class="publication-venue">省级大创 · 项目负责人 · 2024.05 - 2025.05</p></span><span class="publication-cue">+</span></summary>
<div class="publication-body"><ul>
<li><strong>模型：</strong>以 YOLOv8s 为基线设计 C2f-GDC（DynamicConv）模块，对比 7 种注意力机制后选用 AGCA；mAP@0.5 从 87.4% 提升至 90.9%，GFLOPs 降低约 8%。</li>
<li><strong>部署：</strong>完成 PyTorch（.pt）、ONNX 到 NCNN 的转换，解决算子兼容和量化精度损失问题；经 JNI 调用 C++ 推理，在 vivo S15e 上实现 30+ FPS 实时检测，并支持图片、视频上传检测与可视化。</li>
<li><strong>成果：</strong>第一作者论文 GA-YOLOv8；软件著作权《道路安全检测系统》。</li>
</ul></div>
</details>

<details class="publication-card">
<summary class="publication-summary"><span><h3 class="publication-title">GazeScreen：基于摄像头的 2D 屏幕眼动追踪系统</h3><p class="publication-venue">国家级大创 · 第二负责人 · 2024.05 - 2026.05</p></span><span class="publication-cue">+</span></summary>
<div class="publication-body"><ul>
<li><strong>模型：</strong>参与设计融合 ResNet-34 与 VSS Block 的 CNN-VMamba 架构，在 EyeDiap 上将平均角度误差降至 4.91°，仅增加约 0.25 GFLOPs。</li>
<li><strong>系统：</strong>基于 OpenCV 和 PyTorch 搭建实时采集与推理管线，完成视线方向到屏幕 2D 坐标的映射与平滑，实现注视点实时定位和可视化。</li>
<li><strong>成果：</strong>学生二作论文录用于 ACM TOSN 2025（JCR-Q1 / CCF-B）。</li>
</ul></div>
</details>

<details class="publication-card">
<summary class="publication-summary"><span><h3 class="publication-title">“桂界遗梦”：数字 IP 驱动的非遗沉浸式传承元宇宙</h3><p class="publication-venue">省级大创 · 第二负责人 · 2025.05 - 2026.05</p></span><span class="publication-cue">+</span></summary>
<div class="publication-body"><ul>
<li><strong>AIGC：</strong>主导 IP 角色生成模块，基于 LoRA 微调实现非遗主题角色形象的可控生成，接入大语言模型构建多语言智能对话交互。</li>
<li><strong>集成：</strong>对接 XR 沉浸式场景与区块链数字藏品模块，支撑零代码创作空间落地；申请发明专利《一种非遗 AR 智能导览眼镜》。</li>
</ul></div>
</details>

<details class="publication-card">
<summary class="publication-summary"><span><h3 class="publication-title">校园智能问答 App：LoRA 微调大模型的新生助手</h3><p class="publication-venue">核心成员</p></span><span class="publication-cue">+</span></summary>
<div class="publication-body"><ul>
<li><strong>数据与微调：</strong>独立构建涵盖校园导航、餐饮推荐、信息查询和活动管理等场景的 1,000+ 条指令对数据，完成清洗、指令格式化与质量筛选，开展开源大模型 LoRA 高效微调。</li>
<li><strong>服务：</strong>使用 Flask 封装推理接口并对接前端，实现 Android 端对话式问答；获软件著作权《校园智能问答 App》。</li>
</ul></div>
</details>
</div>

## 竞赛获奖

<ul class="award-list">
<li class="award-item award-silver has-cert" data-cert-title="华为杯研究生数学建模竞赛 · 2026" aria-haspopup="dialog">
<span class="award-medal" aria-hidden="true">2nd</span><div class="award-text"><p class="award-name">华为杯研究生数学建模竞赛</p><p class="award-detail">2026 · 国家级二等奖 · Top 2.5%</p></div>
<template data-cert-gallery-content>
<p class="cert-gallery-hint">上下滑动查看两份证明</p>
<figure><figcaption>获奖证书</figcaption><img src="/awards/huawei-cup-2026-award.webp" alt="华为杯研究生数学建模竞赛二等奖证书" width="1202" height="1700" decoding="async" /></figure>
<figure><figcaption>参赛证明</figcaption><img src="/awards/huawei-cup-2026-participation.webp" alt="华为杯研究生数学建模竞赛参赛证明" width="1202" height="1700" decoding="async" /></figure>
</template>
</li>
<li class="award-item award-gold has-cert" data-cert="/awards/huawei-ict.png" data-cert-title="华为 ICT 大赛 · 昇腾 AI 赛道 · 2025 · 全球一等奖"><span class="award-medal" aria-hidden="true">1st</span><div class="award-text"><p class="award-name">华为 ICT 大赛 · 昇腾 AI 赛道</p><p class="award-detail">2025 · 全球一等奖</p></div></li>
<li class="award-item has-cert" data-cert="/awards/icm-mcm.png" data-cert-title="美国大学生数学建模竞赛 · 2025 · Honorable Mention"><span class="award-medal" aria-hidden="true">HM</span><div class="award-text"><p class="award-name">美国大学生数学建模竞赛</p><p class="award-detail">2025 · Honorable Mention</p></div></li>
<li class="award-item award-silver has-cert" data-cert="/awards/cumcm.jpg" data-cert-title="全国大学生数学建模竞赛 · 2024 · 国家级二等奖"><span class="award-medal" aria-hidden="true">2nd</span><div class="award-text"><p class="award-name">全国大学生数学建模竞赛</p><p class="award-detail">2024 · 国家级二等奖</p></div></li>
<li class="award-item award-silver has-cert" data-cert="/awards/challenge-cup.png" data-cert-title="挑战杯“集群突击”虚实联动赛 · 2024 · 国家级二等奖"><span class="award-medal" aria-hidden="true">2nd</span><div class="award-text"><p class="award-name">挑战杯“集群突击”虚实联动赛</p><p class="award-detail">2024 · 国家级二等奖</p></div></li>
<li class="award-item award-bronze has-cert" data-cert="/awards/blue-bridge.png" data-cert-title="“蓝桥杯”全国软件大赛 B 组 · 2025 · 国家级三等奖"><span class="award-medal" aria-hidden="true">3rd</span><div class="award-text"><p class="award-name">“蓝桥杯”全国软件大赛 B 组</p><p class="award-detail">2025 · 国家级三等奖</p></div></li>
<li class="award-item award-gold has-cert" data-cert="/awards/math-competition.jpg" data-cert-title="全国大学生数学竞赛 · 2023 · 省级一等奖"><span class="award-medal" aria-hidden="true">1st</span><div class="award-text"><p class="award-name">全国大学生数学竞赛</p><p class="award-detail">2023 · 省级一等奖</p></div></li>
</ul>

## 荣誉与奖学金

<ul class="award-list">
<li class="award-item"><span class="award-medal" aria-hidden="true">★</span><div class="award-text"><p class="award-name">研究生入学奖学金</p><p class="award-detail">2026 - 2027 学年 · CNY 15,000</p></div></li>
<li class="award-item"><span class="award-medal" aria-hidden="true">★</span><div class="award-text"><p class="award-name">校级二等奖学金</p><p class="award-detail">2023 - 2024 学年 · CNY 800</p></div></li>
<li class="award-item"><span class="award-medal" aria-hidden="true">★</span><div class="award-text"><p class="award-name">校级一等奖学金</p><p class="award-detail">2022 - 2023 学年 · CNY 1,600</p></div></li>
</ul>

## 知识产权

<div class="news-list">
<article class="news-card"><h3 class="news-title">一种非遗 AR 智能导览眼镜</h3><p class="news-meta">发明专利申请 · 2025.07</p><div class="news-description"></div></article>
<article class="news-card"><h3 class="news-title">校园智能问答 App</h3><p class="news-meta">软件著作权 · 2026</p><div class="news-description"></div></article>
<article class="news-card"><h3 class="news-title">道路安全检测系统</h3><p class="news-meta">软件著作权 · 2024.10</p><div class="news-description"></div></article>
</div>

## 专业技能

<ul>
<li><strong>语言：</strong>Python、C++、LaTeX。</li>
<li><strong>框架：</strong>PyTorch、Lightning、Ultralytics、diffusers、transformers、OpenCV、LangChain。</li>
<li><strong>工程：</strong>多卡并行推理、ONNX / NCNN 端侧部署、LoRA 高效微调、Flask 服务化、Linux / Git。</li>
<li><strong>英语：</strong>CET-4。</li>
</ul>
