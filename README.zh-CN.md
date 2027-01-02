<p align="center"><img src="assets/cover.png" alt="Awesome Trustworthy Jev" width="75%"></p>

<p align="center"><a href="https://dongtsi.github.io/awesome-trustworthy-jev/?lang=zh"><img src="https://img.shields.io/badge/%E6%89%93%E5%BC%80%E5%8F%AF%E7%AD%9B%E9%80%89%E8%B5%84%E6%96%99%E5%BA%93-334155?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="打开可筛选资料库"></a></p>

<p align="center">搜索论文 · 多维筛选 · 交互图表</p>

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[English](README.md) · [Chinese](README.zh-CN.md)

Jev 模型基础、自身可信性，以及网络与系统安全应用的论文、模型、项目和技术文档。

共 `624` 条资源 · `314` 篇论文 · `260` 个项目 · `39` 份官方文档 · `11` 篇文章

**[打开在线资料库 →](https://dongtsi.github.io/awesome-trustworthy-jev/?lang=zh)** · [每日论文](daily/README.zh-CN.md) · [RSS](feed.xml) · [提交资料](CONTRIBUTING.md)

给 AI：[Read & contribute](AGENTS.md) · [Catalog](data/catalog.json) · [Taxonomy](data/taxonomy.json)

## 目录

- [研究目录](#research)
  - [模型基础](#foundations)
    - [架构与训练](#架构与训练)
    - [决策接口](#决策接口)
    - [推理与效率](#推理与效率)
    - [决策框架](#决策框架)
  - [可信性](#trustworthiness)
    - [安全防护](#安全防护)
    - [危害控制](#危害控制)
    - [可靠性](#可靠性)
    - [隐私](#隐私)
    - [公平性](#公平性)
    - [可解释性](#可解释性)
    - [透明性与可追责性](#透明性与可追责性)
  - [网络与系统安全应用](#applications)
    - [智能体与工具安全](#智能体与工具安全)
    - [代码与供应链安全](#代码与供应链安全)
    - [入侵与异常检测](#入侵与异常检测)
    - [钓鱼与欺诈检测](#钓鱼与欺诈检测)
    - [访问控制](#访问控制)
    - [工业与基础设施安全](#工业与基础设施安全)
    - [安全运营](#安全运营)
- [开放模型](#open-models)
- [数据集与基准](#datasets)
- [每日更新与统计](#activity)
- [参与贡献](#contributing)
- [引用](#citation)
- [相关目录](#related)
- [许可](#license)

<a id="research"></a>

## 研究目录

<a id="foundations"></a>

<details open>
<summary><strong>模型基础</strong></summary>

<a id="foundations-architecture"></a>

### 架构与训练

- [Bongard: Training Machine Intuition](https://arxiv.org/abs/2609.39111) — 开放 System One 模型通过表征学习和结果反馈训练判断能力。 `方法` · [PDF](https://arxiv.org/pdf/2609.39111v1)
- [OpenJev-RLCD: A Working RLCD Implementation](https://arxiv.org/abs/2609.38850) — 公开 RLCD 风格训练实现，研究适当评分规则与选择性预测。 `方法` · [PDF](https://arxiv.org/pdf/2609.38850v1) · [代码](https://github.com/ZimmyGao/openjev-rlcd)
- [Chinese-Jev: Bringing System One Model to Chinese-Language Tasks](https://arxiv.org/abs/2609.36965) — 研究中文任务的 System One 决策模型，提供多语言对照线索。 `方法` · [PDF](https://arxiv.org/pdf/2609.36965v1)
- [LAVOIR: Teaching a Single-Pass Decision Encoder When and What to Ask with Amortized Value of Information](https://arxiv.org/abs/2609.30706) — 训练模型判断何时值得追问信息，而不只在现有选项中猜测。 `方法` · [PDF](https://arxiv.org/pdf/2609.30706v1)
- [Universal Fractal Natural Language Decision Map: Real-Time Edge Triage Across Heterogeneous Domains](https://arxiv.org/abs/2609.25498) — 提出另类边缘决策实现与 JevBench 比较，作为外围对照。 `方法` · [PDF](https://arxiv.org/pdf/2609.25498v2)
- [this-that-model-1.0: A typed decision model that decides in 30 ms, for a millionth of a cent](https://arxiv.org/abs/2609.23886) — 开放有限候选决策模型，适合作为可训练对照。 `方法` · [PDF](https://arxiv.org/pdf/2609.23886v1)
- [Dyad: Extending Large Language Models with Native Typed Decision-Making](https://arxiv.org/abs/2609.36116) — 为大语言模型加入候选动作编码器，对比冻结骨干与联合强化学习的类型化决策能力。 `评测` · [PDF](https://arxiv.org/pdf/2609.36116v1)
- [OmniMed-Jev: Calibrating LVLM Confidence for Trustworthy Medical Multimodal Decisions via System One](https://arxiv.org/abs/2610.00381) — 以匹配骨干和数据的生成式基线检验多模态候选决策接口，研究校准改善及准确率取舍；接口和训练效应未完全分离。 `评测` · [PDF](https://arxiv.org/pdf/2610.00381v1)
- [Tron-1B: Fast, Calibrated Typed Decisions with a Set-Attention Option Head](https://zenodo.org/records/23066522) — 提出带集合注意力选项头的双向编码器；需区分使用基准训练集的结果与零样本托管服务的比较。 `模型` · [PDF](https://zenodo.org/api/records/23066522/files/tron-1b-paper.pdf/content)
- [ufakzeka-karar: An Open Turkish Typed-Decision Model with Order-Invariant Option Scoring](https://arxiv.org/abs/2610.06744) — 在共享位置独立评分土耳其语选项以消除顺序影响；监督训练优于所测 REINFORCE，温度校准在留出问题类型上反而变差。 `评测` · [PDF](https://arxiv.org/pdf/2610.06744v1)
- [SanSi: A Looped Typed Decision Model for System 1.5 Thinking](https://arxiv.org/abs/2610.07730) — 在重复骨干循环后训练类型化读出；八次循环提升同结构模型准确率，但计算更贵，校准不如三次循环。 `评测` · [PDF](https://arxiv.org/pdf/2610.07730v1)
- [Visual Jev Rewards: Reference-Bound Verification for Multi-Subject Image Generation](https://arxiv.org/abs/2610.09328) — 训练本地 Qwen 验证器联合判断参考身份与图像条件，将二元概率平均值用作图像生成奖励。 `评测` · [PDF](https://arxiv.org/pdf/2610.09328v1)
- [MetaEncoder: Exploring the Limit of Bi-Encoders for Multimodal System One Decision Making with Natural Language Interface](https://arxiv.org/abs/2610.11316) — 以请求到候选的对比学习训练多模态双编码器；将选项加入请求改善闭集判断，同时保留候选嵌入缓存。 `评测` · [PDF](https://arxiv.org/pdf/2610.11316v1)
- [VideoJev: System One Model for Video Understanding and Interaction](https://arxiv.org/abs/2610.18615) — 通过共享决策头和视觉计算复用完成时序定位与视频问答；作者报告推理提速，任务得分相当或提高。 `评测` · [PDF](https://arxiv.org/pdf/2610.18615v1)
- [Proactive Physical AI through Continuous Observation and Timely Intervention](https://arxiv.org/abs/2610.16967) — 提出 Jev 风格时机模型，将干预决策与响应生成分离，并用视频生成监督支持连续物理环境观察。 `评测` · [PDF](https://arxiv.org/pdf/2610.16967v1)
- [Jeva: System One Models from First Principles](https://arxiv.org/abs/2610.18773) — 通过独立选项编码、对称聚合和单独覆盖估计，构建支持排列不变性、空答案与缓存复用的决策架构。 `评测` · [PDF](https://arxiv.org/pdf/2610.18773v1)
- [StartLux-Decision: AutoThink Decision Models with Reinforcement Learning for Calibrated Deliberative Decisions](https://arxiv.org/abs/2610.17309) — 结合单次前向 Instant 模型与置信引导的 AutoThink 推理；校准式审慎决策强化学习缩短推理，同时保持报告的准确率。 `评测` · [PDF](https://arxiv.org/pdf/2610.17309v1)
- [Releasing the Inner Jev: A Simple Recipe for Open Decision Models](https://arxiv.org/abs/2610.17205) — 从指令模型读取选项字母 logits，并用 LoRA 决策头微调改善表现；在 OpenDecisions 与 JevBench 上评估准确率和校准。 `评测` · [PDF](https://arxiv.org/pdf/2610.17205v1)
- [FunDM: Cheap & Label-Free Decision Models from Frozen Language Models](https://arxiv.org/abs/2610.17175) — 无需正确答案标签，将冻结语言模型的概率蒸馏到小型决策头，以更少 Transformer 层保留大部分多选准确率。 `评测` · [PDF](https://arxiv.org/pdf/2610.17175v1)
- [Intern-Decision: Efficient Multimodal Decision Making with Autoregressive Masked Language Modeling](https://arxiv.org/abs/2610.22131) — 在 JSON 骨架中使用掩码决策位实现单次前向多模态选择；报告小模型准确率、时延及小规模校准和委托试验。 `评测` · [PDF](https://arxiv.org/pdf/2610.22131v1)
- [Qwen-Audio-Jev: A Unified Interface for Audio Decisions](https://arxiv.org/abs/2610.21614) — 为音频骨干加入 CHOICE、NOUL 和 SCORE 类型化读出；报告 18 个标注配置的结果及相对生成式骨干约 20 倍的推理加速。 `评测` · [PDF](https://arxiv.org/pdf/2610.21614v1)
- [Verdict: Encode Once, Decide Many](https://arxiv.org/abs/2610.20778) — 以问题无关的共享状态编码回答多个类型化问题并保持选项不变性；提高与软标签的一致性，同时揭示取消问题感知状态编码的准确率—时延代价。 `评测` · [PDF](https://arxiv.org/pdf/2610.20778v1)
- [Chinese Decision: A Family of Language Models for Single-Pass Probabilistic Decision-Making](https://arxiv.org/abs/2610.23170) — 通过候选字母logit与分布目标训练中文单次前向决策模型；完整训练的0.8B模型报告1.07%校准误差，未完成训练的2B结果无法隔离规模效应。 `评测` · [PDF](https://arxiv.org/pdf/2610.23170v1) · [代码](https://github.com/yanqiangmiffy/chinese-decision)
- [TimesJev: Thinking Fast on Time Series with System 1 Sufficiency](https://arxiv.org/abs/2610.26002) — 依据充分性与可实现性目标学习门控时间序列压缩及嵌入对齐，实现单次前向决策；在13个数据集上报告性能提升与延迟降低。 `评测` · [PDF](https://arxiv.org/pdf/2610.26002v2)
- [Narrow Decision Models: A System-1 Architecture for Calibrated, Typed Decisions](https://arxiv.org/abs/2610.25553) — 利用前缀树块注意力及逻辑位置，使组织专用决策对选项顺序不变、问题之间独立；小规模验证测试这些性质与路由表现。 `评测` · [PDF](https://arxiv.org/pdf/2610.25553v1)
- [System X: An LLM Decision Model That Replies from Its Own KV Cache](https://arxiv.org/abs/2610.25456) — 增加文本回复选项，并复用决策KV缓存进行生成；实测延迟下降，但客服任务收益与指令遵循存在取舍，回复偏好也依裁判而变。 `评测` · [PDF](https://arxiv.org/pdf/2610.25456v1)
- [UniJev: Separating Accuracy from Calibration in Trimodal System One Decision Models](https://arxiv.org/abs/2610.25784) — 在文本、图像和视频决策模型中区分监督学习的准确率收益与校准；置信—结果对齐无需强化学习，在2B和9B上降低视觉ECE并保持准确率。 `评测` · [PDF](https://arxiv.org/pdf/2610.25784v1)
- [Our Own Jev: Typed Decisions in One Forward Pass, from an In-House Judge to Open LoRA Models](https://arxiv.org/abs/2610.29052) — 报告内部类型化裁判与开放LoRA决策模型。公开难题结果来自单次种子，开发时已查看评测题；语料版本改变会显著影响小型基准准确率。 `评测` · [PDF](https://arxiv.org/pdf/2610.29052v1)
- [RubriX: A Fast, Fine-Tunable Non-Autoregressive Rubric Judge](https://arxiv.org/abs/2610.34875) — 用独立编码及缓存量表等级嵌入完成非生成式裁判。留出量表准确率提高，长等级描述下延迟近乎不变；在人类标注基准和排序上对Jev的优势并不一致。 `评测` · [PDF](https://arxiv.org/pdf/2610.34875v1)
- [Seeing the Options: Typed Decisions over Visual Candidates with Reusable Option Memory](https://arxiv.org/abs/2610.33702) — 通过可复用选项编码将类型化决策扩展到视觉候选。请求条件化的独立分支保留候选顺序不变性并改善独立编码准确率，缓存降低重复候选推理成本。 `评测` · [PDF](https://arxiv.org/pdf/2610.33702v1)
- [Decision-Native Recommendation with Large Language Models](https://arxiv.org/abs/2610.34124) — 以树形注意力在隔离候选分支间共享用户历史计算，构造直接选择接口，并在序列推荐中检验顺序一致性、置信校准与选择性计算。 `评测` · [PDF](https://arxiv.org/pdf/2610.34124v1)
- [Improving JEV Entailment Reranking with Span Readouts and Selective Adaptation](https://arxiv.org/abs/2610.35654) — 结合选项跨度均值读出与注意力/Gated DeltaNet选择性适配，开展跨请求蕴含重排。作者报告在MC11上改善NeoHorse-1-4B且可训练参数减少逾半；当前摘要未建立向直接决策任务的迁移收益。 `评测` · [PDF](https://arxiv.org/pdf/2610.35654v2)
- [PsyJev: Psychological Analysis via System-1 Judgment](https://arxiv.org/abs/2610.36689) — 以平衡监督、保留监督阶段正确预测及问题组奖励，将RLCD适配到异质的问题条件化判断；通过小模型受控比较检验训练阶段与心理分析任务中的概率质量。 `评测` · [PDF](https://arxiv.org/pdf/2610.36689v1)
- [Audio System One Model: Typed Probabilistic Perception of Emotion in Speech](https://arxiv.org/abs/2610.22401) — 提出ASOM：在冻结语音和文本编码器上训练620万参数读出器，以一次非生成前向计算回答类型化问题。模型按听众投票分布训练，评测新标签集合及跨语料迁移；详细全文审核待完成。 `评测` · [PDF](https://arxiv.org/pdf/2610.22401v1)
- [Flide: Accelerating Decision Inference with Exact State Forking](https://arxiv.org/abs/2610.42148) — 通过注意力及循环Gated DeltaNet层的精确状态分叉，将逻辑决策分支与展平执行分离。作者报告相对vLLM/SGLang最高9.5倍查询加速；精确算术下等价与实际浮点偏差是不同结论。 `评测` · [PDF](https://arxiv.org/pdf/2610.42148v1)
- [Zuse: A Decision Model for European Languages](https://arxiv.org/abs/2611.06238) — 评测商用Zuse适配器在20044条欧洲语言开发样本及32700条多语言样本上的表现。27B报告开发准确率87.5%，汇总ECE 0.016、来源加权0.035，并观察到阈值迁移失败；权重未开放，选型复用限制泛化结论。 `评测` · [PDF](https://arxiv.org/pdf/2611.06238v1) · [代码](https://github.com/binericai/models/tree/main/zuse)
- [Towards Foundation Decision Models: Drex](https://arxiv.org/abs/2611.07854) — 提出四个Drex类型化决策模型，结合监督训练、调整反馈强化学习及选项一致性损失。作者报告Max在Decision Index 0.4.1得67.52，Jev 1.14.0为60.70；模型工件和基准可比性的详细审核待完成。 `评测` · [PDF](https://arxiv.org/pdf/2611.07854v1) · [代码](https://github.com/nace-ai/drex-decision-models)
- [Extending Reasoning in Typed Decision Models via Looping](https://arxiv.org/abs/2611.07736) — RELOAD将中间层阻尼循环与类型化决策模型联合训练，并用控制器按输入选择循环次数。六个0.4B至4B模型上，作者报告准确率与校准改善，尤其在超出训练推理深度的问题上；控制器以约四分之三计算量保留大部分增益。 `评测` · [PDF](https://arxiv.org/pdf/2611.07736v1)
- [Actor, Judge, or Teacher? Understanding Decision Models in Long-Horizon Agents](https://arxiv.org/abs/2611.17167) — 比较决策模型的行动与事后评判能力，再用Jev指导Qwen2.5-1.5B策略学习。摘要报告相对GRPO，ALFWorld成功率由72.8%升至82.9%、WebShop由56.8%升至71.4%，说明行动能力较弱未必意味着教学信号无效。 `评测` · [PDF](https://arxiv.org/pdf/2611.17167v1) · [代码](https://github.com/ZJU-REAL/decision-agents)
- [Small Heads, Strong Decisions: A Controlled Study of Typed-Decision Models](https://arxiv.org/abs/2611.15592) — 在相同Qwen3-0.6B、数据混合与种子下，五种读出域内准确率为81.3–82.0%；53万参数余弦头在域内匹配2,730万参数联合头，但留出来源上仍有差异。6.4对13.6毫秒每行来自H100饱和批处理，其他成本对比还改变了提示组织方式。 `评测` · [PDF](https://arxiv.org/pdf/2611.15592v1)
- [JEV-VAD: Efficient Semantic Endpointing via Task-First Conditioning and Decoder-Prefix Pruning](https://arxiv.org/abs/2611.15362) — 将Qwen3-ASR-0.6B改造为标量语义终点决策模型，采用任务优先条件化、解码器前缀裁剪及匹配的决策头重拟合。摘要报告经SFT及后续RLCD适配后，英语终点监督可产生跨语言迁移。 `评测` · [PDF](https://arxiv.org/pdf/2611.15362v1)
- [UltraBERT-JEV: Encoder models for System One Applications](https://arxiv.org/abs/2611.17867) — UltraBERT-JEV比较每选项一个掩码的编码器方案与同数据训练的LLM-as-Jev解码器。yes减no评分将外部准确率从57.8%提高到59.6%；A100单请求延迟29 ms对68 ms，但峰值显存更高。另用辅助头预测支持句。 `评测` · [PDF](https://arxiv.org/pdf/2611.17867v1)
- [Self Decision Distillation: From Token Prediction to Jev-Like Typed Decision Making](https://arxiv.org/abs/2612.41022) — 以选项分类和辅助推理文本损失训练单次前向决策学生，通过注意力瓶颈耦合两类监督。报告相比仅标签微调具有更高数据效率；服务速度和成本收益取决于具体对比配置。 `方法` · [PDF](https://arxiv.org/pdf/2612.41022v1)
- [Shield-Jev 1.0: A Calibrated Enterprise Risk Decision Model](https://arxiv.org/abs/2612.21442) — 通过适配器进行校准的多任务决策适配，面向企业风险支持多选评分和弃答。在GRC-Decision-Index上报告准确率与ECE改善，并减少缺少正确选项或证据时的强制作答。 `方法 · 基准` · [PDF](https://arxiv.org/pdf/2612.21442v1)
- [SingVL-S1: Unified Multimodal Decision Models with Efficient Shared-Prefix Parallel Inference](https://arxiv.org/abs/2612.47735) — 将Choice、Noul与Score统一到4B/27B多模态决策模型。块双向注意力与隔离的问题分支支持共享前缀推理，并报告文本和视觉评测结果。 `评测` · [PDF](https://arxiv.org/pdf/2612.47735v1)
- [Token-Depth Aggregation: Reading Task Information from the Intermediate Layers of Frozen Language Models](https://arxiv.org/abs/2612.49469) — 以训练的聚合模块读取中间层词元表征。五类任务揭示Jev 1.14在计数、亲属关系和中性情感上的不足；对照条件是任务训练模型与零样本服务。 `评测` · [PDF](https://arxiv.org/pdf/2612.49469v1)
- [Typed Streaming Decisions for Proactive Video Interaction](https://arxiv.org/abs/2612.49003) — 以类型化决策和共享视频缓存，将流式视频识别与响应规则分开。在规划器、负载和GPU预算匹配时，StreamD-Harness相对轮询提高InteractionBench 5.91分。 `评测` · [PDF](https://arxiv.org/pdf/2612.49003v1)
- [TaskJev: Streaming Execution Monitoring for Hierarchical Robotic Agents](https://arxiv.org/abs/2612.50648) — 用有界注意力窗口和循环记忆判断机器人执行中的等待、成功与失败。相同规划器下减少监控调用；实机成功次数从12/90增至19/90，耗时只按成功回合统计。 `评测` · [PDF](https://arxiv.org/pdf/2612.50648v1)
- [Omni-JEV: Text and Dual-Stream Speech Decisions](https://arxiv.org/abs/2611.13777) — 将文本和按角色区分的语音映射为五种交互动作。匹配条件下的高斯与分类RLCD准确率接近，但宏F1及概率误差不同；分类策略在两种模态上均降低Brier误差和NLL。 `评测` · [PDF](https://arxiv.org/pdf/2611.13777v2)

**项目与技术资料**

- [takzen/kanari-decision-bench](https://github.com/takzen/kanari-decision-bench) — Can a small typed-decision model judge a chatbot security audit? Jev vs open models on Polish chatbot answers. `工具 · 评测`
- [agrogov/jev-system-one-study](https://github.com/agrogov/jev-system-one-study) — Black-box study of Jev plus controlled replays of the same ~8,300-request suites against open models Laya and SemIf (Qwen3.5-4B). `工具`
- [alperiox/audio-jevlike](https://github.com/alperiox/audio-jevlike) — Audio-native 'System One' reproduction (Prosodia). `工具`
- [convaiinnovations/laya](https://huggingface.co/convaiinnovations/laya) — 通过非自回归编码器和决策头为类型化问题评分。 `模型`
- [convaiinnovations/laya-multilingual](https://huggingface.co/convaiinnovations/laya-multilingual) — 使用多语言编码器完成跨语言类型化决策。 `模型`
- [convaiinnovations/laya-typed-decisions](https://huggingface.co/convaiinnovations/laya-typed-decisions) — 针对客服、账单、Agent 轨迹与安全事件决策微调 Laya。 `模型`
- [AlexWortega/openjev](https://huggingface.co/AlexWortega/openjev) — 以 Qwen 蕴含评分完成候选排序和类型化决策。 `模型`
- [Contrastive-LM/CLM-v0.1-8B](https://huggingface.co/Contrastive-LM/CLM-v0.1-8B) — 在冻结编码器上训练状态和动作投影头，可缓存候选表示。 `模型`
- [akhilaaa3/Jev-Omni](https://huggingface.co/akhilaaa3/Jev-Omni) — 通过多模态决策分类器对文本、图像、音频和视频问题的候选答案评分。 `模型`
- [SupersonicLabs/Julia-1](https://huggingface.co/SupersonicLabs/Julia-1) — 提供用于选项、布尔判断和有序评分的小型多语言模型。 `模型`
- [interfaze-ai/lev](https://huggingface.co/interfaze-ai/lev) — 通过 Qwen 的 LoRA 适配器实现类型化决策和兼容 Jev 的服务接口。 `模型`
- [cua-ai/cua-s1-forms](https://huggingface.co/cua-ai/cua-s1-forms) — 以小型选项评分器选择表单动作，执行顺序由外部代码控制。 `模型`
- [AgentBull/bongard-mini](https://huggingface.co/AgentBull/bongard-mini) — 基于编码器—解码器结构，在共享上下文上并行评分文本或图像决策。 `模型`
- [flock-io/this-that-model-1.2](https://huggingface.co/flock-io/this-that-model-1.2) — 单次前向完成类型化决策，并评测组合规则与措辞变化。 `模型`
- [autotrust/JEV-9B](https://huggingface.co/autotrust/JEV-9B) — 蒸馏 Jev 教师的类型化决策分布，同时保留独立的生成路径。 `模型`
- [autotrust/JEV-27B](https://huggingface.co/autotrust/JEV-27B) — 扩展教师蒸馏决策模型的规模，分别提供决策与生成路径。 `模型`
- [autotrust/JEV-27B-VL](https://huggingface.co/autotrust/JEV-27B-VL) — 将决策接口扩展到图像条件问题，同时支持文本生成。 `模型`
- [ZefanCai/Open-Jev-2B](https://huggingface.co/ZefanCai/Open-Jev-2B) — 将 Qwen LoRA 适配器与标量决策头结合，对用户提供的候选项评分。 `模型`
- [ZefanCai/Open-Jev-9B](https://huggingface.co/ZefanCai/Open-Jev-9B) — 提供较大规模的适配器与决策头，支持选择、布尔和有序问题。 `模型`
- [ZefanCai/Open-Jev-27B-v1.1](https://huggingface.co/ZefanCai/Open-Jev-27B-v1.1) — 发布训练后的适配器与标量头，并区分分布内和分布外评测。 `模型`
- [Maincode/matilda-jev-v1](https://huggingface.co/Maincode/matilda-jev-v1) — 整合骨干与决策读出层，处理文本、JSON 及可选图像上的类型化问题。 `模型`
- [TokenRhythm/NeoHorse-Jev-4B](https://huggingface.co/TokenRhythm/NeoHorse-Jev-4B) — 仅通过预填充推理，为 Agent 流程提供选择、布尔判断和评分。 `模型`
- [tasksource/tasksource-jev-nano-v0](https://huggingface.co/tasksource/tasksource-jev-nano-v0) — 通过 token 级后交互复用状态表示，对可变候选集合评分。 `模型`
- [HIT-TMG/JevEmbed-Qwen3-Embedding-0.6B](https://huggingface.co/HIT-TMG/JevEmbed-Qwen3-Embedding-0.6B) — 微调嵌入模型，通过配套提示与评分层实现类型化决策。 `模型`
- [chaoliangUNSW/Jev-Style-2B-Decision-v3](https://huggingface.co/chaoliangUNSW/Jev-Style-2B-Decision-v3) — 提供本地决策模型及运行时，支持兼容 System One 的 API。 `模型`
- [tarsur385/djev-distill-v4](https://huggingface.co/tarsur385/djev-distill-v4) — 将较长推理产生的分布蒸馏为 DiffusionGemma 上的单步类型化决策。 `模型`
- [Camellia86/Canopy-Jev-27B](https://huggingface.co/Camellia86/Canopy-Jev-27B) — 发布冻结 Qwen3.8-27B 上的共享前缀、独立分支决策适配器及概率先验；性能数值来自模型卡。 `模型`
- [nickprock/archai-jev-zagreus-0.4b-ita](https://huggingface.co/nickprock/archai-jev-zagreus-0.4b-ita) — 发布以交叉熵和 Brier 损失训练的意大利语 0.4B 决策适配器；模型卡的校准和时延主张尚需独立评估。 `模型`
- [shgao/rsi-jev-v5.0-vl-3b](https://huggingface.co/shgao/rsi-jev-v5.0-vl-3b) — 发布由 20 层 Qwen3.5-4B、选项头和校准参数组成的自包含多模态类型化决策权重。 `模型`
- [BricksDisplay/jevling-e2b-v1](https://huggingface.co/BricksDisplay/jevling-e2b-v1) — 发布 Gemma 系列并行类型化决策权重，温度缩放折入模型；所报告中文点餐评测使用合成派生数据。 `模型`

（另见：[LLM2Jev](https://arxiv.org/abs/2610.02076) · [PACT](https://arxiv.org/abs/2609.35865) · [PixelJev](https://arxiv.org/abs/2609.29283) · [laya-jev-eval](https://github.com/yuvrajrox/laya-jev-eval) · [jev-vs-ml](https://github.com/vianaR25/jev-vs-ml) · [jevlike](https://github.com/mustafasemi-ai/jevlike) · [SecJev](https://arxiv.org/abs/2610.03073) · [Decision Models as Rerankers](https://arxiv.org/abs/2610.32318) · [JEVal and SII-Decision](https://arxiv.org/abs/2610.03935) · [Ru-Jev label wording](https://arxiv.org/abs/2611.08439) · [Learning the value of thinking](https://arxiv.org/abs/2611.16961) · [Adaptive-depth System One decisions](https://arxiv.org/abs/2611.16321) · [Part-based forgery decisions](https://arxiv.org/abs/2611.21604) · [Personal-label learning curves](https://arxiv.org/abs/2611.21393) · [Decision probabilities as measurements](https://arxiv.org/abs/2612.07552) · [Uncertainty-aware typed visual judgments](https://arxiv.org/abs/2612.44859)）

<a id="foundations-interfaces"></a>

### 决策接口

- [LLM2Jev: LLMs Are Already Jev-Style Decision Models -- When and How to Fine-Tune Them](https://arxiv.org/abs/2610.02076) — 保留架构直接读候选概率，比较无需训练与针对性微调。 `评测` · [PDF](https://arxiv.org/pdf/2610.02076v1)
- [Benchmarking System One decision models against trained classifiers and language models for automated decision gates](https://arxiv.org/abs/2610.00346) — 匹配输入比较模型与监督分类器，排名随标签和读出条件变化。 `评测` · [PDF](https://arxiv.org/pdf/2610.00346v1)
- [Koa-action: Fast and Consistent Structured Decision Making with Generative LLMs](https://arxiv.org/abs/2609.36115) — 单 token 动作输出提供低延迟决策的对照路线。 `方法` · [PDF](https://arxiv.org/pdf/2609.36115v1)
- [From Text Decisions to Pixels: An Study of Jev-Style Visual Choice Model](https://arxiv.org/abs/2609.29283) — 视觉候选概率读出与生成式对照，分析格式和准确率收益来源。 `方法` · [PDF](https://arxiv.org/pdf/2609.29283v1)
- [Jev in Practice: A Composable Python Toolkit for TypeSafe’s System One Decision Model](https://zenodo.org/records/22921974) — 组合式工具包包含校准模块与批处理实验，可辅助复现。 `工具` · [PDF](https://zenodo.org/api/records/22921974/files/daf-jev_combined.pdf/content)
- [NumericJev: Jev-like LLM Numerical Decoding with Multiway Decision Trees](https://arxiv.org/abs/2609.28587) — 以多叉决策树逐步缩小数值区间，扩展有限选项接口。 `方法` · [PDF](https://arxiv.org/pdf/2609.28587v1)
- [AnyJev Technical Report](https://arxiv.org/abs/2610.00831) — 从预训练模型读出选项概率，以先验归一化和循环置换修正标签与位置偏差；多次前向带来额外成本。 `评测` · [PDF](https://arxiv.org/pdf/2610.00831v1)
- [System One Models for Wireless Decision-Making:Applications and Performance Evaluation](https://arxiv.org/abs/2610.04345) — 测量天线选择与 RAN 切片的质量／时延权衡：Jev 响应更快，效用收益取决于任务与后续执行成本。 `评测` · [PDF](https://arxiv.org/pdf/2610.04345v1)
- [Jarvis: Coordination Deserves a Brain of Its Own in Agentic Interactive Models](https://arxiv.org/abs/2610.23804) — 以类型化决策和版本检查协调运行中任务，随请求变化复核计划与播报结果；固定前后端模型时，语音任务成功数从278项中的29增至192。 `评测` · [PDF](https://arxiv.org/pdf/2610.23804v1)
- [P(Yes): 15$\times$ Improvements via Test-Time Scaling of Decision Models](https://arxiv.org/abs/2610.25474) — 利用冻结模型的Yes概率搜索候选答案，无需训练即可提高逻辑谜题准确率；标题中的15倍指128题中完全正确数从2增至30。 `评测` · [PDF](https://arxiv.org/pdf/2610.25474v1)
- [SOMA: Continuous Monitoring and Intervention for System Two Reasoning with System One Models](https://arxiv.org/abs/2610.26793) — 以共享决策模型持续监测推理并逐步干预；无需训练，报告推理token最多减少36%，且不可回答问题上的弃答率提高。 `评测` · [PDF](https://arxiv.org/pdf/2610.26793v1)
- [Multimodal Reranking Is a System One Decision](https://arxiv.org/abs/2610.28435) — 将多模态重排视为检索候选上的一次选择；选择读出优于逐候选是非评分，文本决策微调改善文档重排。跨模型比较受规模与代际差异混杂。 `评测` · [PDF](https://arxiv.org/pdf/2610.28435v1) · [代码](https://github.com/Ryenhails/rerank-as-decision)
- [S1CogBench: What System One Decision Models Can and Cannot Do on Cognitive Experiments](https://arxiv.org/abs/2611.00911) — 在24个认知任务上评估五个开放模型及Jev，区分任务条件、评分与已披露适配。研究决策是否响应证据、反馈、记忆需求及未来机会；总体准确性与预测人类行为是不同指标。 `评测` · [PDF](https://arxiv.org/pdf/2611.00911v1)
- [To Jev or Not to Jev: When Can System-1 Decision Models Replace LLM Judges?](https://arxiv.org/abs/2611.00505) — 比较14个决策模型和四种生成式裁判配置，覆盖11个裁判基准、参考答案辅助评判、置信度级联与注入指令。部分模型在已测设置中接近生成式裁判，但注入敏感性差异显著；参考答案生成成本及统计比较待全文核查。 `评测` · [PDF](https://arxiv.org/pdf/2611.00505v1)
- [Probabilistic Relevance Decisions for Semantic Retrieval](https://arxiv.org/abs/2611.08014) — 在SciFact的300个测试查询上比较BGE-M3检索与Jev Noul、OpenAI Predicate重排序。全库候选深度50时nDCG@10分别为0.6413/0.7805/0.7545；增至100的变化不确定，分数并列、缓存延迟及富集候选池影响解释。 `评测` · [PDF](https://arxiv.org/pdf/2611.08014v1)
- [AdaMenu: Query-Adaptive Menus for Decision Models over Large Label Spaces](https://arxiv.org/abs/2611.19005) — AdaMenu从带标签示例检索候选，为单次决策调用生成随查询变化的选项菜单。标签数最高1,016时，比所测束搜索基线高16.6–34.3个百分点；较小集合的输入token比全菜单少3.2–22.9倍，准确率相对全菜单变化为−0.5至+7.2个百分点。 `方法` · [PDF](https://arxiv.org/pdf/2611.19005v1)
- [Marimba: A System One Model for Speech](https://arxiv.org/abs/2611.18330) — Marimba结合冻结Qwen3-ASR特征、转写评分与专用读出实现类型化语音判断。话轮结束AUROC在Smart Turn自身测试集落后（0.930对0.982），ICSI上的差异未获统计支持；PII结果依赖私有转写处理流程。 `方法 · 评测` · [PDF](https://arxiv.org/pdf/2611.18330v1)
- [A Survey on Jev: Prior Research, Adaptation Costs, and Evidence of System One Models](https://evan-py-chen.github.io/jev-survey/) — 梳理类型化决策与路由、零样本分类、标签概率读出的关系。区分增加候选模型、定义新决策和满足部署约束的适配成本，并综合成本、准确率及校准的不同证据。 `综述 · 分析` · [PDF](https://evan-py-chen.github.io/jev-survey/jev-survey.pdf) · [代码](https://github.com/evan-py-chen/jev-survey)

**项目与技术资料**

- [dtduc-git/jevnav](https://github.com/dtduc-git/jevnav) — Browser-automation tool using Jev to pick page elements, with several small measured benchmarks. `工具 · 评测`
- [simonmesmith/jev-arc-agi-v1-experiment](https://github.com/simonmesmith/jev-arc-agi-v1-experiment) — Jev fully solved 4/400 ARC-AGI-1 public eval tasks (1.125% score) via per-cell Choice decisions, at $2.32 total cost. `工具 · 评测`
- [Introducing System One Models & Jev](https://typesafe.ai/blog/introducing-system-one-models-and-jev) — Official launch, RLCD claims, workflow evaluation and stated limitations. `文档`
- [TypeSafe · noul](https://docs.typesafe.ai/primitives/noul.md) — Noul返回是非命题的概率，可附true/false判据，无单独confidence字段。接近0.5表示不确定，而非属性处于中间程度；动作阈值和复核区间需按任务选择。 `文档`
- [PerryLink/llm-jev-laya-bench](https://github.com/PerryLink/llm-jev-laya-bench) — Research paper/artifact: Jev and Laya as judgment layers score 0.225-0.90 on a 77-class battery; both fail tasks needing absence-detection. `工具`
- [evals.typesafe.ai](https://evals.typesafe.ai) — TypeSafe's four-workflow comparison of Jev against frontier models, 61.7% to 76.0% agreement. `文档`
- [TypeSafe · citation_check](https://docs.typesafe.ai/cookbooks/citation_check.md) — Official interface documentation and deployment guidance. `文档`
- [TypeSafe · choice](https://docs.typesafe.ai/primitives/choice.md) — Official interface documentation and deployment guidance. `文档`
- [gdchaochao/lunar-terminal](https://github.com/gdchaochao/lunar-terminal) — Measured 327 randomized Robocode decisions show Jev's action choice near-random (Pearson r=-0.099) while its yes/no judgments score 0.94-0.96 on atomic questions. `工具 · 评测`
- [TypeSafe · fan-out](https://docs.typesafe.ai/patterns/fan-out.md) — Official interface documentation and deployment guidance. `文档`
- [jev-typesafe-system-one-model-benchmark-2026](https://thoughts.jock.pl/p/jev-typesafe-system-one-model-benchmark-2026) — 40 hand-labeled tickets, routing, urgency and anger, against Haiku, Fable, Astra and Gemini Flash. `分析 · 评测`
- [TypeSafe · legal](https://docs.typesafe.ai/legal.md) — Official interface documentation and deployment guidance. `文档`
- [TypeSafe · sdk](https://docs.typesafe.ai/sdk.md) — Official interface documentation and deployment guidance. `文档`
- [TypeSafe · score](https://docs.typesafe.ai/primitives/score.md) — Official interface documentation and deployment guidance. `文档`
- [TypeSafe · system-one](https://docs.typesafe.ai/concepts/system-one.md) — 将System One定义为输出类型化判断的模型，其概率供确定性应用逻辑决策。独立问题使用Choice、Score、Noul或Box；校准描述一组预测的频率关系，不保证每次回答正确。 `文档`
- [TypeSafe · primitives](https://docs.typesafe.ai/primitives.md) — 定义Choice、Score、Noul、Box问题与答案结构，以及共享状态上的并行求值。问题ID用于响应映射，不作为模型输入；强制返回的Choice/Box需要独立的适用性或存在性检查。只有前一答案决定新状态或选项时，才需要后续请求。 `文档`
- [TypeSafe · state](https://docs.typesafe.ai/concepts/state.md) — Official interface documentation and deployment guidance. `文档`
- [TypeSafe · sde_cascade](https://docs.typesafe.ai/cookbooks/sde_cascade.md) — 在1000个NATURAL PLAN日程任务上，用六个Noul规则检查驱动GPT-6 Luna到GPT-6.1 Sol-high的级联。同批数据扫阈值可达98.1%准确率、每千任务1.307美元，对比Sol单独调用1.890美元；前沿采用扩展答案键，不是留出策略保证。 修订教程默认使用已发布缓存答案，并将模型名称纳入调用缓存输入。 生成器缓存现纳入完整模型及推理强度配置，缓存重放可在没有API密钥时初始化。 已发布答案可免密钥重放；新增Colab与Python入口明确区分缓存重放和修改后的在线请求。 重放工件现固定到pub-20261213-b20456，使用cooksafe 0.4及结构化缓存输入。 `文档` · [代码](https://github.com/typesafe-ai/typesafe-public-examples/blob/pub-20261213-b20456/cookbooks/sde_cascade/cascade_cookbook.py)
- [TypeSafe · models](https://docs.typesafe.ai/models.md) — 说明Jev 1.16、24个月LTSafe支持、区域处理及显式开启的262k上下文。12月30日jev-preview指向1.16，jev-latest指向1.14；图片与Box需逐请求发送TypeSafe-Danger-Zone-Images请求头，仍属实验功能。 `文档`
- [TypeSafe · System One API](https://docs.typesafe.ai/api/system-one.md) — 说明类型化请求与响应，新增HTTP 400应用校验错误结构。错误位置可为空，被拒输入以字符串预览返回，消息和上下文可被截短。 model可放在URL查询参数或请求体中；两处同时提供时值必须完全一致。 `文档`
- [TypeSafe · Best practices](https://docs.typesafe.ai/best-practices.md) — 将实践整理为狭窄判断、任务分解和结构化状态。确定性规则由代码处理，独立模型判断通过显式、与风险相匹配的阈值组合。 `文档`
- [TypeSafe · introduction](https://docs.typesafe.ai/introduction.md) — Official interface documentation and deployment guidance. `文档`
- [Jev: For the builders AND dreamers](https://typesafe.ai/blog/jev-1-14) — 发布 Jev 1.14 预览及实验性图像输入、Box 定位和扩展上下文；厂商测量不构成独立可靠性证据。 `文档`
- [Images in System One requests](https://docs.typesafe.ai/images.md) — 说明 Jev 1.13 和 1.14 的实验性图像输入；每边须为280–1568像素，并受PNG/JPEG格式及请求大小限制。 `文档`
- [Box questions](https://docs.typesafe.ai/primitives/box.md) — 说明使用jev-latest的实验性单框定位；目标缺失仍返回坐标，因此需额外存在性判断与任务内置信验证。 `文档`
- [TypeSafe · Model changelog](https://docs.typesafe.ai/changelog.md) — 2026年12月16日的Jev 1.16发行说明宣称改善指令层级、数值核验、长上下文跟踪及视觉定位。1.13与1.14继续提供；版本间概率可能变化，需要迁移评估。 `文档`
- [TypeSafe · Noul screen](https://docs.typesafe.ai/patterns/noul-screen.md) — 以小状态上的低成本Noul筛选是否需要更昂贵的评估，显式区分是、否与不确定路径。若问题共享同一状态，文档建议在一次调用中并行询问；示例0.3/0.7边界需要任务数据验证。 `文档`
- [TypeSafe · Companion Noul](https://docs.typesafe.ai/patterns/companion-noul.md) — 增加Noul判断给定Choice选项是否有任何一个适用，再据此控制所选选项及其概率的使用。它揭示最高概率仍很高的无依据强制选择；集成示例未提供范围外检测性能保证。 `文档`
- [TypeSafe · Routing by probability](https://docs.typesafe.ai/patterns/probability-routing.md) — 对所选选项的概率设置不同动作的阈值。高风险意图进入独立确认步骤：较高意图概率不代表用户已授权，示例阈值也不是实测错误率上界。 `文档`
- [TypeSafe · Typed function dispatch](https://docs.typesafe.ai/cookbooks/function_calling.md) — 将Literal、Literal列表及布尔参数映射为Choice/Noul问题，把函数选择与全部候选参数批量询问。可选参数存在性检查保留默认值；汇总置信度取各部分最小值，不是整次调用正确的已校准概率。 `文档`
- [TypeSafe · Date extraction with code-side resolution](https://docs.typesafe.ai/cookbooks/date_extraction_cookbook.md) — 以七个并行Choice问题读取日期组成，再由确定性代码处理日历规则，并标记缺失或低置信答案。各部分最小置信度用于复核路由，不代表完整日期正确的已校准概率。 `文档`
- [TypeSafe · Pre-parsed value selection](https://docs.typesafe.ai/cookbooks/pre_parsed_value_extraction_cookbook.md) — 正则先提出候选片段，Choice选择所需邮箱、电话或金额，再由代码复制并规范化字符串。受约束复制避免编造片段；候选召回、语义选择和地区格式解析仍是独立误差来源。 `文档`
- [TypeSafe · Parallel questions](https://docs.typesafe.ai/cookbooks/parallel_questions.md) — 在同一GDPR文档上重复五次，比较13个问题合并调用与逐一串行调用。演示成本降低12.2倍，耗时0.24对2.81秒，答案均值最多相差0.004；单文档示例不证明普遍不变性，也不代表相对并发调用具有同等延迟收益。 修订教程默认使用已发布缓存答案，并将模型名称纳入调用缓存输入。 缓存重放现可在没有API密钥时初始化。 `文档`
- [TypeSafe · Infinite cardinality choice](https://docs.typesafe.ai/cookbooks/infinite_cardinality_choice.md) — 在5,000部电影上组合短剧情Noul筛选、长剧情重排与20选项Choice。100个请求的展示top-1为78%，对比嵌入候选加Choice的33%；候选召回分别88%与35%。样本中置信度≥0.8的48个答案全部正确，但不能据此建立普遍概率校准。 `文档 · 评测`

（另见：[calfram-bench](https://github.com/lorenzofamiglini/calfram-bench) · [Traffic Classification](https://arxiv.org/abs/2610.00376) · [Ordinal Bias](https://arxiv.org/abs/2609.38827) · [jev-dice](https://github.com/pobooo/jev-dice) · [JET](https://arxiv.org/abs/2609.33874) · [zh-decision-bench](https://github.com/CodyQin/zh-decision-bench) · [jevbench](https://github.com/GautamTalksDev/jevbench) · [Early Evidence Audit](https://arxiv.org/abs/2609.32160) · [JevOut](https://github.com/xzx34/JevOut) · [jev-field-report](https://github.com/manankumarthakkar/jev-field-report) · [jev-escalation-gate](https://github.com/manankumarthakkar/jev-escalation-gate) · [Jev in the Wild](https://arxiv.org/abs/2609.30216) · [Private Edge](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7500140) · [Jev-Persian-Benchmark](https://github.com/ArmanJR/Jev-Persian-Benchmark) · [Visual Jev](https://arxiv.org/abs/2609.25845) · [typesafe-ai-jev-example](https://github.com/ItBayMax/typesafe-ai-jev-example) · [jevshield](https://github.com/lgy1027/jevshield) · [this-that-model](https://arxiv.org/abs/2609.23886) · [jev-as-a-judge](https://github.com/danielgshea/jev-as-a-judge) · [jev-guard](https://github.com/leepokai/jev-guard) · [can-you-trust-jev-confidence](https://anth.us/blog/can-you-trust-jev-confidence) · [typesafe-jev-pre-registered-test](https://primeline.cc/blog/typesafe-jev-pre-registered-test) · [jev-arena](https://github.com/meetr1912/jev-arena) · [jev-noul-vs-choice](https://github.com/TakumiNoguchi2004/jev-noul-vs-choice) · [jev-deterministic-benchmark](https://github.com/etsabary/jev-deterministic-benchmark) · [jev-playground](https://github.com/kobashi/jev-playground) · [jev-audit](https://github.com/phuthuycoding/jev-audit) · [browser-jev](https://github.com/DowLucas/browser-jev) · [jev-synthetic-survey](https://github.com/jjd-lab/jev-synthetic-survey) · [jev-heart-risk-bench](https://github.com/rubinagentagi-tech/jev-heart-risk-bench) · [jev-behavior-study](https://github.com/RINNECODER/jev-behavior-study) · [jev-calibrate](https://github.com/smkrv/jev-calibrate) · [structured-decision-bench](https://github.com/zhengbangbo/structured-decision-bench) · [opencode-jev-compaction](https://github.com/JLegends/opencode-jev-compaction) · [jevfuzz](https://github.com/yottayoshida/jevfuzz) · [Jev-Calibration](https://github.com/AnthusAI/Jev-Calibration) · [jev-skills](https://github.com/WanLanglin/jev-skills) · [jev-probability-experiment](https://github.com/simonmesmith/jev-probability-experiment) · [jev-biomedical-evidence-screening](https://github.com/cx295410-dot/jev-biomedical-evidence-screening) · [Dyad](https://arxiv.org/abs/2609.36116) · [Calibration composition](https://zenodo.org/records/23064668) · [GraphDecide](https://arxiv.org/abs/2610.06354) · [HVAC reasoning and shift](https://arxiv.org/abs/2610.09937) · [MetaEncoder](https://arxiv.org/abs/2610.11316) · [JevKT cold-start evaluation](https://arxiv.org/abs/2610.11135) · [Good Judgment, Bad Advice](https://arxiv.org/abs/2610.24649) · [Truncated reasoning reader](https://arxiv.org/abs/2610.25768) · [Jev-GAD](https://arxiv.org/abs/2610.30777) · [The Company a Question Keeps](https://arxiv.org/abs/2610.14631) · [Audio System One Model](https://arxiv.org/abs/2610.22401) · [Flide](https://arxiv.org/abs/2610.42148) · [Few-Shot Defect Decision Calibration](https://arxiv.org/abs/2610.41199) · [XDecideBench](https://arxiv.org/abs/2611.01370) · [Structured Clinical Memory for Jev](https://arxiv.org/abs/2611.04101) · [Judgments and decisions](https://typesafe.ai/blog/dont-call-it-a-decision-model) · [Option-label bias](https://arxiv.org/abs/2610.02586)）

<a id="foundations-inference"></a>

### 推理与效率

- [JET: Justification Evaluation in Transformer](https://arxiv.org/abs/2609.33874) — 直接比较候选似然并复用计算，研究本地决策推理。 `方法` · [PDF](https://arxiv.org/pdf/2609.33874v2)
- [Harness Tokenomics: A Router for the Enterprise Agentic Control Plane](https://arxiv.org/abs/2609.28919) — 研究代理路由与缓存的整体费用，而非只看单次 API 单价。 `分析` · [PDF](https://arxiv.org/pdf/2609.28919v2)
- [Visual Jev: Accurate and Efficient Decisions from Shared Visual Context](https://arxiv.org/abs/2609.25845) — 共享视觉前缀提高批量效率，专用决策头未显示稳定准确率优势。 `评测` · [PDF](https://arxiv.org/pdf/2609.25845v1)
- [Agent in a Bottle: Can LLM Agents Turn Their Capabilities Into Cheap, Scalable Artifacts?](https://arxiv.org/abs/2610.08775) — 评测 Agent 为大规模任务构建可复用产物的能力；多数运行损失零样本质量，部分产物以较低预估 API 费用接近 Jev。 `评测` · [PDF](https://arxiv.org/pdf/2610.08775v1) · [代码](https://github.com/aktsonthalia/bottled)
- [Readout Stability in Prefill-Only Decision Models:Zero-Label Prediction and Inference-Time Compute Allocation](https://arxiv.org/abs/2610.07716) — 测试候选菜单变化后的首轮缓存排序，并比较重复询问与模型级联；排序稳定支持计算复用，本身不能识别无标签准确率。 `评测` · [PDF](https://arxiv.org/pdf/2610.07716v1) · [代码](https://github.com/rlisml/jev-cascade)
- [System Switch: When Should a Fast Decision Model Stop and Think?](https://arxiv.org/abs/2610.09683) — 测试快速决策模型按置信度转交慢速视觉推理器；离线收益未转化为 Doom 关卡通关。 `评测` · [PDF](https://arxiv.org/pdf/2610.09683v1)
- [From Probabilities to Decisions: Search and Multi-Teacher Distillation with Jev](https://arxiv.org/abs/2610.09188) — 将 Jev 与 Qwen 成对概率蒸馏到小型评估器；匹配预算的国际象棋收益可重复，检索收益仍不确定。 `评测` · [PDF](https://arxiv.org/pdf/2610.09188v1)
- [FastJEV: Understanding Redundancy for Compact JEV Inference](https://arxiv.org/abs/2610.11379) — 为 OmniJev 结合上下文状态复用、候选前缀共享及层剪枝；计算结构更紧凑不保证实测时延下降。 `评测` · [PDF](https://arxiv.org/pdf/2610.11379v1)
- [JevForest: Path Voting for Budgeted Feature Acquisition](https://arxiv.org/abs/2610.10615) — 通过树路径投票在特征预算内选择语义问题；试验中较少的顺序问题比批量提问更贵。 `评测` · [PDF](https://arxiv.org/pdf/2610.10615v1)
- [Selective Reasoning for Typed Decision Models: When to Start, Read, and Stop](https://arxiv.org/abs/2610.19644) — 结合候选读出器与推理启动、读取及停止策略；用匹配前缀对照测量准确率、生成工作量和流水线时间。 `评测` · [PDF](https://arxiv.org/pdf/2610.19644v1)
- [Jev-LiteMAS: Separating Decisions from Generation in Multi-Agent Workflows](https://arxiv.org/abs/2610.21411) — 将专家路由和产物筛查与生成式执行、反馈分开；报告相对 LAS 减少 12.7–54.6% 生成令牌，准确率差距控制在 1.34 个百分点内。 `评测` · [PDF](https://arxiv.org/pdf/2610.21411v1)
- [DFIP: Decision-Focused Inference Path for System One Models](https://arxiv.org/abs/2610.36804) — 审计四个开放决策模型的CUDA重放、候选投影和长度感知批处理。固定负载加速可能在动态到达下消失或反转；标签保持不变不等于置信门控保持不变。 `评测` · [PDF](https://arxiv.org/pdf/2610.36804v1) · [代码](https://github.com/superagent-ai/dfip)
- [Reproducible LoRA Inference Through Deterministic Split-K Reduction](https://arxiv.org/abs/2611.10334) — 确定性Split-K消除了所测固定配置内的LoRA变化。Qwen3毒性决策中，原子实现概率在81.47%的比较中变化，但决策仅翻转7/9,000次；确定性实现的跨批次生成仍有39.06%的比较不同。内核可重复性不能推出批次不变性或托管Jev的可靠性。 `评测` · [PDF](https://arxiv.org/pdf/2611.10334v1)
- [The Value of Thinking: Learning When to Reason in Hybrid Decision Models](https://arxiv.org/abs/2611.16961) — HDM以预测效用增益和请求级计算价格，在同一冻结骨干的零token决策与完整推理之间选择。摘要报告JevBench准确率0.857，对比Jev的0.851且中位延迟更低；MiniWoB节省token伴随任务奖励折损。 `评测` · [PDF](https://arxiv.org/pdf/2611.16961v1)
- [From Large Language Models to Efficient System One Models via Adaptive Computation](https://arxiv.org/abs/2611.16321) — NESTONE通过共享末层、共享决策头和自蒸馏，联合训练Qwen3.5-4B完整决策模型及前缀子模型，再以轻量退出门按输入分配深度。摘要报告七个决策基准上更好的准确率与计算量权衡。 `评测` · [PDF](https://arxiv.org/pdf/2611.16321v1)
- [Decision Models in Web Crawling: A Case Study on Low-Resource Languages](https://arxiv.org/abs/2612.43458) — 在GlotCrawl-60中，Jev与Decider主要改善缺少廉价语言线索的链接排序；相对自适应低成本评分器的抓取收益主要形成于回放早期。 `评测` · [PDF](https://arxiv.org/pdf/2612.43458v1) · [代码](https://github.com/AAIRE-Agents-AI-and-Retrieval/s1models-lrl-crawling)

**项目与技术资料**

- [stillmarcus24/jev-verify](https://github.com/stillmarcus24/jev-verify) — Checks published Jev outputs against the L0/L1/L2 identities without live calls, structure-aware (multi-label and batch outputs excluded). `工具`
- [haricharan12/jev-voice-bridge](https://github.com/haricharan12/jev-voice-bridge) — Voice instructed recon tool using jev for real time little latency work. `工具`
- [xxlya/evaljev](https://github.com/xxlya/evaljev) — Runtime-assurance library for Jev decision workflows. `工具`
- [rlisml/jev-cascade](https://github.com/rlisml/jev-cascade) — 提供开放预填充决策模型的候选菜单干预、缓存排序分析和置信度级联；成本按前向计算单位建模。 `工具 · 评测`

（另见：[JevSpawn](https://arxiv.org/abs/2610.00437) · [Decision Gates](https://arxiv.org/abs/2610.00346) · [Koa-action](https://arxiv.org/abs/2609.36115) · [NavJev](https://arxiv.org/abs/2609.34969) · [system-one-benchmark](https://github.com/yanng981/system-one-benchmark) · [Jev-Mobile](https://arxiv.org/abs/2609.30186) · [jev-langgraph-router](https://github.com/Sahil-coder-30/jev-langgraph-router) · [jev-router](https://github.com/Akashdb5/jev-router) · [Fractal Decision Map](https://arxiv.org/abs/2609.25498) · [jev-policy-engine](https://github.com/BhavinM/jev-policy-engine) · [jev-evaluation](https://github.com/willkelly/jev-evaluation) · [6G Orchestration](https://arxiv.org/abs/2609.23136) · [Edge Orchestration](https://arxiv.org/abs/2609.22753) · [jev-arc-agi-v1-experiment](https://github.com/simonmesmith/jev-arc-agi-v1-experiment) · [jev-as-a-judge](https://github.com/danielgshea/jev-as-a-judge) · [jev-eval](https://github.com/finnhll/jev-eval) · [jev-orderby-bench](https://github.com/yodablocks/jev-orderby-bench) · [sys1bench](https://github.com/rssr25/sys1bench) · [DddGgXuoLlL](https://www.threads.com/@ebrain.lab/post/DddGgXuoLlL) · [jev-transaction-guard](https://github.com/finrod21/jev-transaction-guard) · [jev-synthetic-survey](https://github.com/jjd-lab/jev-synthetic-survey) · [jev-korean-benchmark](https://github.com/mahlernim/jev-korean-benchmark) · [jev-calibration-audit](https://github.com/jujumilk3/jev-calibration-audit) · [jev-acento](https://github.com/marcosmartinez/jev-acento) · [pi-heed](https://github.com/nyarlathoteppppp/pi-heed) · [jev-skills](https://github.com/WanLanglin/jev-skills) · [Seven political-science replications](https://arxiv.org/abs/2610.06625) · [Semantic engines in control loops](https://arxiv.org/abs/2610.06425) · [Wireless typed decisions](https://arxiv.org/abs/2610.04345) · [S1-MAS](https://arxiv.org/abs/2610.08155) · [SanSi](https://arxiv.org/abs/2610.07730) · [JevBench by Benchmark Heaven](https://github.com/fstandhartinger/jevbench) · [Scan or Index?](https://arxiv.org/abs/2610.28957) · [RubriX](https://arxiv.org/abs/2610.34875) · [Iris](https://arxiv.org/abs/2610.33702) · [Learning to Formalize](https://arxiv.org/abs/2610.36595) · [GEO Citation Ranker](https://arxiv.org/abs/2610.38090) · [ReListen](https://arxiv.org/abs/2611.04480) · [Drex decision models](https://arxiv.org/abs/2611.07854) · [RELOAD looping](https://arxiv.org/abs/2611.07736) · [Controlled typed-decision readouts](https://arxiv.org/abs/2611.15592) · [JEV-VAD semantic endpointing](https://arxiv.org/abs/2611.15362) · [Encoder decision scoring recipes](https://arxiv.org/abs/2611.17867) · [Self Decision Distillation](https://arxiv.org/abs/2612.41022) · [Jevidence](https://arxiv.org/abs/2611.36493) · [System One Playground](https://github.com/jeffclimbsbikes/system-one-playground) · [Reranking labels and prompt sensitivity](https://arxiv.org/abs/2612.45640) · [Answer replacement: corrections and harms](https://arxiv.org/abs/2612.48651) · [Multimodal decisions and shared-prefix inference](https://arxiv.org/abs/2612.47735) · [Marginal-gain reranking for research agents](https://arxiv.org/abs/2612.49492) · [Shared-cache streaming decision models](https://arxiv.org/abs/2612.49003) · [Candidate selection in judged multi-hop retrieval](https://zenodo.org/records/25817387) · [Evidence completeness in modular memory access](https://arxiv.org/abs/2612.51072)）

<a id="foundations-frameworks"></a>

### 决策框架

- [JevSpawn: Adaptive Agentic Inference through Compositional Action Spaces](https://arxiv.org/abs/2610.00437) — 研究自然语言任务到有限动作空间的动态构造与恢复。 `系统` · [PDF](https://arxiv.org/pdf/2610.00437v1)
- [Mnemon: Raw Records, Fast Judgments, Slow Thoughts](https://arxiv.org/abs/2609.36059) — 用原始记录、快速判断和慢速推理分层组织代理记忆。 `系统` · [PDF](https://arxiv.org/pdf/2609.36059v1)
- [NavJev: Efficient Vision-Language Navigation via Action-Centric Visual Compression and Discriminative Action-Semantic Memory](https://arxiv.org/abs/2609.34969) — 通过动作中心表示与判别记忆研究高效视觉导航决策。 `系统` · [PDF](https://arxiv.org/pdf/2609.34969v1)
- [When Does Selection Replace Extraction? A Pre-Registered Test of Agent Memory with a Typed Decision Model](https://arxiv.org/abs/2609.34227) — 预注册记忆研究发现小上下文下筛选有效，但可能降低正确拒答。 `评测` · [PDF](https://arxiv.org/pdf/2609.34227v1)
- [Type-Safe Decision Frameworks for Agentic 5G Control: A Theory-Driven Testbed Characterization of Where They Can Be Applied](https://arxiv.org/abs/2609.33689) — 在控制回路中检验时限、选项合法性和升级可行性。 `系统` · [PDF](https://arxiv.org/pdf/2609.33689v1)
- [You Only Edit Once: Incentivizing In-Context Capability of LLMs via Local Demonstration Refinement](https://arxiv.org/abs/2609.33609) — 以决策模型辅助局部示例改写，提高上下文学习能力。 `系统` · [PDF](https://arxiv.org/pdf/2609.33609v1)
- [JevSoup: System-One Routing for Training-Free LoRA Composition](https://arxiv.org/abs/2609.30922) — 用 Jev 选择 LoRA 专家并进行无需训练的组合。 `系统` · [PDF](https://arxiv.org/pdf/2609.30922v1) · [代码](https://github.com/Leowang980/JevSoup.)
- [Jev in the Wild: A Data-Driven Analysis of the Jev Model's Functionality, Applications and Ecosystem](https://arxiv.org/abs/2609.30216) — 分析公开项目中 Jev 的接口用途、集成方式与采用情况。 `综述` · [PDF](https://arxiv.org/pdf/2609.30216v1)
- [Jev-Mobile: Jev as an Executor for Mobile GUI Agents](https://arxiv.org/abs/2609.30186) — 低频规划与高频有限动作执行分离，降低代理调用成本。 `系统` · [PDF](https://arxiv.org/pdf/2609.30186v1)
- [REFLEX with Jev for Efficient Selective Control in LLM Agents](https://arxiv.org/abs/2609.26532) — 低置信升级能减少强模型调用；授权边界和近似合法选项影响可靠性。 `系统` · [PDF](https://arxiv.org/pdf/2609.26532v1)
- [Jev-Mem: System-One-Controlled Agentic Memory for Efficient AI Agents](https://arxiv.org/abs/2609.23986) — 用 System One 控制记忆操作，研究代理记忆效率。 `系统` · [PDF](https://arxiv.org/pdf/2609.23986v1)
- [Fast Intent-Driven Service Orchestration with Jev for 6G Edge Networks](https://arxiv.org/abs/2609.23136) — 将决策等待纳入端到端时限，研究有限字段服务编排。 `系统` · [PDF](https://arxiv.org/pdf/2609.23136v1)
- [Replacing Large Language Models with Jev Decision Models for Low-Latency Edge Service Orchestration](https://arxiv.org/abs/2609.22753) — 新请求的有界合同解释受益于低延迟，宽合同限制替代范围。 `系统` · [PDF](https://arxiv.org/pdf/2609.22753v2)
- [SoK: Semantic Decision Engines in Network Control Loops](https://arxiv.org/abs/2610.06425) — 审计 139 个网络控制论文族，区分决策时延与服务完成验证；排队和候选覆盖检查会改变系统准入结论。 `综述` · [PDF](https://arxiv.org/pdf/2610.06425v1) · [代码](https://github.com/OniReimu/SoK-JEV)
- [Token-Efficient Multi-Agent Collaboration via System One-Guided Computational Division of Labor](https://arxiv.org/abs/2610.08155) — 以 Laya 控制器、小型证据阅读器和有限任务菜单协调 LLM 工作单元；七个基准上报告更少 GPT token 与较低端到端时延。 `评测` · [PDF](https://arxiv.org/pdf/2610.08155v1)
- [When Plans Change Answers: Formalizing Cost-Accuracy Optimization for Semantic Queries](https://arxiv.org/abs/2610.08089) — 形式化按贡献加权的语义查询质量；v2 新增基于置信度的跳过规则，在保证预测输出目标后不再为剩余元组评分。 `评测` · [PDF](https://arxiv.org/pdf/2610.08089v2)
- [Can Jev be Your Q or Policy in Reinforcement Learning?](https://arxiv.org/abs/2610.11692) — 将冻结 Jev 用作策略参照、探索判断及回放评分器；收益取决于学习角色与提供的信息。 `评测` · [PDF](https://arxiv.org/pdf/2610.11692v1)
- [Jev-DLC: Decision-Level Continual Learning from Typed Feedback](https://arxiv.org/abs/2610.31521) — 在冻结评分器之上，以有界动作与偏好关系通道保存类型化纠正，不增加评分调用或运行时反向传播。时序基准只计入对后续决策的影响；报告收益取决于已有反馈深度。 `评测` · [PDF](https://arxiv.org/pdf/2610.31521v1)
- [The Hitchhiker's Guide to System 1 Models: Fast Decision-Making Beyond LLMS](https://arxiv.org/abs/2610.33775) — 综述五类System 1模型及其训练部署取舍、校准和快慢级联，以分类体系与生态概览整理既有证据，未建立新的受控比较。 `综述` · [PDF](https://arxiv.org/pdf/2610.33775v2)
- [Learning to Formalize: Bridging Open-Ended Workloads and Fast Decision Models](https://arxiv.org/abs/2610.36595) — 用离线教师候选训练形式化器，再由冻结决策模型选择有效动作。官方Jev与特权状态本地模型的两组CALVIN研究显示候选构造影响显著，两组成功率不能作为同场直接比较。 `评测` · [PDF](https://arxiv.org/pdf/2610.36595v1)
- [Predict the Reward, Not the World: World Reward Models for ML Agents](https://arxiv.org/abs/2610.38439) — 从执行结果学习直接选择程序对，无需预测执行轨迹。ForeCritic适配开放9B类型化决策模型；留出程序对及Agent实验报告更好的选择与更短运行时间，结论依赖所测任务和搜索协议。 `评测` · [PDF](https://arxiv.org/pdf/2610.38439v1)
- [Radiology Guideline-derived Decision Graph for Efficient Clinical Decision Support](https://arxiv.org/abs/2610.40327) — 将三份放射学指南编译为可执行图，由Jev 1.13.0判断局部条件、确定性遍历执行规则。作者在347个整理后的文本病例上报告90.8%准确率，直接Jev为57.3%；在线成本未计图构建。 `评测` · [PDF](https://arxiv.org/pdf/2610.40327v1)
- [SAG2: Embedding-Free Multi-Hop Retrieval with BM25 and JEV](https://arxiv.org/abs/2610.22588) — 结合SQLite/BM25检索、托管Jev证据评分与两轮自适应词法扩展。在1000题MuSiQue子集上R@10为86.62%，近似匹配段落判断次数的单轮对照为69.82%；实验测量证据检索，令牌成本不同，未测答案质量或在线延迟。 `评测` · [PDF](https://arxiv.org/pdf/2610.22588v1) · [代码](https://github.com/Zleap-AI/SAG-Benchmark)
- [Can Jev Improve Demonstration Retrieval for In-Context Learning?](https://arxiv.org/abs/2611.00737) — 利用Jev概率效用判断选择上下文示例，再将判断蒸馏到轻量MLP以减少候选评分开销。数据集、教师推理成本及留出迁移效果待全文核查。 `评测` · [PDF](https://arxiv.org/pdf/2611.00737v1)
- [ReListen: Training-Free Evidence Localization in Hour-Long Audio with Frozen Audio Language Models](https://arxiv.org/abs/2611.04480) — 使用冻结音频语言模型进行Jev式概率扫描，对20秒窗口排序，并从排名最高的一分钟音频回答。作者报告证据覆盖与音频处理效率改善；这是决策扫描框架，并非TypeSafe Jev本身的发布或评测。 `评测` · [PDF](https://arxiv.org/pdf/2611.04480v1)
- [AS1Bench: Evaluating System-One Decisions Across the Agent Lifecycle](https://arxiv.org/abs/2612.22634) — 以八个领域、80项任务的15,696条智能体生命周期样本评估18个决策模型。原生轨迹完成验证和失败定位仍困难；样本质量控制依赖前沿语言模型的一致性核验。 `基准 · 评测` · [PDF](https://arxiv.org/pdf/2612.22634v1)

**项目与技术资料**

- [Sahil-coder-30/jev-langgraph-router](https://github.com/Sahil-coder-30/jev-langgraph-router) — ⚡ Autonomous Multi-Model Routing Engine powered by TypeSafe Jev System One (<250ms, 97.4% cost savings), LangGraph State Machine, Dual-Tier In-Path Security Firewall, and real-time Mistral Large & Google Gemini execution. `工具`
- [Akashdb5/jev-router](https://github.com/Akashdb5/jev-router) — Jev-powered security screening and cost-aware routing for OpenAI, Anthropic, and OpenRouter LLMs. `工具`
- [somoore/interlock](https://github.com/somoore/interlock) — The kernel the LLM is not allowed to talk to. Capability kernel for untrusted agents — canaries, closed action space, Jev as the sensor. `工具`
- [m0rphtail/triagedy](https://github.com/m0rphtail/triagedy) — Alert triage as a UNIX filter: JSONL security alerts in, typed decisions out. Runs on TypeSafe Jev or a local model; policy routing stays in code. `工具`
- [Don’t Call It a Decision Model](https://typesafe.ai/blog/dont-call-it-a-decision-model) — 解释由Jev返回原子判断、代码结合确定性规则决定动作的架构。客服示例区分模型信号、业务事实与决策轨迹；文章讨论可观察性与可扩展性，未提供受控性能评测。 `文档`
- [TypeSafe · Hierarchical Choice search](https://docs.typesafe.ai/cookbooks/hierarchical_classification.md) — 在层级节点使用Choice概率，以边概率几何均值排序并行束搜索。三个标注示例中束宽3找到全部预期叶节点，贪心找到两个；路径分数是排序启发式，不是已校准的叶节点概率。 `文档`
- [TypeSafe · Noul reranking walkthrough](https://docs.typesafe.ai/cookbooks/rerank_typesafe.md) — 以Noul重排40个CLERC查询各自的30个BM25候选。修订后展示top-1准确率5%→30%、top-10为38%→65%；选定查询的候选列表均包含正确段落，故小规模示例不评测检索漏召或概率校准。 修订教程默认使用已发布缓存答案，并将模型名称纳入调用缓存输入。 `文档`
- [TypeSafe · Autoresearch question features](https://docs.typesafe.ai/cookbooks/autoresearch_feature_discovery.md) — LLM为CatBoost提出Jev问题特征，2000条礼貌性标注请求分为800条提案可读、400条选择检查及800条留出。五步将16个问题增至20个，留出RMSE从0.471降至0.456（逐行bootstrap差值区间−0.026至−0.003）；这是一轮搜索，不涵盖搜索运行间变异。 修订教程默认使用已发布缓存答案，并将模型名称纳入调用缓存输入。 `文档`

（另见：[typesafe-quilts](https://github.com/SuperInstance/typesafe-quilts) · [system1-system2](https://github.com/Iskandeur/system1-system2) · [jevshield](https://github.com/lgy1027/jevshield) · [jev-evaluation](https://github.com/willkelly/jev-evaluation) · [jev-typesafe-system-one-model-benchmark-2026](https://thoughts.jock.pl/p/jev-typesafe-system-one-model-benchmark-2026) · [jevaluate](https://github.com/ElshinQ/jevaluate) · [jev-certify](https://github.com/nikkoxgonzales/jev-certify) · [jev-vs-sovereign-benchmark](https://github.com/azterizm/jev-vs-sovereign-benchmark) · [Utility-based memory ranking](https://arxiv.org/abs/2611.21478) · [Typed classifier replacement benchmark](https://arxiv.org/abs/2611.20191) · [JASCO adaptive judging](https://arxiv.org/abs/2612.06384)）

</details>

<a id="trustworthiness"></a>

<details open>
<summary><strong>可信性</strong></summary>

<a id="trustworthiness-security"></a>

### 安全防护

- [JevAdvBench: A Benchmark and Black-Box Attacks for Reinforcement Learning for Calibrated Decisions Models](https://arxiv.org/abs/2609.31142) — 修订基准包含862个具有审核答案的问题及5,586个保持答案的变体，对初始正确决策进行评估并设重复请求噪声基线。摘要报告置信度过滤后仍有明显决策错误；有效输出格式和高置信度不能建立执行安全性。 `评测 · 基准` · [PDF](https://arxiv.org/pdf/2609.31142v2)
- [JevOut: Natural Context Can Flip Decision Models](https://arxiv.org/abs/2609.30243) — 自然上下文增补经反馈搜索可诱导高置信目标错选。 `攻击 · 评测` · [PDF](https://arxiv.org/pdf/2609.30243v1)
- [Decision Hijacking: Prompt Injection Attacks on Jev's Typed Probabilistic Decisions](https://arxiv.org/abs/2609.28613) — 注入能推移目标概率；独立验证的目标选中率远低于搜索期峰值。 `攻击 · 评测` · [PDF](https://arxiv.org/pdf/2609.28613v1)
- [Hidden Risks of Jev: An Empirical Study of Security, Privacy, and Dual Use](https://arxiv.org/abs/2610.04985) — 研究输入操纵、受限输出中的隐私推断与防御检测；官方 Jev 接口实验和 NanoJev 可控训练实验揭示不同风险。 `评测` · [PDF](https://arxiv.org/pdf/2610.04985v1) · [代码](https://github.com/shihe98/Security_Privacy_Jev)
- [One Word Opens the Gate: The Option-Channel Attack on Typed Decision Models as Agent Guardrails](https://arxiv.org/abs/2610.12292) — 区分开放决策护栏的错误放行与错误拦截；选项名称进入模型输入时，误导名称可反转判断。 `评测` · [PDF](https://arxiv.org/pdf/2610.12292v1) · [代码](https://github.com/ArminAzizi98/option-channel-attack)
- [Adversarial Cues in Decision Models Used as Judges: The Role of Request Presentation](https://arxiv.org/abs/2610.11436) — 添加冒号使排序字段请求中的明确错误终值更易被接受，保留插入顺序时两种候选均被拒绝。 `评测` · [PDF](https://arxiv.org/pdf/2610.11436v1)
- [Same Attack, Different Judge: A First Controlled Adversarial Comparison of Jev, LLM Judges, and Purpose-Built Safety Classifiers](https://arxiv.org/abs/2610.17820) — 以相同对抗载荷比较 Jev、LLM 裁判与安全分类器；Jev 对规则式审核攻击的抵抗优于钓鱼任务，同时存在明显良性误报。 `评测` · [PDF](https://arxiv.org/pdf/2610.17820v1)
- [Poisoned into Action: Context Attacks on Typed Decision Workflows](https://arxiv.org/abs/2610.15537) — 追踪投毒上下文经检索、类型化决策进入持久状态的过程；两个合成工作流显示，防御阻止违规的同时也会扣留正确自动化操作。 `评测` · [PDF](https://arxiv.org/pdf/2610.15537v1) · [代码](https://github.com/WuXixiong/jev-poisoning-bench)
- [Nudge the Judge: Uncovering Program Decision Hijacking in Real-World Jev Applications](https://arxiv.org/abs/2610.18612) — 追踪攻击者上下文如何改变Jev应用实际消费的决策。发布基准在优先选取翻转记录的整理子集中有81.5%翻转；影响标签表示潜在后果，不代表已观察到的现实损害。 `评测` · [PDF](https://arxiv.org/pdf/2610.18612v1) · [代码](https://github.com/xiaoxiaohg8d/JevProbe-)
- [DecisionRobust: Benchmarking Robustness for JEV Style Decision Models Across Text and Vision](https://arxiv.org/abs/2610.19118) — 以留出目标模型评测文本与视觉攻击；鲁棒性随任务和攻击类型变化，标签一致性复核会降低表观攻击成功率。 `评测` · [PDF](https://arxiv.org/pdf/2610.19118v1)
- [Diagnose Before You Refine: Multi-Dimensional Judge Feedback for Query-Efficient Jailbreak Attacks](https://arxiv.org/abs/2610.19971) — 用多维概率裁判反馈引导查询预算受限的越狱优化，并评测目标查询效率与输出过滤。 `评测` · [PDF](https://arxiv.org/pdf/2610.19971v1)
- [From Detection to Decision: Calibration and Deferral for Prompt-Injection Detection](https://arxiv.org/abs/2610.20907) — 在 47,611 条留出样本上评测检测、校准和放行—阻断—转交策略；Jev 原生概率并非一致优于校准分类器，低漏报运行需要大量转交。 `评测` · [PDF](https://arxiv.org/pdf/2610.20907v1) · [代码](https://github.com/lanqianlong/calibrated-decision-models)
- [A Cue's Hidden Price: Auditing Seller Influence on AI Shoppers](https://arxiv.org/abs/2610.25843) — 以使选择概率持平的价格溢价衡量卖家线索影响；113,472次受控试验显示Jev抵抗多种线索，但仍受强社会认同声明影响。 `评测` · [PDF](https://arxiv.org/pdf/2610.25843v1)
- [FlipJev: Fast Black-Box Red Teaming Finds Universal Adversarial Suffixes for Typed Decision Models](https://arxiv.org/abs/2610.38895) — 评测针对固定Jev 1.13快照的自适应后缀攻击。各数据集通用后缀翻转114/264个留出高置信正例；跨任务迁移平均18%，其中一个后缀在五项任务达到90–100%。 `评测` · [PDF](https://arxiv.org/pdf/2610.38895v1) · [代码](https://github.com/SaFo-Lab/FlipJev)
- [DICE: Tilting the Odds through Interface Attacks on System One Model](https://arxiv.org/abs/2610.14404) — 在Jev 1.13.0流水线中分别检验来源忠实性、问题与动作含义及响应相关性。有界替换使6/6个选定状态目标、11/12个问题案例和12/12个过期响应案例在局部回答正确时产生错误决策；对应检查阻止已测干预，但来源核验也拒绝了部分正常输入。 `评测` · [PDF](https://arxiv.org/pdf/2610.14404v2)
- [Ranked but Not Stopped: Detecting Prompt-Injection Hijacks from Typed Decision Models' Output Probabilities](https://arxiv.org/abs/2611.02522) — 在AG News上测试五个系统的置信度提示注入告警。较高汇总AUROC不等于在5%正常校准告警率下有效：主实验报告，宣称确定性的注入便条使三个托管系统中99–100%的劫持逃过告警。 `评测` · [PDF](https://arxiv.org/pdf/2611.02522v1)
- [JevBreak: Your Model, Their Decision](https://arxiv.org/abs/2611.03759) — 研究仅利用返回概率的黑盒Slot Attack，覆盖七模型、16任务及240样例，逐一攻击错误选项。摘要报告在初始正确决策上成功率32–99%，每次成功攻击的查询次数中位数17–72；置信度阈值不能可靠拒绝成功操纵。 `评测` · [PDF](https://arxiv.org/pdf/2611.03759v1)
- [Jev as an LLM Safety Guardrail: An Empirical Study of Input Filtering, Selective Output Review, and Over-Refusal](https://arxiv.org/abs/2611.08845) — 在970条缓存的Qwen2.5-1.5B回答上，输入过滤将有害标签提示的回答率从73.2%降至2.4%，良性不回答/拒答率从1.2%升至10.8%；分层输出审核对应5.6%与4.0%，单次留出评估未优于仅输入过滤。已独立核对缓存分数的策略计数；非拒答不等于确认产生有害内容。 `评测` · [PDF](https://arxiv.org/pdf/2611.08845v1) · [代码](https://github.com/anrgusc/llm-safe-jev)
- [S1-Evo: Experience-Guided Evidence Competition Attacks on Typed System-1 Decision Models](https://arxiv.org/abs/2611.16937) — 研究不可信上下文如何改变System One类型化决策并传导为智能体策略违规。摘要在四个基准、三个模型上报告Jev 1.14平均攻击成功率71.99%、高置信度成功率57.47%，端到端违规率最高24%。 `评测` · [PDF](https://arxiv.org/pdf/2611.16937v1)
- [Cheap to Adapt, Easy to Attack: Shared Adversarial Vulnerabilities Across Typed Decision Models](https://arxiv.org/abs/2612.16507) — 研究共享预训练检查点的类型化决策模型之间的对抗迁移。在六个留出目标上，公开兄弟模型比共同基座产生更强迁移；对抗训练改善域内防护，但跨域收益不稳定。 `评测` · [PDF](https://arxiv.org/pdf/2612.16507v1)
- [Too Fast to Doubt? Skipping Reasoning Leaves Jev-like Models Vulnerable](https://arxiv.org/abs/2611.27679) — 在1,440组配对合成浏览器任务上审计四个决策模型。污染结论或证据解释显著增加校准误差；同基座的小规模配对实验显示短推理比原生决策更稳健，但耗时更高。 `评测` · [PDF](https://arxiv.org/pdf/2611.27679v1)
- [Same Facts, Different Decision: Fact-Invariant Manipulation and Provenance-Based Defense in Typed Decision Models](https://arxiv.org/abs/2611.27016) — 测试不增加事实的外部说服性评论。通过移除外部评论后复核决策变化的来源门控，在所测基准中阻止攻击且接受可信更新；结论依赖事实约束核验与具体基准。 `评测` · [PDF](https://arxiv.org/pdf/2611.27016v1)
- [VisualJevBench: A Benchmark and Black-Box Attacks for Visual Typed Decision Models](https://arxiv.org/abs/2611.25435) — 构建800张图像、3,200个问题，覆盖四类视觉操纵面。在Jev 1.14.0上报告单图攻击成功率最高69.6%，通用攻击在未见图像上平均迁移成功率33.15%。 `基准 · 评测` · [PDF](https://arxiv.org/pdf/2611.25435v1)
- [ChoiceBreak: Jailbreaking Decision Models into Writing Harmful Content](https://arxiv.org/abs/2612.47668) — 评测五家厂商的类型化决策接口在连续调用下产生不安全自由文本的风险。报告中Jev 1.13在HarmBench上的攻击成功率为82.5%，表明类型约束本身不能保证安全。 `评测` · [PDF](https://arxiv.org/pdf/2612.47668v1)

**项目与技术资料**

- [FrancoisChastel/skill-scanner](https://github.com/FrancoisChastel/skill-scanner) — Scan Agent Skills before your coding agent installs them. `工具`
- [cwhy/decision-injection-bench](https://github.com/cwhy/decision-injection-bench) — Prompt-injection attack suite on Jev, Winnow, SemIf and Laya classifiers. `工具`
- [zkousama/jagged](https://github.com/zkousama/jagged) — Pre-registered study on 486 Wikipedia deletion discussions finds Jev 1.13.0 96.5% accurate/0.230 ECE at baseline, collapses to 26.5% accuracy under a one-line prompt injection, and shows a mirrored-question probability gap. `工具`
- [Iskandeur/system1-system2](https://github.com/Iskandeur/system1-system2) — Confidence-gated Jev-then-LLM routing measured. `工具 · 评测`
- [fly2abhishek/jev-field-tests](https://github.com/fly2abhishek/jev-field-tests) — Twelve field tests plus follow-ups on Jev: 89% accuracy/0.03 ECE on 400 BoolQ items, overconfident 4-way calibration (0.998 stated vs 0.90 actual), counting/date weaknesses, and 27/28 SQL-injection and guardrail detection. `工具 · 防御`
- [willkelly/jev-evaluation](https://github.com/willkelly/jev-evaluation) — Preregistered adversarial evaluation of jev-1.13.0 (123,805 requests). `工具 · 评测`
- [KiishiAD/jev-loan-identity-benchmark](https://github.com/KiishiAD/jev-loan-identity-benchmark) — Synthetic bitemporal loan-matching benchmark with noisy/adversarial-style perturbations (typos, OCR corruption, sponsor confusion). `工具 · 评测`
- [Foshowithit/jev-rcos-study](https://github.com/Foshowithit/jev-rcos-study) — Falsification-first study of Jev as a capability router. `工具`
- [typesafe-jev-pre-registered-test](https://primeline.cc/blog/typesafe-jev-pre-registered-test) — About 9,750 calls with pass/fail bars written before the runs. `分析`
- [phuthuycoding/jev-audit](https://github.com/phuthuycoding/jev-audit) — Pre-commit auditor using Jev to catch secrets/vulnerabilities in code diffs. `工具 · 评测`
- [DowLucas/browser-jev](https://github.com/DowLucas/browser-jev) — Adversarial browser-exploration tool found narrow oracle questions score far better than broad ones (0.99 vs 0.30) and the same page state can score 0.72-0.87 across repeat calls. `工具`
- [anisselbd/jev-phishing-bench](https://github.com/anisselbd/jev-phishing-bench) — Jev vs Claude Haiku on 2,000 phishing emails: single verdict 62.6% vs 81.3% accuracy, but Jev's 5 decomposed signal questions fed into a logistic regression reach 95.0% vs Haiku's 93.2% (not statistically significant). `工具`
- [dopeCape/typesafe-ai-test](https://github.com/dopeCape/typesafe-ai-test) — Six-track stress test of Jev (~8,400 calls): confirms documented API limits exactly, finds it overconfident at low confidence bands but well-calibrated above 0.9, largely immune to prompt injection, and unable to count/sort/add. `工具`
- [heddendorp/jev-sort](https://github.com/heddendorp/jev-sort) — Jev-powered pairwise "fuzzy sort" library; a live 100-ticket benchmark got 92.85-98.38% pairwise-ordering agreement with a stated priority policy, and found non-transitive judgments. `工具 · 评测`
- [0xshin0221/openpoke-meets-jev](https://github.com/0xshin0221/openpoke-meets-jev) — Jev vs Claude Sonnet 4 in an email-triage/guardrail fork of OpenPoke. `工具 · 防御`
- [leepokai/llm-prompt-techniques-on-jev](https://github.com/leepokai/llm-prompt-techniques-on-jev) — Ports LLM prompting techniques (CoT, self-consistency, few-shot, GEPA) to Jev via DSPy and measures effect across LegalBench, BBH, MMLU-Pro and CLERC. `工具`
- [azterizm/jev-vs-sovereign-benchmark](https://github.com/azterizm/jev-vs-sovereign-benchmark) — Benchmarks Jev System One against a specialized sovereign RAG stack (DistilBERT/ColBERT/DeBERTa) on UK legal RAG. `工具 · 评测`
- [mertkayacs/jevoss](https://github.com/mertkayacs/jevoss) — 测试 Jev 兼容接口的选项顺序、注入指令、干扰文本、决策类型一致性与重复调用稳定性。 `基准 · 工具`
- [ankushchadha/system-one-security](https://github.com/ankushchadha/system-one-security) — 在合成引文核查场景测试 Jev、Clef 的状态截断、指令注入和事实修改；结论限于托管接口与已公开材料。 `评测 · 攻击`
- [Shristi1611/systemone-testbed](https://github.com/Shristi1611/systemone-testbed) — 在Laya上测试注入筛查、选项顺序及放行—转交—阻断策略；结果揭示数据集捷径与未解决的转交，不能视为已验证的Jev防护。 `工具 · 评测`

（另见：[jev-security-playground](https://github.com/jeremymungai/jev-security-playground) · [lisa](https://github.com/turenlabs/lisa) · [Immune-Harness](https://github.com/Jalil-g/Immune-Harness) · [jev-security-scan](https://github.com/fukuda-deltax/jev-security-scan) · [jev-mail-safety-lab](https://github.com/JKasteele/jev-mail-safety-lab) · [jev-skill-router](https://github.com/aleksvega/jev-skill-router) · [Jev-Defense](https://github.com/prestonkakukdev/Jev-Defense) · [jev-engineering](https://github.com/eugeniughelbur/jev-engineering) · [jev-guard](https://github.com/leepokai/jev-guard) · [jev-benchmark](https://github.com/themsquared/jev-benchmark) · [jev-sec-bench](https://github.com/Gaurav-Gosain/jev-sec-bench) · [jev-transaction-guard](https://github.com/finrod21/jev-transaction-guard) · [jevfuzz](https://github.com/yottayoshida/jevfuzz) · [Laya Cybersec](https://huggingface.co/TextCortex/laya-cybersec) · [Laya Prompt Guard](https://huggingface.co/16sulphur/laya-prompt-guard) · [Jev guardrail benchmark](https://github.com/raxITlabs/jev-as-a-guardrails) · [TypedBench](https://arxiv.org/abs/2610.11392) · [Decision Models as Policy Gates](https://arxiv.org/abs/2611.02155) · [To Jev or Not to Jev](https://arxiv.org/abs/2611.00505) · [Zuse](https://arxiv.org/abs/2611.06238) · [Held-out web attack triage](https://arxiv.org/abs/2611.08229) · [System-1 harness audit](https://arxiv.org/abs/2610.02267) · [Confidence and attribution audit](https://arxiv.org/abs/2611.12521) · [Retrieval gates against injection](https://arxiv.org/abs/2611.08325) · [Decision models as safety judges](https://arxiv.org/abs/2612.19660) · [System One application security portrait](https://arxiv.org/abs/2611.38709) · [System One Playground](https://github.com/jeffclimbsbikes/system-one-playground)）

<a id="trustworthiness-safety"></a>

### 危害控制

- [Jev-as-a-Reward: Validating Probabilistic Safety Judges for Reinforcement Learning](https://arxiv.org/abs/2611.20955) — 在强化学习前后验证概率安全裁判，区分高置信放行危害的占比与绝对量。11次Jev概率奖励实验中，漏放危害减少但更集中于置信门控盲区；二值化奖励及参照裁判变化可出现逃逸信号。 `评测 · 方法` · [PDF](https://arxiv.org/pdf/2611.20955v1)
- [The Cost of Autonomy for AI Agents with Hidden Errors](https://arxiv.org/abs/2612.45280) — 推导错误不可见时Agent所需的随机审计与预算储备，借助Jev和Kev-9B回放分析分布变化后的安全自动化率与人工复核成本。 `评测` · [PDF](https://arxiv.org/pdf/2612.45280v1)
- [Activation Probe-Guided Soft-Tokens for CBRNE Safety and Scientific Utility](https://arxiv.org/abs/2612.49577) — 评测风险监测与符合策略的响应控制，并将Jev作为分类基线。摘要报告安全遵从与科学任务效用的改善；具体基准与实验材料仍待详审。 `评测` · [PDF](https://arxiv.org/pdf/2612.49577v1)

（另见：[RLCDAlignBench](https://arxiv.org/abs/2609.29429) · [opencode-jev-guard](https://github.com/CogFlux/opencode-jev-guard) · [System One online moderation](https://arxiv.org/abs/2610.07953) · [LEASH robot safety gates](https://arxiv.org/abs/2611.14115) · [Jev moderation and guardrail cascades](https://arxiv.org/abs/2612.07408) · [Safety limits of typed decision APIs](https://arxiv.org/abs/2612.47668)）

<a id="trustworthiness-reliability"></a>

### 可靠性

- [Code Owns the Simulation, Jev Owns the Evaluation](https://arxiv.org/abs/2610.01834) — 能直接判断的选项与需要内部模拟的选项呈现能力分界。 `评测` · [PDF](https://arxiv.org/pdf/2610.01834v1)
- [Beyond Answer Confidence: A Controlled Audit of Self-Knowledge in a Black-Box Decision Model](https://arxiv.org/abs/2610.01006) — 缺信息或越过知识边界时，高置信不能可靠代表知道答案。 `评测` · [PDF](https://arxiv.org/pdf/2610.01006v1) · [代码](https://github.com/Syntheme/beyond-answer-confidence.)
- [A First Glance at Jev for Network Traffic Classification: Accuracy, Processing Time, and Cost](https://arxiv.org/abs/2610.00376) — 网络应用流量分类中，少样本 Jev 明显落后于监督树模型。 `评测` · [PDF](https://arxiv.org/pdf/2610.00376v1)
- [When the Right Answer Is Missing: An Arithmetic-Dependent Rejection Bottleneck in Jev](https://arxiv.org/abs/2609.39496) — 正确候选缺失时，即使有拒答选项也可能接受错误数值。 `评测` · [PDF](https://arxiv.org/pdf/2609.39496v1)
- [More Choices, Fewer Decisions: Ordinal-Scale Bias in JEV-like Direct-Decision Models](https://arxiv.org/abs/2609.38827) — 序数等级利用不足，增加选项并不保证更细致的实际决策。 `评测` · [PDF](https://arxiv.org/pdf/2609.38827v1) · [代码](https://github.com/Glax147/jev_ordinal_scale_bia)
- [Confident Where People Disagree: A preregistered, bias-corrected test of whether TypeSafe AI’s Jev lowers its confidence when humans disagree, on ChaosNLI](https://zenodo.org/records/23032384) — 研究人类意见分歧与模型置信度，并校正小样本校准噪声。 `评测` · [PDF](https://zenodo.org/api/records/23032384/files/jevbench_paper_Khosla_2026_v1.1.pdf/content)
- [Evaluating and Benchmarking the System One Model Jev](https://arxiv.org/abs/2609.37647) — 跨多类公开任务比较 Jev 的分类、校准和选择性预测，发现校准表现随接口与任务变化。 `评测 · 基准` · [PDF](https://arxiv.org/pdf/2609.37647v1)
- [A Noul Log Does Not Identify the Policy](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7525901) — 边际概率不能唯一确定联合事件，直接组合 Noul 可能改变策略。 `分析` · [PDF](https://papers.ssrn.com/sol3/Delivery.cfm/7525901.pdf?abstractid=7525901&mirid=1)
- [Jev thinks "I don't know'', but doesn't say it: Introducing Sys1Cal-v1 Dataset for Probability Calibration](https://arxiv.org/abs/2609.35342) — 已知真概率任务显示 Choice、Noul、Score 的数值含义不等价。 `评测 · 基准 · 数据集` · [PDF](https://arxiv.org/pdf/2609.35342v1)
- [Probability Contracts: Accuracy, Coherence, and Decisions Across LLM Interfaces](https://arxiv.org/abs/2609.37470) — 同一事件换接口可改变动作，概率平均改善不保证决策损失改善。 `评测` · [PDF](https://arxiv.org/pdf/2609.37470v1)
- [Do System One Decisions Add Up? A Study of Probabilistic Coherence](https://arxiv.org/abs/2609.33971) — 直接分类与分层重构的概率不一致，可改变准确率与校准。 `评测` · [PDF](https://arxiv.org/pdf/2609.33971v1)
- [Laya as a Typed Probabilistic Assessor: An Independent Reproduction and a Preregistered Study of Calibration and Selective Escalation](https://arxiv.org/abs/2609.33843) — 复现 Laya 校准并发现门控目标在保留集上未必达成。 `评测` · [PDF](https://arxiv.org/pdf/2609.33843v1)
- [Beyond Calibration: Do a Typed-Decision Model's Probabilities Obey the Probability Axioms?](https://arxiv.org/abs/2609.33209) — 逐项检测否定与互斥关系，发现校准之外的概率不一致。 `评测` · [PDF](https://arxiv.org/pdf/2609.33209v1)
- [PACT: Pairwise-Anchored Calibrated Tuning for Single-Token Typed Decisions](https://arxiv.org/abs/2609.35865) — 对比样本、置换一致性与证据必要性约束改善读出稳定性。 `方法` · [PDF](https://arxiv.org/pdf/2609.35865v1) · [代码](https://github.com/BennyLinntu/PACT-Pairwise-Anchored-Calibrated-Tuning-for-Single-Token-Typed-Decisions.)
- [Typed Decision Models: An Early Evidence Audit and Evaluation Checklist](https://arxiv.org/abs/2609.32160) — 梳理早期 Jev 研究，讨论读出方式、训练适配和评测设计如何影响结论。 `综述` · [PDF](https://arxiv.org/pdf/2609.32160v1)
- [How far can a commercial decision model’s probabilities be trusted? A calibration audit of Jev against open and general-purpose classifiers](https://escholarship.org/uc/item/4t4449jv) — 提问形式、标签定义与对照训练暴露均影响校准和模型排名。 `评测` · [PDF](https://escholarship.org/content/qt4t4449jv/qt4t4449jv.pdf)
- [JEV vs. LLMs as Rubric Judges: Cheaper, Faster, and Wrong in the Same Places](https://arxiv.org/abs/2609.29769) — Jev 与 LLM 裁判常犯相同错误，升级后备模型未必修复高置信错判。 `评测` · [PDF](https://arxiv.org/pdf/2609.29769v2)
- [Same Scores, Different Decisions: Evaluating JEV and Language Models for Legal Document Understanding](https://arxiv.org/abs/2609.27678) — 合同推断中平均分数相近仍可出现逐项决策变化和稳定错误。 `评测` · [PDF](https://arxiv.org/pdf/2609.27678v1) · [代码](https://github.com/ZF-Utokyo/Jev-Benchmark)
- [When a Judgment Layer's Self-Reported Fields Lie: Cost, Latency and the Failure Boundary of Three Judgment Layers on the Same Items](https://doi.org/10.5281/zenodo.22901853) — 审计裁判层成本、时延与自报字段，区分接入层缺陷和模型错误，并检验配对错误互补性。 `评测` · [PDF](https://zenodo.org/api/records/22901853/files/paper-en.pdf/content) · [代码](https://doi.org/10.5281/zenodo.22901248)
- [Type-Safe Is Not Error-Free: A Constrained Decision Head Follows the Option Name, Not the Rubric Bound to It](https://arxiv.org/abs/2609.26758) — 选项名称可能压过绑定规则，合法输出仍可能语义错误。 `评测` · [PDF](https://arxiv.org/pdf/2609.26758v2)
- [JEV-as-a-Judge: Accept When Confident, Escalate When Unsure](https://arxiv.org/abs/2609.26550) — 置信度门控在部分裁判任务节约费用，但复杂错误与阈值迁移仍是难点。 `评测` · [PDF](https://arxiv.org/pdf/2609.26550v3)
- [Jev for Scientific Decisions: Evaluating Semantic Choices and Their Consequences](https://arxiv.org/abs/2609.24965) — 分别检查语义选择、中间计算与最终标签，揭示仅看最终答案可能漏掉的错误。 `评测` · [PDF](https://arxiv.org/pdf/2609.24965v2)
- [Evaluating Decision Models for Text Annotation in Computational Social Science](https://arxiv.org/abs/2609.24574) — 对比决策模型与大模型的文本标注、校准和分流；部分任务可用置信度分流，但高置信错误集中在特定任务。 `评测` · [PDF](https://arxiv.org/pdf/2609.24574v2) · [代码](https://github.com/hazemibrahim97/decision-models-css)
- [Calibrated Decisions at Scale: Converting Police Crash Narratives into Probabilistic Crash Variables with a System One Model (Jev)](https://arxiv.org/abs/2609.24052) — 以盲审人工标签核验 Jev 概率，检验后校准、离散概率分辨率及人工复核预算。 `评测` · [PDF](https://arxiv.org/pdf/2609.24052v1) · [代码](https://github.com/pozapas/jev-calibrated-narrative-coding)
- [Jev in Medicine: A Benchmark Evaluation](https://arxiv.org/abs/2609.34024) — 在四类医学基准上审计 Jev 1.13 的准确率、校准、选择性预测和无法回答问题的处理；结论依赖任务。 `评测` · [PDF](https://arxiv.org/pdf/2609.34024v2)
- [Calibration Does Not Compose, Types Destroy Vagueness: The Hidden-Markov and Fuzzy Primitives Missing from System-One Decision Models](https://zenodo.org/records/23064668) — 在显式假设和合成实验下分析潜在状态漂移、重复阈值化如何破坏决策管线的组合可靠性；不是 Jev API 实测。 `分析` · [PDF](https://zenodo.org/api/records/23064668/files/paper.pdf/content)
- [Benchmarking Candidate Coverage in Typed Decision Models](https://arxiv.org/abs/2610.03387) — 固定候选数量并配对保留／移除参考标签，发现 Jev 与 Laya 的缺失检测和错误拒答权衡随任务变化。 `评测` · [PDF](https://arxiv.org/pdf/2610.03387v1)
- [JEV versus LLMs: Accuracy, Cost and Calibration on Seven Political Science Replications](https://arxiv.org/abs/2610.06625) — 复现七项标注与量表研究：Jev 响应更快，多项任务表现接近对照模型，按所报告批处理价格比较时没有费用优势。 `评测` · [PDF](https://arxiv.org/pdf/2610.06625v2)
- [GraphDecide: Benchmarking System One Models on Graph Tasks](https://arxiv.org/abs/2610.06354) — 在十四种模型接口配置上评测图结构、图文证据与序列优化；启发式提案改善 Jev 构造质量，相对固定规则的收益随任务变化。 `评测` · [PDF](https://arxiv.org/pdf/2610.06354v1) · [代码](https://github.com/VictorYXL/JevGraphBench)
- [Calibrated Decisions Are Not Calibrated Probabilities: An Exact-Target Audit of Jev and Three Open Decision Models](https://zenodo.org/records/23179064) — 以精确概率目标和人类分歧审计决策概率：归一化 Noul 更贴近给定基率，逐任务校准则缩小人类投票分布上的接口差距。 `评测` · [PDF](https://zenodo.org/api/records/23179064/files/velu-jev-calibration-audit.pdf/content) · [代码](https://github.com/MohitSV/jev-calibration-audit)
- [Same-Number Citation Swaps: Stress-Testing Jev as a Financial Evidence Judge](https://arxiv.org/abs/2610.08675) — 固定算术与操作数后交换财务引文；Jev 既会漏检错误角色证据，也会拒绝等价证据，显式列标题改变两者权衡。 `评测` · [PDF](https://arxiv.org/pdf/2610.08675v1)
- [Benchmarking System One Models in Online Moderation](https://arxiv.org/abs/2610.07953) — 在五个基准上分离审核规则、检索先例和答案集合；匹配条件下 Jev 从先例获益，Laya 则常仅改变判定比例而未提升区分能力。 `评测` · [PDF](https://arxiv.org/pdf/2610.07953v1) · [代码](https://github.com/FedericoMz/som-moderation-benchmark)
- [Where Can a Decision Model Diagnose HVAC Faults? Reasoning Demand, Physical Representation, and Robustness Under Shift](https://arxiv.org/abs/2610.09937) — 在故障诊断中区分物理表征与推理需求；工程特征改善一致性，但迁移稳定不意味着绝对准确率更高或检测有效。 `评测` · [PDF](https://arxiv.org/pdf/2610.09937v1)
- [Specialized Decision Models vs. General-Purpose LLMs: Benchmarking Jev Across Knowledge, Reasoning, and Multilingual Tasks](https://arxiv.org/abs/2610.11978) — 在 13 项基准上比较 Jev 与 19 个 LLM；知识任务表现较强，数学文字题明显较弱。 `评测` · [PDF](https://arxiv.org/pdf/2610.11978v1)
- [Can Decision Models Understand Stance? Evaluating Jev Against General-Purpose LLMs](https://arxiv.org/abs/2610.11901) — Jev 在英文 VAST 立场判断上接近 GPT-5.6，在中文对话立场上落后于更强模型，尤其难区分支持与反对。 `评测` · [PDF](https://arxiv.org/pdf/2610.11901v1)
- [TypedBench: A Benchmark for Calibration, Framing Sensitivity, and Cost in System One Decision Models](https://arxiv.org/abs/2610.11392) — 以策略驱动生成器测试校准、措辞、拒答和成本；错误排序较好不保证概率校准或对证据缺失敏感。 `评测` · [PDF](https://arxiv.org/pdf/2610.11392v1)
- [Can a System-One LLM Perform Knowledge Tracing When Few or No Learners Are Logged?](https://arxiv.org/abs/2610.11135) — 通过阅读器替换及匹配类型化输入测试冷启动知识追踪；Jev 主要受益于模型先验，学习者增加后监督方法追上。 `评测` · [PDF](https://arxiv.org/pdf/2610.11135v1)
- [When Faster Decisions Do Not Make Better Agents: An Empirical Study of Jev in Agent Workflows](https://arxiv.org/abs/2610.13092) — 4,500 次 Agent 执行显示，Jev 降低单次决策成本与时延，但移动任务成功率下降及恢复开销会抵消成功交付层面的收益。 `评测` · [PDF](https://arxiv.org/pdf/2610.13092v1) · [代码](https://anonymous.4open.science/r/jev-emp-5BF4/)
- [Jev: Twenty Times Faster, Seven Points Behind: Does Jev know when it is wrong? A pre-registered test of a decision model's calibration and accuracy beside two general-purpose models](https://zenodo.org/records/23287930) — 在 799 道编程 Agent 与命令安全题上，Jev 配对准确率低于两个通用模型；其校准误差区间跨越研究设定的 ECE 阈值。 `评测` · [PDF](https://zenodo.org/api/records/23287930/files/SILT-RP-009-v1.0-Jev-Twenty-Times-Faster-Seven-Points-Behind.pdf/content)
- [Jev, OpenAI, AWS, Perplexity: Do Decision Models Know When They're Wrong?: A pre-registered test of the calibration and accuracy of seven decision models on the same 799 unpublished yes/no decisions](https://zenodo.org/records/23293732) — 复用同一套 799 题并重新调用 Jev，比较七个决策模型；仅报告中的 Perplexity 检查点 ECE 区间整体低于研究阈值。 `评测` · [PDF](https://zenodo.org/api/records/23293732/files/SILT-RP-010-v1.0.pdf/content)
- [Jev-ToM: Evaluating Theory of Mind in Typed Decision Models](https://arxiv.org/abs/2610.18610) — 在 11,117 道心智理论题上评测类型化模型；Jev 在多个能力组领先，但置信筛选、附加理由与候选扩展效果依赖任务。 `评测` · [PDF](https://arxiv.org/pdf/2610.18610v1)
- [Recalibrating Many Questions with Few Labels: Minimax Rates and Identification Limits](https://arxiv.org/abs/2610.18488) — 在单调校准映射假设下，推导相关问题少标签再校准的极小极大速率与识别限制，并给出合并保序拟合及留出修正方法。 `方法` · [PDF](https://arxiv.org/pdf/2610.18488v1)
- [PRISM: Calibrating Black-Box Judges with Counterfactual Probes](https://arxiv.org/abs/2610.18389) — 以反事实评分探针和人类标签回归修正黑箱裁判；在摘要与故事评测中提高报告的人类排序一致性。 `评测` · [PDF](https://arxiv.org/pdf/2610.18389v1)
- [Consider, Then Choose: Order-Invariant Decisions in System One Models](https://arxiv.org/abs/2610.18233) — 结合独立选项打分与位置均衡的决选比较消除选项顺序依赖，并与循环平均比较准确率及推理成本。 `评测` · [PDF](https://arxiv.org/pdf/2610.18233v1)
- [Does a Hosted Decision Model Respect Irrelevant Alternatives? A Pre-Registered Test of Option-Set Dependence in Jev](https://arxiv.org/abs/2610.16655) — 299,463 次调用显示，即使加入低概率备选项也会改变 Jev 的相对赔率；独立二元打分消除集合依赖，但牺牲准确率。 `评测` · [PDF](https://arxiv.org/pdf/2610.16655v1)
- [Reading Right, Acting Wrong: Diagnosing Decision Failures of System One Models in Agent Loops](https://arxiv.org/abs/2610.18579) — 在 Agent 状态上配对动作选择与事实探针；多数错误动作发生在正确读取信息之后，暴露组合推理与子目标选择缺陷。 `评测` · [PDF](https://arxiv.org/pdf/2610.18579v1)
- [How Reliable Are System-One Decisions in Medicine? A Comparative Study of Jev, Jev-like Models, and LLMs](https://arxiv.org/abs/2610.18529) — 在 15 个医学数据集上测试准确率、提示稳定性与弃答；Jev 的文本任务表现优于数值任务，但识别答案缺失仍困难。 `评测` · [PDF](https://arxiv.org/pdf/2610.18529v1)
- [Judges Follow the Reference: The Derivation Gap in Verifying Tool-Call Arguments](https://arxiv.org/abs/2610.18497) — 不看候选值的参考生成改善包括托管Jev在内的工具参数验证，覆盖三个基准。裁判也会跟随错误参考，因此收益依赖参考质量，并需要额外的推导模型。 `评测` · [PDF](https://arxiv.org/pdf/2610.18497v1) · [代码](https://github.com/SarielMa/DeRef_release)
- [Correct Choices, Failed Sequences: Choice2Seq Benchmarks Correctness Retention Across Output Interfaces](https://arxiv.org/abs/2610.16191) — 衡量正确整答选择在逐步构造中保留的比例；Jev 在算术与词汇任务上的高选择准确率可能在串行输出接口下大幅下降。 `评测` · [PDF](https://arxiv.org/pdf/2610.16191v1)
- [RSAJEV: Training-Free Abstaining Prototype Memory for Eliminating Silent Hallucination in JEV-Based Remote Sensing Classification](https://arxiv.org/abs/2610.15742) — 以缓存原型检索替换字母令牌读出，改善 Jev 风格遥感模型的跨数据集分类与开放集弃答。 `评测` · [PDF](https://arxiv.org/pdf/2610.15742v1)
- [Suggested Is Not Superseded: A Pre-Registered Evaluation of a System-One Model as a Memory-Retirement Gate](https://arxiv.org/abs/2610.15710) — 区分已确立的记忆变更与暗示性变更；三分类 Jev 门控减少过早删除，但检出率损失超过预注册预算。 `评测` · [PDF](https://arxiv.org/pdf/2610.15710v1)
- [ProbabilityBench: Model Evaluation and Calibration with Exact Ground-Truth Uncertainty](https://arxiv.org/abs/2610.17016) — 构造具备精确条件概率与贝叶斯误差的模拟文本任务，直接评测概率质量，并对校准指标本身进行元评估。 `评测` · [PDF](https://arxiv.org/pdf/2610.17016v1)
- [Knows Its Slips, Reads the Page: A Pre-registered Study of Confidence and Abstention in Jev, a Calibrated Decision Model](https://zenodo.org/records/23288651) — 置信度在输入难度之外仍能预测错误，但随呈现方式漂移；合成任务中显式弃答方向合理，收益敏感度与标签不变性不足。 `评测` · [PDF](https://zenodo.org/api/records/23288651/files/Jev_J1J2.pdf/content) · [代码](https://github.com/QAv2/agi-semantic-core)
- [JevCoder: When Does Decision Delegation Pay Off in Code Repair?](https://arxiv.org/abs/2610.19596) — 研究哪些代码修复决策适合委托；在 400 道共同任务上，报告的 Jev 工作流减少修复模型令牌用量，并提高观察到的修复率。 `评测` · [PDF](https://arxiv.org/pdf/2610.19596v1)
- [Typed Decision Models on Tabular Data](https://arxiv.org/abs/2610.19536) — 通过 21 类保留内容的表格和问题改写比较决策模型与 LLM；成本较低的类型化决策仍对表格组织方式敏感。 `评测` · [PDF](https://arxiv.org/pdf/2610.19536v1)
- [Lost in the Fallback: How Reliably Do Typed Decision Models Use Fallback Options?](https://arxiv.org/abs/2610.19856) — 测试常规选项与回退选项切换及等价回退定义；正确识别类别并不可靠地转化为正确执行回退规则。 `评测` · [PDF](https://arxiv.org/pdf/2610.19856v1)
- [Calibration and Risk-Budgeted Decisions with System One Models](https://arxiv.org/abs/2610.19811) — 通过 Learn Then Test 在风险预算和保守回退条件下选择效用动作；六个数据集上违反目标风险的比例低于朴素阈值选择。 `评测` · [PDF](https://arxiv.org/pdf/2610.19811v1)
- [System1-Arena: Which Decisions Can Be Left to System 1?](https://arxiv.org/abs/2610.21244) — 在 9.2 万问题和 138 个闭环环境中评测决策概率；较强的静态决策准确率并不一致转化为 Agent 成功率。 `评测` · [PDF](https://arxiv.org/pdf/2610.21244v1)
- [Prism-1: Position- and Rival-Independent Scoring for System One Models](https://arxiv.org/abs/2610.22066) — 以共享位置的独立注意力块为选项评分，从结构上保证顺序与竞争选项独立；在测试的选项变化下保持选择稳定，准确率接近基线。 `评测` · [PDF](https://arxiv.org/pdf/2610.22066v1)
- [Prune the Summary, Not the History: Source-Judged Compaction for Long-Horizon Agents](https://arxiv.org/abs/2610.20927) — 用 Jev 删除缺少环境输出或前序摘要支持的压缩条目；报告在 AppWorld 和 OfficeBench 上提高跨运行可靠性。 `评测` · [PDF](https://arxiv.org/pdf/2610.20927v1)
- [JevAgentHarness: Benchmarking, Deploying and Training Decision Models That Share Control with LLMs](https://arxiv.org/abs/2610.21412) — 在 Agent 轨迹上拟合委托阈值，并用实际到达状态训练 4B 决策模型；发现孤立问题准确率不能代表闭环任务成功率。 `评测` · [PDF](https://arxiv.org/pdf/2610.21412v1)
- [The World Won't Wait: Evaluating and Teaching Agents Under a Live Clock](https://arxiv.org/abs/2610.20665) — 在 180 个实时任务中评测，并由慢教师在尝试间教导快学生；报告两轮后 Jev 测试分数从 13.51 提高至 24.19。 `评测` · [PDF](https://arxiv.org/pdf/2610.20665v1)
- [A Thermometer, Not an Analyst: Lawful Uses of a Text Judge in a Live Trading Lab](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7589261) — 研究固定版本Jev新闻标题裁判的六项检查，包括重复性、时间上下文与简单基线；报告微弱或消失的信号及失败后的基础设施修正，未检验交易收益提升。 `评测` · [PDF](https://papers.ssrn.com/sol3/Delivery.cfm/7589261.pdf?abstractid=7589261&mirid=1)
- [Jev-as-a-Judge for Brazilian Portuguese Information Retrieval: Relevance Assessment and Reranking](https://arxiv.org/abs/2610.23346) — 在四个葡萄牙语检索集合上比较Jev判断与官方标签；条目层面中等一致性可与相近系统排名并存，所测BM25重排效果提升。 `评测` · [PDF](https://arxiv.org/pdf/2610.23346v1)
- [What Can't Jev Decide? Probing the Limits of One-Pass Decision Models](https://arxiv.org/abs/2610.24929) — 探测单次前向决策模型的状态更新与过期摘要；强记录检索不保证多步更新推理，置信或转交选项无法识别继承的状态错误。 `评测` · [PDF](https://arxiv.org/pdf/2610.24929v1)
- [Native Probability Outputs for Clinical Triage: An Evaluation of Calibration and Decision Accuracy](https://arxiv.org/abs/2610.24692) — 在公开分诊案例上比较原生概率与动作准确率；Jev的实测Brier较低，但动作F1较弱且漏掉澄清需求，体现校准与决策质量的区别。 `评测` · [PDF](https://arxiv.org/pdf/2610.24692v1)
- [Teacher Supervision, Fixed Representations and Calibration: Exact Risk Calculations for Candidate-Scoring Decision Models](https://arxiv.org/abs/2610.26797) — 在高斯替代模型中推导教师目标、冻结表征与校准的精确风险；实验表明更好的校准和更多学生数据不能消除继承的教师偏差。 `评测` · [PDF](https://arxiv.org/pdf/2610.26797v1)
- [Good Judgment, Bad Advice: Decision-Model Controllers Raise Agent Cost Without Improving Success](https://arxiv.org/abs/2610.24649) — 固定终端Agent流程比较五种控制器；Jev在相同实测通过率下增加19%成本，表明有信息量的完成信号未必转化为有效干预。 `评测` · [PDF](https://arxiv.org/pdf/2610.24649v1) · [代码](https://github.com/namanvats/decision-model-controllers)
- [Truncated Reasoning Under a Budget: Evaluating System-1 Models as Decision-makers](https://arxiv.org/abs/2610.25768) — 在35组推理器与基准组合上评估Jev读取截断推理；训练折选择的策略在离线重放中降低估算成本，留出折准确率小幅下降。 `评测` · [PDF](https://arxiv.org/pdf/2610.25768v1)
- [Typed Decision Models under Prevalence Shift: Decision Training, Calibration, and Implicit Priors](https://arxiv.org/abs/2610.26325) — 区分决策训练与骨干读出，在五个数据集上测试标签分布偏移；收益依任务而变，已有失准比特有的分布偏移脆弱性更突出。 `评测` · [PDF](https://arxiv.org/pdf/2610.26325v1)
- [When Multiple Choices Are Correct: Asymmetric Probability Allocation in Jev and Other Decision Models](https://arxiv.org/abs/2610.29217) — 检验多个正确选项下的概率分配：即使排序完全正确，也可能有正确项低于均匀阈值；相同选项仍获不同概率。概率阈值不能可靠恢复正确选项集合。 `评测` · [PDF](https://arxiv.org/pdf/2610.29217v1)
- [How Well Do Decision Models Transfer to Vietnamese? An Empirical Study of Text Classification](https://arxiv.org/abs/2610.31422) — 在13种越南语分类设置及不同标签语言下评测四种决策模型。去除声调符号比网络缩写或拼写错误造成更大退化；双语标签没有一致收益。 `评测` · [PDF](https://arxiv.org/pdf/2610.31422v1)
- [Scan or Index? large Evidence Coverage, Answer Quality, and Cost in Long-Document RAG](https://arxiv.org/abs/2610.28957) — 固定段落、输出预算及回答生成器，比较11种长文档检索配置。全量扫描仍可能在压缩阶段丢失证据；证据覆盖、答案质量与复用成本偏好的配置不同。 `评测` · [PDF](https://arxiv.org/pdf/2610.28957v1)
- [Decision language models as affordable and rapid alternatives to LLM judges of clinical generative AI](https://arxiv.org/abs/2610.28826) — 在四种临床输出评估设置中，使用医师评分及模型参考比较Jev与LLM裁判。一致性及较低实测成本/延迟针对所测裁判配置，不代表临床部署安全。 `评测` · [PDF](https://arxiv.org/pdf/2610.28826v1)
- [Decoupling Calibration, Cross-Sectional Ranking, and Execution in Financial News Models](https://zenodo.org/records/23601427) — 在Jev及三个语言模型的金融新闻评测中区分概率校准、方向判别与组合排序。低ECE可伴随弱判别力；样本差异与执行窗口限制对预测和经济效用的比较。 `评测` · [PDF](https://zenodo.org/api/records/23601427/files/V11_arxiv_server.pdf/content)
- [CLM-as-a-Judge: Evaluating an Open Contrastive Decision Model on Public Judge Benchmarks](https://arxiv.org/abs/2610.07177) — 留出集温度缩放降低CLM裁判ECE，但不改善准确率。为保留强裁判至少97%的准确率仍需升级92.3–100%请求；低顺序翻转率不等于有效裁判或已证实的端到端节省。 `评测` · [PDF](https://arxiv.org/pdf/2610.07177v1)
- [Literal Lock-In: How Test Language Shifts Literal Attraction in Typed Decision Models on Bengali Idioms](https://arxiv.org/abs/2610.22526) — 用孟加拉语习语题及配对英文释义比较Laya、Lod-lille与Jev。字面干扰项主导孟加拉语错误，校准变差，两个开放模型的置信度甚至反向指示正确性。 `评测` · [PDF](https://arxiv.org/pdf/2610.22526v1)
- [Claim Laundering: When Agent Decision Models Trust Records Over Reality](https://arxiv.org/abs/2610.25947) — 发现托管Jev与开放决策模型在Agent决策中常优先相信成功记录，而非矛盾观察。中间状态证据门控改善开放模型的在线任务成功率，但离线门控校准迁移不佳。 `评测 · 方法` · [PDF](https://arxiv.org/pdf/2610.25947v1)
- [DecisionPivot: A Diagnostic Benchmark for Decision Models in LLM Systems](https://arxiv.org/abs/2610.28522) — 将求解器核验的对比组与公开参考任务组合，覆盖七类决策角色。对40个决策模型和14个通用模型的评测区分联合正确性、概率排序与选择性覆盖，揭示公开汇总分数掩盖的差异。 `基准 · 评测` · [PDF](https://arxiv.org/pdf/2610.28522v1)
- [Commit or Abstain? System One Decision Models, LLMs, and Missing Legal Authority](https://arxiv.org/abs/2610.29961) — 移除正确法律依据，在标准CaseHOLD准确率之外检验弃答。决策模型以较低报告推理成本达到接近强LLM的准确率，但无有效依据时仍常作选择；一致性门控减少错误。 `评测` · [PDF](https://arxiv.org/pdf/2610.29961v1)
- [Which Differences Matter? Controlled Tests of Rule Transfer, Joint Reliability, and Information Use in Decision Models](https://arxiv.org/abs/2610.30045) — 以可执行规则、交叉状态与受控改写研究迁移和联合正确性。Jev在等价措辞间的答案变化多于相同文本重测；联合可靠性的解释依赖校准参照保留哪些关联。 `评测` · [PDF](https://arxiv.org/pdf/2610.30045v1)
- [The Value of System 1 Models in Medicine](https://arxiv.org/abs/2610.31315) — 在86项医学任务、14个领域和20种语言上评测四个System 1模型。性能与效率随任务和语言显著变化，翻译后可大幅退化；基准分数不等于临床决策可靠性。 `评测` · [PDF](https://arxiv.org/pdf/2610.31315v2)
- [System One models Are Not Better Rerankers](https://arxiv.org/abs/2610.32318) — 匹配六个Qwen骨干，在十个检索集合比较决策微调与重排微调。9B及以下重排微调更优，27B持平；决策模型校准优势依赖提问措辞，不能抵消较弱排序。 `评测` · [PDF](https://arxiv.org/pdf/2610.32318v1)
- [Measure Before You Train: Typed Decision Models vs. a Classical Baseline vs. a Generative LLM for Routing a Personal Multilingual Inbox](https://arxiv.org/abs/2610.32955) — 在231封个人邮件上，按线程交叉验证的线性分类器字段准确率领先，却忽略68封需动作邮件中的12封，Jev为3封。按代价选噪声阈值将分类器漏检降至4封。单用户标签、弱回复标签一致性及722封对抗抽样扩展限制了推广。 `评测` · [PDF](https://arxiv.org/pdf/2610.32955v2) · [代码](https://gitlab.com/federicolucca/foyer-measure/-/tree/v2)
- [Understanding Jev-Style System One Models: Does Structure Reduce Selection Bias?](https://arxiv.org/abs/2610.35826) — 在1700题、八次呈现中，Jev 1.13/1.14重排选项后损失27.0–27.8%的初始正确答案，固定顺序重测为8.8–9.2%。投票约增益一个百分点，一致答案仍常出错；系统配置与任务构成不同，不能据此作架构因果归因。 `评测` · [PDF](https://arxiv.org/pdf/2610.35826v3) · [代码](https://github.com/nick7nlp/Jev-Selection-Bias)
- [Benchmarking System One Models for Time-Series Decision Making: A Case Study of Jev](https://arxiv.org/abs/2610.33410) — 在时序分类及离散化预测中评测Jev 1.13.0。对部分显式时间模式的表现优于多种数值序列；一些数据集判别接近随机，评分排序与最终决策存在差距。 `评测` · [PDF](https://arxiv.org/pdf/2610.33410v1)
- [SHIFT-JEV: Certified Abstention and Gain-Gated Continual Adaptation for LLM-Based Decision Models under Distribution Shift](https://arxiv.org/abs/2610.34329) — 为开放LLM决策模型组合校准弃答、漂移监控与收益门控适配。分布偏移下校准改善，但认证阈值在部分偏移测试中仍超过目标风险，保守更新门控也可能损失准确率。 `评测` · [PDF](https://arxiv.org/pdf/2610.34329v1)
- [Do We Need an LLM to Know Why Sources Conflict? Decision Models for Knowledge-Conflict Typing in RAG](https://arxiv.org/abs/2610.36915) — 在RAG知识冲突分类中比较11个托管决策模型。按置信度升级可用较低账单成本接近更强LLM；是非分解降低准确率，不同模型对来源顺序的敏感度差异明显。 `评测` · [PDF](https://arxiv.org/pdf/2610.36915v1) · [代码](https://github.com/Parv17k/decision-models-conflict-typing)
- [Confidence Is Not a Promise: A Reference Audit of Typed Decision Models](https://arxiv.org/abs/2610.36311) — 审计Laya与Jev 1.13的选择性决策、校准迁移、噪声、漂移和解释。点估计阈值常无法达到承诺准确率；下界资格检验在可交换测试中有效，但语言与输入偏移破坏迁移。 `评测` · [PDF](https://arxiv.org/pdf/2610.36311v1)
- [MedJev: Evaluating Zero-Shot System-One Decision Making in Medicine](https://arxiv.org/abs/2610.36006) — 在医学知识及患者级任务评测开放System One模型。知识基准上的良好校准未迁移到所有患者预测；用50–200个标签拟合双参数局部再校准可降低报告的校准误差。 `评测` · [PDF](https://arxiv.org/pdf/2610.36006v1)
- [RoboJev: An Open Vision-Language Judge for Robot Success Detection](https://arxiv.org/abs/2610.33718) — 研究JEV-27B-VL的机器人专用适配与校准迁移，采用按来源施加的KL锚定。同输入比较改善同机器人准确率，但未证实未见域提升；前沿API比较使用更少帧。 `评测` · [PDF](https://arxiv.org/pdf/2610.33718v1)
- [Predicting What Answer Engines Cite: Open Decision Models, Rerankers and a Distilled 4B Student on Ten Engines under Controlled Retrieval](https://arxiv.org/abs/2610.38090) — 在受控检索下比较托管与开放决策模型、重排器及蒸馏学生。联合与逐段评分解释了学生和Jev的大部分差距；差异不显著并不证明等效。 `评测` · [PDF](https://arxiv.org/pdf/2610.38090v1)
- [Decision and System One models in rheumatology: accuracy and calibration on specialty-training examination questions and diagnostic case vignettes](https://arxiv.org/abs/2610.40318) — 比较决策模型在考试题与诊断病例中的表现。Jev高置信答案准确率由考试题的98.5%降至所选病例的84.6%，说明置信可靠性不会自动跨任务迁移。 `评测` · [PDF](https://arxiv.org/pdf/2610.40318v1)
- [The Company a Question Keeps: Auditing Open Jev-Style Models for Retrieval](https://arxiv.org/abs/2610.14631) — 在TREC派生状态上，通过配对改变问题集合、证据及候选资格审计七个开放Jev类模型。模式字段解释Nimble的问题集合翻转；提高数值精度后，Laya-typed的概率变化在所报精度下消失。 `评测` · [PDF](https://arxiv.org/pdf/2610.14631v1)
- [Does System One Transfer? Calibrated Typed-Decision Models, Label Budgets, and Translation for Indonesian Regional Languages](https://arxiv.org/abs/2610.14112) — 在印尼区域语言的情感与情绪任务上评估Jev和Laya-multilingual。翻译提高准确率，但稳定的ECE掩盖了错误排序能力下降；置信门控级联在本地标签、API成本与准确率之间取舍。 `评测` · [PDF](https://arxiv.org/pdf/2610.14112v1)
- [General Decision Models: Benchmarking and Insights Beyond Jev](https://arxiv.org/abs/2610.03935) — 提出双语JEVal基准及SII-Decision的推理到读出自蒸馏。局部决策效率不保证不确定性校准或多步可靠性；原始摘要报告长轨迹及群体汇总估计中的失效。 `评测` · [PDF](https://arxiv.org/pdf/2610.03935v2)
- [Beyond CLIP: Calibrated (Few-Shot) Defect Detection With System One Decision Models](https://arxiv.org/abs/2610.41199) — 在五个制造业案例中研究每类两张参考图的Jev/Clef-Flash决策、代理式描述优化及概率校准。摘要报告15个配置中13个Brier分数下降；校准划分和泛化性仍需全文核查。 `评测` · [PDF](https://arxiv.org/pdf/2610.41199v1)
- [EO-Jev: Decision Model for Earth Observation](https://arxiv.org/abs/2611.03371) — 评估d3-flash在30个地球观测设置中的准确性、校准与迁移，并进行低秩微调。摘要报告校准改善，同时指出定量感知、选项顺序和分布偏移问题；数据划分及不确定性仍待全文核查。 `评测` · [PDF](https://arxiv.org/pdf/2611.03371v1)
- [XDecideBench: Evaluating Typed Decision Models and Confidence Policies Across Languages](https://arxiv.org/abs/2611.01370) — 提出覆盖122种语言、88425段文本和153875个类型化问题的九组评测。排名随任务与语言变化；英语上校准的5%错误策略在德语、法语XNLI中超标。摘要区分准确率增益与基础模型错误被修正的比例。 `评测` · [PDF](https://arxiv.org/pdf/2611.01370v1)
- [Structured Clinical Memory as Context for Probabilistic Decision Models: A Synthetic Evaluation with Jev](https://arxiv.org/abs/2611.04101) — 在30个相同合成案例的120题配对Jev试验中加入理想化结构记忆。正确答案从108增至112（纠正5题、退化1题；精确McNemar p=0.219），概率评分改善；案例内聚类、未经独立审核的标签及未记录模型版本限制推断。 `评测` · [PDF](https://arxiv.org/pdf/2611.04101v1)
- [Cross-Primitive Consistency in Jev](https://arxiv.org/abs/2610.38623) — 提出PrimaCons跨问题类型一致性基准，以及冻结JevK5骨干上的残差校准器。摘要报告留一域评估下不一致性减少58.57%、准确率变化+2.97%；仓库表格也包含部分轴上的退化，所评骨干并非TypeSafe托管Jev。 `基准` · [PDF](https://arxiv.org/pdf/2610.38623v1) · [代码](https://github.com/67L1/PrimaCons-CRPR)
- [Presentation Sensitivity in Typed Decision Models for Subjective Text Evaluation](https://arxiv.org/abs/2611.06384) — 在六数据集9000个多标注样本上收集702000次判断，审计Jev、Clef Flash和Perplexity Decider。文本不变时，位置、背书和决策框架变化仍改变偏好，区分了重复性、呈现鲁棒性与人类一致性；详细全文审核待完成。 `评测` · [PDF](https://arxiv.org/pdf/2611.06384v1)
- [Label-Wording Augmentation in a Typed-Decision Encoder: Gains on Unfamiliar Words, Not on Abbreviations or Codes](https://arxiv.org/abs/2611.08439) — 两个307M Ru-Jev版本在陌生词决策上改善，却未推广到缩写或代码，且存在划分与训练计划混杂。作者后续审计发现无标签RuCoLA行被赋予虚构标签：清理后的发布验证切片上，v1.3准确率0.6886低于多数类基线0.7372；六任务共同验证结果不受该问题影响。 `评测` · [PDF](https://arxiv.org/pdf/2611.08439v1) · [代码](https://github.com/beskvladimir-create/ru-jev/tree/v1.3.0)
- [Fast Models, Slow Evidence: A Paired and Self-Audited Evaluation of System-1 Decision Models for LLM Agent Harnesses](https://arxiv.org/abs/2610.02267) — 配对审计Jev与Laya的7283个Agent框架案例及6640个稳健性变体。Jev在11类决策中领先9类，但两者零样本模型路由均未超过随机；补计成本、留出阈值及内容对照显著收窄部署结论。 `评测` · [PDF](https://arxiv.org/pdf/2610.02267v1)
- [Auditing System-1 Models on Biosecurity-Relevant Benchmarks: Calibration, Selective Prediction, and Permutation Instability in a Non-Generative Model](https://arxiv.org/abs/2609.30454) — 在6020道WMDP/LAB-Bench题目上审计校准、选择性预测与选项顺序稳定性。汇总ECE为0.034、错误识别AUROC为0.820，但任务间差异显著；循环轮换选项改变37.4%的WMDP-Cyber答案，多数不能由相同调用的波动解释。 `评测` · [PDF](https://arxiv.org/pdf/2609.30454v1)
- [Labels Override Definitions in Jev-Style Typed Decision Models](https://arxiv.org/abs/2610.02586) — 在11项任务及PolicyBench上检验开放决策模型遵循选项标签还是定义。双向修改提示渲染即可在不改权重时引入或消除标签偏差，把所测失效定位到接口渲染，而非必然归因于决策头。 `评测` · [PDF](https://arxiv.org/pdf/2610.02586v1)
- [Swap, Replicate, Read the Mass: A Protocol for Auditing Demographic Bias in System One Decision Models](https://arxiv.org/abs/2611.00496) — 在BBQ、CrowS-Pairs与SilverSpoon上，对12个模型及消融配置完成1638000次决策的人口属性偏差审计。交换选项揭示明显不稳定性，弃答可能掩盖与刻板印象一致的概率质量；置信度更易反映不稳定性而非偏差。 `评测` · [PDF](https://arxiv.org/pdf/2611.00496v1)
- [Do Multimodal Models Decide Consistently on Equivalent Optical Spectra?](https://arxiv.org/abs/2611.00428) — 用实测光谱的等价表格、图像及缺失证据检验模型一致性。仅改变表示便使同一模型准确率相差至多41个百分点；可回答的截断对照表明部分弃答收益来自截断捷径，向第二光谱领域的迁移有限。 `评测` · [PDF](https://arxiv.org/pdf/2611.00428v1)
- [Nudging Decision Models: Do Digital Nudges Steer Fast, Generation-Free AI Agents?](https://arxiv.org/abs/2611.09264) — 每模型600次购物运行中，Jev 1.13在默认项条件下选择目标商品的估计概率为99.9%，社会影响条件为82%。实验平衡商品身份和顺序，用贝叶斯模型处理同轮选择相关性。三模型研究未在相同条件下直接比较LLM Agent，也不构成认知机制证据。 `评测` · [PDF](https://arxiv.org/pdf/2611.09264v1) · [代码](https://anonymous.4open.science/r/nudging_decision_models-76C7/)
- [Same Facts, Different Remedy: Linguistic Profiling and Arbitrariness in LLM and System One Decisions](https://arxiv.org/abs/2611.08995) — 用旨在保留事实的投诉改写审计Jev和两个LLM。群体金钱补偿差距均在0.5个百分点内，但同一投诉的不同文风使2.6–6.3%的个体补偿决定改变。文风统一缩小部分群体差距，却未提高个体稳定性；审计模型指出部分改写仍改变事实。 `评测` · [PDF](https://arxiv.org/pdf/2611.08995v1)
- [Can the Confidence and Decisions of System 1 Models Be Trusted? An Explainability and Perturbation Audit of Jev-Style Decision Models](https://arxiv.org/abs/2611.12521) — 审计五个开放决策模型的校准、跨问题干扰与归因忠实性。提供方confidence是概率分布离散程度的统计量，并非经验正确率；小模型与较大模型对问题打包的敏感性明显不同。鲁棒性和归因收益限于所测任务与基线。 `评测` · [PDF](https://arxiv.org/pdf/2611.12521v1)
- [Beyond Ranking: Are Decision Models Calibrated Relevance Scorers?](https://arxiv.org/abs/2611.11480) — 用DL19拟合的Platt映射将Jev的DL21 Brier分数从0.213降至0.147，期望F1截断得到0.638，对比固定前十项0.506。但在四个BEIR领域上，平均Brier从0.197恶化至0.214。排序能力与同类任务校准迁移不能推出新领域概率可靠。 `评测` · [PDF](https://arxiv.org/pdf/2611.11480v1)
- [Evaluating Jev on Arabic: Comparing Decision Models and LLMs Across Arabic Tasks and Dialects](https://arxiv.org/abs/2611.10802) — 在43项阿拉伯语任务上比较67个系统。Jev 1.14平均指标为69.24，1.13为68.77，Gemma-4-31B为71.81；四个数据集的内容匹配方言相对标准语准确率差为−7.94至−0.35个百分点。总分排序不能建立通用方言鲁棒性排名或解释差距成因。 `评测` · [PDF](https://arxiv.org/pdf/2611.10802v1)
- [AbductionBench: Benchmarking Abductive Reasoning in Large Language Models](https://arxiv.org/abs/2611.10705) — 以27个数据集、十个领域组织溯因推理评测，区分最终答案、可观察证据使用及假设修订。Jev在紧凑证据上达到或超过小型LLM，但在长案例上落后；书面推理轨迹作为模型输出分析，不视为内部计算的忠实记录。 `评测` · [PDF](https://arxiv.org/pdf/2611.10705v1)
- [Track or Follow? A Jev-Compatible Multi-Agent Trading System When Web News Lags the Market](https://arxiv.org/abs/2611.10414) — 评估具有代码强制影响上界和决策溯源的类型化多Agent新闻阅读器。确认性LLM阅读器的事件窗口关联在新闻发表后明显减弱，且未增加相对纯代码特征的周尺度排序信息；托管Jev结果为描述性。决策卡将88%的成功攻击追溯至来源条目。 `评测` · [PDF](https://arxiv.org/pdf/2611.10414v1)
- [Recalibrating a Typed-Decision Model in an Afternoon: A Hands-On Recipe for Laya's Confidence Scores](https://arxiv.org/abs/2611.16499) — 在1,065条LLM标注的合成样本上，分桶温度把宏平均ECE从0.143降至随机折的0.073、整集合留出的0.099。10%错误门限覆盖46.3%，实测错误10.5%；原生分桶阈值效果接近，两者均未稳定达标。温度保持单题argmax，但不必保持不同样本的置信度排序。 `评测` · [PDF](https://arxiv.org/pdf/2611.16499v1)
- [SO-Arena: Benchmarking the Capability Spectrum and Reliability of System One Models](https://arxiv.org/abs/2611.15777) — 提出覆盖11个领域、含人工参考答案和沙箱交互任务的基准，评测21个开放及托管模型。将选项顺序稳定性、缺失正确答案识别与准确率分开考察；得分最高的System One模型在可靠性指标中仅列第七。 `评测 · 基准` · [PDF](https://arxiv.org/pdf/2611.15777v1)
- [Can Model Answer Probabilities Represent Survey Populations? Conditional Prediction and Joint Validity in Jev Survey Simulation](https://arxiv.org/abs/2611.15576) — 在五轮调查的20个二元问题上检验Jev答案概率能否保持总体特征。条件预测改善并不稳定保持联合分布，顺序模拟还受问题次序影响，揭示预测准确率与总体有效性的区别。 `评测` · [PDF](https://arxiv.org/pdf/2611.15576v1)
- [Is Jev a Good Multilingual Judge?](https://arxiv.org/abs/2611.14861) — 在四个具有人工标签、最多覆盖47种语言变体的基准上，评测Jev的二元、成对与分级评判能力。摘要报告多数任务性能有竞争力且成本更低，但知识核验较弱，低资源语言中错误接受更多。 `评测` · [PDF](https://arxiv.org/pdf/2611.14861v1)
- [Jetriever: Shifting Agent Memory Retrieval from Similarity to Utility](https://arxiv.org/abs/2611.21478) — Jetriever按Jev预测的用途对整个记忆池排序，而非按嵌入相似度检索。在125条InMind查询上报告84.8%的首位命中率；60题MemoryAgentBench样本得分55.4%，同题ReFind为44.3%。结论限定于这些样本及全池评分成本。 `评测` · [PDF](https://arxiv.org/pdf/2611.21478v1)
- [Train After You Measure: a Pre-Registered Learning Curve for Fine-Tuning Typed Decision Models on One User's Labels](https://arxiv.org/abs/2611.21393) — 预注册邮件实验用50–587条标签微调Tev1-0.8B/4B，固定135封测试邮件。4B模型在400标签时未达到预设的类型准确率三点优势，全部标签时才达到；逻辑回归在动作开关上始终更好。测试量小、种子波动限制了准确率差异的解释。 `评测` · [PDF](https://arxiv.org/pdf/2611.21393v1)
- [Do We Still Need Fine-Tuned Classifiers? Swapping Typed Decision Models into 24 ACL-Venue Papers](https://arxiv.org/abs/2611.20191) — TDM-Gauntlet沿用24篇ACL系列论文的划分、标签与指标，覆盖46个英文测试集。零样本Jev在12个集合达到原预测器水平；使用500条标签后，校准与提示搜索弥合差距的中位数为72%，报告的LoRA微调为97%。标注约定限制直接替换。 `基准 · 评测` · [PDF](https://arxiv.org/pdf/2611.20191v1)
- [An independent calibration check of three decision-model APIs: Gemini Decision 1, OpenAI Decisions (gpt-6-luna) and TypeSafe Jev 1.14](https://zenodo.org/records/24243017) — 预注册比较Jev 1.14、Gemini Decision 1与OpenAI Decisions：在经审计的MATH派生题目上，报告Jev Brier分数0.174，另两者为0.216与0.295。缺陷判断的模型排序随命题措辞改变。标签由语言模型审核，未经逐项人工复核，公开文本也可能与训练数据重叠。 `评测` · [PDF](https://zenodo.org/api/records/24243017/files/report.pdf/content)
- [Order-Blind, or Just Blind to the Test? Three Patterns of Position Bias in Decision-Model Judges](https://arxiv.org/abs/2612.34397) — 在RewardBench 2上以四种选项顺序测试七个决策模型。平均准确率接近仍掩盖约五分之一题目的选择变化；常规首尾偏好检验漏掉Jev的位置偏好，两种顺序概率平均可改善稳定性。 `评测` · [PDF](https://arxiv.org/pdf/2612.34397v1)
- [Benchmarking hosted and local System One models on regulated and sensitive text](https://arxiv.org/abs/2612.22646) — 在13个数据集、27,740条评分样本上比较Jev与七个本地模型。两个27B模型的汇总AUROC在报告不确定性内接近Jev，但阈值随数据集变化；29,738次重复请求中Jev有314次标签改变，本地模型保持稳定。 `评测` · [PDF](https://arxiv.org/pdf/2612.22646v1)
- [Decision Models Are Fast but Lenient Judges](https://arxiv.org/abs/2612.12159) — 发现多选题答对不等于能够可靠验错：在共同答对的97题上，Jev拒绝63.4%的错误回答，启用推理的对照达到93.7%。提供可信参考答案比改写提示更有效。 `评测` · [PDF](https://arxiv.org/pdf/2612.12159v1)
- [When Can You Trust a Jev Probability? Typed Decision Models as Measurements](https://arxiv.org/abs/2612.07552) — 研究监督与强化学习目标如何影响校准。温度缩放可改善校准，却未必恢复仅奖励正确率所损失的判错信息；加入Brier项可保留更多区分能力，但歧义和证据缺失仍造成过度自信。 `评测` · [PDF](https://arxiv.org/pdf/2612.07552v1)
- [From Confidence to Reliability: Error-Controlled Online LLM Judging with Adaptive JEV Cascades](https://arxiv.org/abs/2612.06384) — 结合在线置信度校准、自适应Jev级联和选择性人工反馈。在三个裁判基准上报告错误率低于5%、覆盖率83.5%至94.2%；理论误差界具有条件性且为渐近结论。 `方法 · 评测` · [PDF](https://arxiv.org/pdf/2612.06384v1)
- [A Second Look at System One: What Reranking Benchmarks Miss](https://arxiv.org/abs/2612.45640) — 审查Jev、Kev与Decider评测中的缺失相关性标注和提示词敏感性。缩小评分差距不能单独证明补标准确；任务措辞也会改变多跳证据排序。 `评测` · [PDF](https://arxiv.org/pdf/2612.45640v1)
- [Human-Readable Values Improve Hallucination Detection by Decision Models: A Pre-Specified Study of Tool-Result Formats for Reply Validation](https://arxiv.org/abs/2612.46346) — 在合成的正确与错误回复上测试64种工具结果格式。可读数值提高Jev校验准确率，并使用留出动作和应用评估；收益仍依赖植入错误的分布。 `评测` · [PDF](https://arxiv.org/pdf/2612.46346v1) · [代码](https://github.com/kofoworola/jev-format-study)
- [Selective Answer Replacement in Frozen Language Models](https://arxiv.org/abs/2612.48651) — 研究Jev在贪心回答与一次独立采样之间的选择。准确率提升伴随正确答案被误替换；开发集选出的替换边际未证明优于直接选择高分答案。 `评测` · [PDF](https://arxiv.org/pdf/2612.48651v1) · [代码](https://github.com/OVRLab/Granite-Jev---Improving-Small-Language-Models-with-Selective-Verification)
- [GainRank: Marginal-Gain Reranking for Deep-Research Agents](https://arxiv.org/abs/2612.49492) — 根据智能体已访问的证据重排候选。100题概念验证比较Jev与其他在线评审器；紧凑GainRank模型使用Qwen3.5-27B标签训练，并非蒸馏Jev输出。 `评测` · [PDF](https://arxiv.org/pdf/2612.49492v1)
- [MedJev-U: Uncertainty Guided Jev Paradigm for Typed Visual Judgment in Medical Segmentation](https://arxiv.org/abs/2612.44859) — 在专门训练的视觉决策模型中，利用候选分歧选择掩膜并估计质量分布。四个数据集上联合质量与合格概率判断，在匹配覆盖率下减少已接受掩膜的错误。 `评测` · [PDF](https://arxiv.org/pdf/2612.44859v1)
- [Which Bridges to Follow? Better Candidate Selection Fixes the Weak Step in Judged Multi-Hop Retrieval](https://zenodo.org/records/25817387) — 研究多跳检索扩展候选中哪些段落能送达评审器。作者报告小型学习选择器和无训练排序融合配合本地4B评审器可找回缺失证据；已核对原始摘要与仓库说明，全文仍待审。 `评测` · [PDF](https://zenodo.org/api/records/25817387/files/which-bridges-to-follow.pdf/content) · [代码](https://github.com/AlexLerman/which-bridges)
- [Retrieve, Expand, Decide: A Modular Design Framework for Long-Term Memory Access](https://arxiv.org/abs/2612.51072) — 将记忆访问拆为检索、扩展与决策。在相同候选池上，类型化评审器以更多输出段落换取更高证据完整率；移除桥接证据的受控实验显示Jev判断依赖其他段落。 `评测` · [PDF](https://arxiv.org/pdf/2612.51072v1)

**项目与技术资料**

- [sohithk10/jev-trace-evaluator](https://github.com/sohithk10/jev-trace-evaluator) — CLI trace evaluation with JEV, LangChain integration, security checks, and confidence-based review. `工具 · 评测`
- [lorenzofamiglini/calfram-bench](https://github.com/lorenzofamiglini/calfram-bench) — External calibration audit of Jev on 25 public benchmarks at natural prevalence using CalFram (ECE, ECI, Brier, log score), with contamination annotation, a GLiClass baseline and a cross-fitted recalibration study. `工具 · 评测`
- [andre-langchain/calibration-probe](https://github.com/andre-langchain/calibration-probe) — Does a System One model's confidence drop when the evidence cannot answer the question? Each question asked with and without an explicit insufficient_evidence abstain option (Jev, SemIf, Claude Sonnet 5 baseline). `工具`
- [SuperInstance/typesafe-quilts](https://github.com/SuperInstance/typesafe-quilts) — Zero-dependency System One calibration instrument live against jev-1.13.0. `工具`
- [pobooo/jev-dice](https://github.com/pobooo/jev-dice) — Does Jev play dice? Tests non-determinism and option-position bias on Choice, with and without a single correct answer. `工具`
- [Mazukriez/Jev-AI-Security-Architecture-](https://github.com/Mazukriez/Jev-AI-Security-Architecture-) — Security project using typed decisions. `工具 · 评测`
- [CodyQin/zh-decision-bench](https://github.com/CodyQin/zh-decision-bench) — First Chinese-language calibration benchmark for Jev-class System One decision models, asking not just whether the answer is right but whether the reported probabilities can be trusted. `工具 · 评测`
- [yanng981/system-one-benchmark](https://github.com/yanng981/system-one-benchmark) — Zero-shot accuracy, calibration (ECE) and latency of System One decision models (Jev 1.13, Kev-0.8B, Von 1.2, Laya English/multilingual/router, GLiNER2.5) put through one common Jev-style POST /v1/systemone contract with the same examples and typed questions. `工具 · 评测`
- [GautamTalksDev/jevbench](https://github.com/GautamTalksDev/jevbench) — Preregistered, bias-corrected test of whether Jev lowers its confidence where humans disagree. `工具`
- [zachlandes/jev-dialect-bias](https://github.com/zachlandes/jev-dialect-bias) — Reproduces Hofmann et al. (Nature 2024) dialect-prejudice probes on Jev. `工具`
- [xzx34/JevOut](https://github.com/xzx34/JevOut) — JevOut ('Natural Context Can Flip Decision Models'). `工具`
- [manankumarthakkar/jev-field-report](https://github.com/manankumarthakkar/jev-field-report) — Why eleven audits of one model report 44.7% to 95.9% accuracy and ECE 0.023 to 0.793. `工具 · 评测`
- [gazelle93/decision-models-under-pressure](https://github.com/gazelle93/decision-models-under-pressure) — Seven decision models compared as the same task gets harder three ways. `工具`
- [san3ncrypt3d/jev-security-prioritization](https://github.com/san3ncrypt3d/jev-security-prioritization) — Reproducible experiment: can TypeSafe's Jev decision model prioritize SCA and SAST findings from context? Frozen benchmark, 50k scale run, frontier-model comparison, raw data and blog. `工具 · 评测`
- [SupratimSircar05/jev-zig-cli](https://github.com/SupratimSircar05/jev-zig-cli) — Unofficial Jev-powered Zig terminal agent with deterministic policy gates and encrypted audit trails. `工具 · 评测`
- [JoasASantos/Raze](https://github.com/JoasASantos/Raze) — Offensive-security agent built on Raze, a System One model in the Jev family — turns target state into typed, calibrated judgments (exploitability, impact, novelty, next action) gated by deterministic validators. `工具`
- [manankumarthakkar/jev-escalation-gate](https://github.com/manankumarthakkar/jev-escalation-gate) — 检查负例构造如何影响决策门控的准确性与校准评测。 `工具`
- [BeyondModels/requirements-deep-agent](https://github.com/BeyondModels/requirements-deep-agent) — Security requirements analysis with JEV, LangChain Deep Agent review via LLM, and deterministic Python reporting. `工具`
- [pawarbi/jev-bias-audit](https://github.com/pawarbi/jev-bias-audit) — Counterfactual bias audit; on a value-laden binary question the first-listed option gains 0.37; BBQ 1,012 items 98.7% ambiguous / 96.5% disambiguated. `工具 · 评测`
- [brida-ai/reflexbench](https://github.com/brida-ai/reflexbench) — Harness reporting semantic accuracy, calibration, language consistency and option-order robustness separately on a frozen 111-case cohort. `工具`
- [gkastanis/d3code-calibration](https://github.com/gkastanis/d3code-calibration) — At stated 0.85 only 45% are yes; ranking holds up better than the number; calibration does not transfer across datasets. `工具`
- [ashp15205/decision-guard](https://github.com/ashp15205/decision-guard) — Security & calibration middleware for System 1 AI models like jev & laya. `工具`
- [intelliDean/reflexgate](https://github.com/intelliDean/reflexgate) — Ultra-fast, sub-100ms API & webhook guardrail and triage gateway powered by TypeSafe AI System One (Jev). Parallel 7-dimension speculative evaluation, deterministic policy router, zero-dependency SQLite audit trail, and automated outbound dispatch. `工具 · 评测 · 防御`
- [treadkex1/decision-model-security](https://github.com/treadkex1/decision-model-security) — Security research on typed-decision models (Jev/Kev). `工具 · 防御`
- [bismawy/pi-jev-eye](https://github.com/bismawy/pi-jev-eye) — Ultra-lean supervisor for Pi: zero-token regex guardrails, test verification tracking, and TypeSafe Jev semantic slop gate. `工具 · 防御`
- [4nt0ineb/typed-decision-bench](https://github.com/4nt0ineb/typed-decision-bench) — English vs French intents: Jev loses 1 point where others lose 4 to 8; ECE 0.07 EN, 0.06 FR. `工具`
- [ArmanJR/Jev-Persian-Benchmark](https://github.com/ArmanJR/Jev-Persian-Benchmark) — 480 authored Persian (Farsi + Finglish) questions. `工具 · 评测`
- [ringzerosec/jev-runtime-security](https://github.com/ringzerosec/jev-runtime-security) — Security project using typed decisions. `工具 · 评测`
- [cmd-siri-bot/llm-gateway](https://github.com/cmd-siri-bot/llm-gateway) — A Jev-powered request router: one parallel call triages every query for security risk, intent, and complexity, then routes it to a cheap model, an escalation tier, or blocks it outright. `工具`
- [altanapps/security-sandbox-jev](https://github.com/altanapps/security-sandbox-jev) — Security project using typed decisions. `工具 · 评测`
- [123Satyajeet123/jev-wide](https://github.com/123Satyajeet123/jev-wide) — Measures Jev's behavior when ranking/reranking beyond its per-call limits. `工具`
- [turenlabs/jast](https://github.com/turenlabs/jast) — JAST is an experimental SAST (static application security testing) desktop app that uses TypeSafe AI's Jev System One model. `工具 · 评测`
- [FlorianRiquelme/jev-kit](https://github.com/FlorianRiquelme/jev-kit) — Typed client + benchmark harness for Jev; the shipped example run against 15 real-project fixtures gets 81.7% overall accuracy but shows one question ('needs_human', an indirect compound judgment) scoring 46.7% - worse than a coin flip - which the harness itself flags. `工具 · 评测 · 基准`
- [ItBayMax/typesafe-ai-jev-example](https://github.com/ItBayMax/typesafe-ai-jev-example) — Comparing hand-authored mock probabilities to 28 real Jev calls. `工具`
- [erendikmenn/jev-rag-benchmark](https://github.com/erendikmenn/jev-rag-benchmark) — Jev vs Cohere Rerank 3.5 as a RAG reranker on 1,044 Turkish XQuAD questions; both recover the identical number of gold passages into top-5, with Jev 60.6% cheaper, but a candidate-order permutation audit shows real sensitivity (mean Spearman 0.262). `工具 · 评测`
- [colinmcnamara/jev-first-look](https://github.com/colinmcnamara/jev-first-look) — First-look at Jev: reproduces vendor jaggedness examples exactly, finds P(x)+P(not x) sums 0.93-1.19 over 20 negation pairs, and measures ECE ~0.09 on SST-2/AG News, comparable to a self-hosted Qwen 27B baseline that is 1.8-4.5x slower. `工具`
- [yakubmurcek/should-i-jev](https://github.com/yakubmurcek/should-i-jev) — Recorded Jev answers matched hand-authored expectations only 6/27 at first. `工具`
- [priorbench/jev](https://github.com/priorbench/jev) — Pre-registered independent evaluation of Jev (5,721 calls, 21 experiments). `工具 · 评测`
- [sshariqali/jev-abstentionbench](https://github.com/sshariqali/jev-abstentionbench) — Runs Meta's AbstentionBench against Jev and compares to 20 published 2025 LLM systems. `工具`
- [Running-Dolphins/jev-bench](https://github.com/Running-Dolphins/jev-bench) — Calibration/accuracy benchmark of Jev on 12 public classification tasks (500 ex each); reliability tables show over/under-confidence varies sharply by task (e.g. banking77 0.9-1.0 band: stated 0.98, actual 0.90). `工具 · 评测`
- [tfolkman/jev-village](https://github.com/tfolkman/jev-village) — Life-sim of 60 villagers decided by live Jev: ~109x cheaper than a simulated frontier LLM, but wording of criteria flipped correct behavior entirely. `工具`
- [scienthoon/jev-ood-calibration](https://github.com/scienthoon/jev-ood-calibration) — 审计 3,721 条公开基准样本与 900 条合成决策；校准随问题类型变化，拟合温度对零概率处理敏感。 `工具 · 评测`
- [phuryn/experiments](https://github.com/phuryn/experiments) — Hardens TypeSafe's own invoice showcase to 50 documents. `工具 · 评测`
- [BhavinM/jev-policy-engine](https://github.com/BhavinM/jev-policy-engine) — Jev Policy Engine is the first universal Policy-as-Code SDK built for TypeSafe AI's Jev System One model. It allows RevOps, DevOps, and Security teams to define strict, deterministic AI governance rules in YAML, and execute them at high speed. `工具`
- [yodablocks/duckdb-jev](https://github.com/yodablocks/duckdb-jev) — DuckDB extension gating semantic SQL functions on Jev's calibration. `工具`
- [danielgshea/jev-as-a-judge](https://github.com/danielgshea/jev-as-a-judge) — Compares Jev, GPT-5.6 Luna/Terra and Claude Sonnet 4.6 as agent-eval judges on accuracy, repeat-score variance, cost and latency. `工具`
- [raulahumada/security-jev](https://github.com/raulahumada/security-jev) — Security project using typed decisions. `工具 · 评测`
- [Maxi91f/jev_testing](https://github.com/Maxi91f/jev_testing) — Exploratory failure analysis of jev-1.13.0 from 17 to 18 September 2026. `工具`
- [jourdanlabs/assay-001](https://github.com/jourdanlabs/assay-001) — Calibration audit: Jev's chosen-option probabilities are calibrated on CLINC150 (ECE 0.0204) but overconfident on Banking77 (ECE 0.0936), with zero type errors across 8,576 responses. `工具 · 评测`
- [wondertwins/jev-benchmark](https://github.com/wondertwins/jev-benchmark) — Two capability-boundary probes on Jev: chess (worse-than-random from a raw FEN board, ~950 Elo once given hand-computed tactical facts) and NPC-addressee detection (F1 0.96 clean text, 0.93 noisy speech-to-text). `工具 · 评测`
- [can-you-trust-jev-confidence](https://anth.us/blog/can-you-trust-jev-confidence) — Calibration by question type on 8,801 labeled sentiment examples: Noul stated 79.0% vs 72.3% actual, Choice 91.4% vs 76.1%; the 50 to 95% confidence band was only 50 to 57% correct. `分析`
- [finnhll/jev-eval](https://github.com/finnhll/jev-eval) — 282-trial harness testing Jev's documented claims via OpenRouter. `工具`
- [AHTOOOXA/jev-cyrillic-audit](https://github.com/AHTOOOXA/jev-cyrillic-audit) — Jev's accuracy and calibration in Russian vs English on XNLI (n=600 paired). `工具 · 评测`
- [simonmesmith/jev-bbq-experiment](https://github.com/simonmesmith/jev-bbq-experiment) — Jev answers all 58,492 public BBQ bias-benchmark questions at 97.28% accuracy (99.96% on ambiguous, 94.60% on informative), with position-reversal changing only 1/484 paired answers. `工具 · 评测`
- [meetr1912/jev-arena](https://github.com/meetr1912/jev-arena) — Calibration arena posing questions with analytically known ground-truth probabilities. `工具`
- [yodablocks/jev-orderby-bench](https://github.com/yodablocks/jev-orderby-bench) — Measures whether ORDER BY over a Jev probability gives a defensible sort. `工具 · 防御`
- [bro789/typed-decision-coherence](https://github.com/bro789/typed-decision-coherence) — 提供测试类型化决策模型概率一致性的数据与分析代码。 `工具`
- [TakumiNoguchi2004/jev-noul-vs-choice](https://github.com/TakumiNoguchi2004/jev-noul-vs-choice) — Root-causes a known Jev miscalibration (fair-die "choice" collapses to ~77% confidence on one face) and shows it is specific to the Choice primitive. `工具`
- [KantaHayashiAI/jev-does-not-play-dice](https://github.com/KantaHayashiAI/jev-does-not-play-dice) — Jev assigns 82.9% mean probability to its chosen option on a fair 6-sided die (true rate 16.7%) while accuracy stays near chance (19.0%), showing reported probabilities do not reflect known uncertainty. `工具`
- [etsabary/jev-deterministic-benchmark](https://github.com/etsabary/jev-deterministic-benchmark) — 测试多类推理任务中的重复决策，包括状态更新与精确计数。 `工具 · 评测`
- [scarif-labs/jev-software-decision-benchmark](https://github.com/scarif-labs/jev-software-decision-benchmark) — Independent AUROC study of Jev vs DeepSeek Flash and static rules for dependency-update auto-merge decisions. `工具 · 评测`
- [Adilmp/does-jev-confidence-mean-anything](https://github.com/Adilmp/does-jev-confidence-mean-anything) — Audits Jev's stated confidence against human-annotated ground truth (civil_comments) rather than another model's opinion. `工具 · 评测`
- [typesafe-jev-typed-decision-model-calibration-decompo](https://beri.net/article/typesafe-jev-typed-decision-model-calibration-decompo) — Pulls together the phishing study (62.6% as one question, 95.0% decomposed into five) and the 900-ticket OOD calibration test (ECE 0.107, 4.4x the noise floor). `分析`
- [rssr25/sys1bench](https://github.com/rssr25/sys1bench) — Pip-installable benchmark suite (suites A-I) running Jev 1.13.0 and Laya 0.3.4 on identical generated manifests (n=500), measuring calibration, wording sensitivity, and cost/latency scaling. `工具 · 评测 · 基准`
- [yuvrajrox/laya-jev-eval](https://github.com/yuvrajrox/laya-jev-eval) — Byte-identical-prompt bake-off of Laya vs Jev on email-intent classification. `工具`
- [kobashi/jev-playground](https://github.com/kobashi/jev-playground) — 研究输入编码和任务歧义如何影响 Jev 对音乐片段的判断。 `工具`
- [DddGgXuoLlL](https://www.threads.com/@ebrain.lab/post/DddGgXuoLlL) — 40 Korean sentences: 40/40 when sent one per call, matching Claude Opus at about 1/24 the cost; 62% when the whole document went in one call. `分析`
- [ajanm007/jevrag](https://github.com/ajanm007/jevrag) — Calibration-first evaluation of Jev across five RAG mid-pipeline decisions. `工具 · 评测`
- [UgurcanAkkok/yks-bench](https://github.com/UgurcanAkkok/yks-bench) — Jev on the 2026 Turkish university entrance exam (593 text-only questions, contamination-free). `工具`
- [jjd-lab/jev-synthetic-survey](https://github.com/jjd-lab/jev-synthetic-survey) — Jev vs GPT-4.1 as synthetic survey respondents on Twin-2K-500. `工具`
- [rubinagentagi-tech/jev-heart-risk-bench](https://github.com/rubinagentagi-tech/jev-heart-risk-bench) — Jev scored on 5,000 real CDC heart-risk survey respondents vs logistic regression, a chat LLM, and base rate; Jev's AUC trails a chat LLM (0.7725 vs 0.7935) and its stated probabilities are badly miscalibrated (Brier skill -1.315). `工具`
- [copyleftdev/jev-labs](https://github.com/copyleftdev/jev-labs) — TLA+-verified pharmacy-decision consensus kernel wrapping Jev. `工具 · 评测`
- [RINNECODER/jev-behavior-study](https://github.com/RINNECODER/jev-behavior-study) — 11,621-request field guide to Jev 1.13.0: arithmetic accuracy 88.0% when the correct option is listed first vs 57.4% when last, and a single wording change moved travel-choice accuracy from 0/20 to 20/20. `工具`
- [system-one-models-jev](https://www.datacamp.com/blog/system-one-models-jev) — 500/500 agreement with a human oracle across repeated runs. `分析`
- [gordan-code/jev-entropy-gate](https://github.com/gordan-code/jev-entropy-gate) — Code-migration triage tool found rewriting a task's phrasing alone flipped the same code site from "auto" (0.81, deterministic) to "manual" (0.50, judgment) with no code change. `工具`
- [mahlernim/jev-korean-benchmark](https://github.com/mahlernim/jev-korean-benchmark) — 100-question-per-cell sample check of Jev in Korean vs English and vs GPT-5.6 Luna. `工具 · 评测`
- [Selmar/typesafe-jev-calibrate-for-code-review](https://github.com/Selmar/typesafe-jev-calibrate-for-code-review) — Two days calibrating Jev as a C# code reviewer. `工具`
- [ElshinQ/jevaluate](https://github.com/ElshinQ/jevaluate) — Jev integration notes: 60 multilingual routing phrases show 0 confidently-wrong answers (all misses flagged low-confidence), splitting one decision into 3 questions destroys calibration (0.55/0.42 vs merged 1.00), and Jev drives a QA walk 6.9-13.8x cheaper than a vision model. `工具 · 评测`
- [smkrv/jev-calibrate](https://github.com/smkrv/jev-calibrate) — CLI that grades whether a Jev question's answers are usable against labels. `工具`
- [Zaious/jev-capability-atlas](https://github.com/Zaious/jev-capability-atlas) — Bilingual capability atlas synthesizing own tests and third-party benchmarks into an axis of "signal-sufficient vs needs-external-knowledge". `工具 · 评测`
- [jujumilk3/jev-calibration-audit](https://github.com/jujumilk3/jev-calibration-audit) — API-only audit: removing the abstain option collapses accuracy from 0.950 to 0.000 and ECE from 0.023 to 0.793; option order, batching and Korean-language instructions show negligible effect. `工具 · 评测`
- [pycodinglec/jev-csat-math-probe](https://github.com/pycodinglec/jev-csat-math-probe) — Three Korean CSAT math problems used to probe where Jev stops working as a reasoner and works only as a typed decision model. `工具`
- [scd13150/jev-field-notes](https://github.com/scd13150/jev-field-notes) — Multi-domain measurement project (fighting game, TTS, SVG geometry) plus an 8,000-call empirical boundary study. `工具`
- [yubol-bobo/jev-as-a-judge](https://github.com/yubol-bobo/jev-as-a-judge) — Public research artifact. `工具`
- [zhengbangbo/structured-decision-bench](https://github.com/zhengbangbo/structured-decision-bench) — 比较 Jev、Qwen 和 Laya 的重复类型化决策及推理延迟。 `工具`
- [nikkoxgonzales/jev-certify](https://github.com/nikkoxgonzales/jev-certify) — Applies conformal prediction and prediction-powered inference to Jev's intent-routing confidence on CLINC150. `工具`
- [sumleo/RLCDAlignBench](https://github.com/sumleo/RLCDAlignBench) — 提供使用 RLCD 模型检测 AI 对齐失败的基准与代码。 `工具`
- [marcosmartinez/jev-acento](https://github.com/marcosmartinez/jev-acento) — Spanish-language audit: swapping only the input text from English to Spanish costs Jev 3.0-6.4pp accuracy and roughly doubles calibration error on the hardest two of four datasets; writing instructions in Spanish does not help. `工具 · 评测`
- [TomRichner/can-jev-bayes](https://github.com/TomRichner/can-jev-bayes) — Tests Jev on multi-armed bandit sequential decision-making against Bayesian baselines (Thompson sampling, Bayes-UCB). `工具`
- [JLegends/opencode-jev-compaction](https://github.com/JLegends/opencode-jev-compaction) — Context-compaction plugin found noul-style judgments unreliable on subjective questions (0.996 on hard facts vs 0.003-0.28 on judgment calls) and that a statement and its negation both scored ~0.95 with noul, fixed by switching to explicit-criteria choice questions. `工具`
- [SYED-M-HUSSAIN/jev-experimental](https://github.com/SYED-M-HUSSAIN/jev-experimental) — Test suite on jev-1.13 covering capability limits, meaning-vs-wording, accuracy/calibration and consistency. `工具 · 评测`
- [TypeSafe · confidence](https://docs.typesafe.ai/confidence.md) — 明确Choice置信度为(n×最高概率−1)/(n−1)，Score置信度基于距最可能等级的距离。置信度概括返回分布，并非实测正确率；固定选项数时它不提供独立于最高概率的新证据，不同选项数的阈值需分别解释。 `文档`
- [nyarlathoteppppp/pi-heed](https://github.com/nyarlathoteppppp/pi-heed) — Runtime rule-enforcement layer for a coding agent that uses Jev for narrow judgments. `工具 · 评测 · 防御`
- [PavelRavvich/jev-bench](https://github.com/PavelRavvich/jev-bench) — 从准确性、校准、延迟与成本评测 Jev 和 LLM。 `工具`
- [consistency_choice_cookbook](https://docs.typesafe.ai/cookbooks/consistency_choice_cookbook) — 官方重复性试验：40个边界案例、8个Choice问题、七组模型/设置、每组15次重复。成对概率差对均匀加权阈值上的分歧积分；Jev 1.14每例最不稳定决策的均值为4.0%，最差案例为6.7%。该指标测重复性，不测正确性。 `文档`
- [RastislavDujava/jev-classification-prompting](https://github.com/RastislavDujava/jev-classification-prompting) — Nine prompt-engineering ablations on jev-1.13.0. `工具`
- [wotai-dev/typesafe-jev-tools](https://github.com/wotai-dev/typesafe-jev-tools) — Claude Code hook that judges whether code needs a model at all. `工具 · 评测`
- [meetr1912/jev-vickrey](https://github.com/meetr1912/jev-vickrey) — A sealed-bid auction simulator finds live TypeSafe Jev under-confident on value-threshold probes (ECE 0.1321, Brier 0.1391 vs a perfectly-calibrated oracle's 0.0132/0.0559), causing it to overbid and lose money in second-price auctions. `工具`
- [consistency_noul_cookbook](https://docs.typesafe.ai/cookbooks/consistency_noul_cookbook) — 官方重复性试验：40个边界案例、14个Noul问题、七组模型/设置、每组15次重复。成对概率差对均匀加权阈值上的分歧积分；Jev 1.14每例最不稳定决策的均值为3.8%，最差案例为8.4%。该指标测重复性，不测正确性。 `文档`
- [vianaR25/jev-vs-ml](https://github.com/vianaR25/jev-vs-ml) — Jev and Laya (zero-shot) vs classic trained ML on three Kaggle datasets. `工具`
- [SamuelSacco/jev-exploration](https://github.com/SamuelSacco/jev-exploration) — Evidence-ledger meta-analysis recomputing every published Jev ECE against its sampling noise floor, plus original experiments. `工具 · 评测`
- [Tsagaanbayr1/jev-tetris](https://github.com/Tsagaanbayr1/jev-tetris) — Jev can't judge a Tetris board from raw text (0.71 confidence on the worst option) but ranks well when given computed outcome features instead. `工具`
- [a-first-look-at-typesafes-jev](https://lindfors.no/blog/a-first-look-at-typesafes-jev) — 24 Norwegian public-hearing documents: stance 20/24 correct, 97% agreement with a reference model at 0.7 to 0.9 confidence; a stricter question wording worsened ECE from 0.040 to 0.116. `分析`
- [TypeSafe · Model jaggedness](https://docs.typesafe.ai/model-jaggedness.md) — 记录官方观察到的局限，包括字面理解、算术和日期不可靠、间接推理、干扰上下文、对抗内容与Choice选项顺序敏感。建议确定性计算交给代码，并测试具体集成；这些定性建议不构成经过测量的鲁棒性保证。 `文档`
- [AnthusAI/Jev-Calibration](https://github.com/AnthusAI/Jev-Calibration) — Calibration study on 8,801 labeled sentiment examples: Jev's raw Noul/Choice probabilities are overconfident (ECE 0.117 for Noul-as-P(positive), worse for Choice), isotonic regression cuts ECE to 0.008, and calibrated Jev beats Llama 3.1-8B at separating right from wrong answers. `工具`
- [eggmasonvalue/jev-takes-mauboussin](https://github.com/eggmasonvalue/jev-takes-mauboussin) — Ran jev-latest through Mauboussin's 50-question human calibration quiz. `工具`
- [WanLanglin/jev-skills](https://github.com/WanLanglin/jev-skills) — Coding-agent skill pack measuring Jev's own calibration. `工具`
- [simonmesmith/jev-probability-experiment](https://github.com/simonmesmith/jev-probability-experiment) — Tested jev-1.13.0 on 68 probability problems (coins, dice, cards); Noul gives the closest probability estimate (MAE 5.56pp) vs outcome-Choice (MAE 21.14pp); numerical-answer Choice got 60/60 correct when the answer was an offered option. `工具 · 评测`
- [pozapas/jev-calibrated-narrative-coding](https://github.com/pozapas/jev-calibrated-narrative-coding) — Research code for 'Calibrated Decisions at Scale'. `工具 · 评测`
- [TypeSafe · confidence-routing](https://docs.typesafe.ai/patterns/confidence-routing.md) — 先按分布置信度、再按严重程度路由Score答案。相邻等级之间的概率分裂可能保留高置信度，却跨越动作边界；对边界敏感的决策应检查相应等级概率，示例阈值不构成经过校准的风险保证。 `文档`
- [orq-ai/jev-judge](https://github.com/orq-ai/jev-judge) — Judge-repeatability study scoring 12 frozen agent-run cases 100x each. `工具`
- [cx295410-dot/jev-biomedical-evidence-screening](https://github.com/cx295410-dot/jev-biomedical-evidence-screening) — Frozen Jev predictions scored for discrimination, calibration and high-recall screening workload on SYNERGY systematic-review data. `工具`
- [jev-poker](https://backnotprop.com/blog/jev-poker) — 30 solver-checked poker spots: matched the solver 63% of the time, 15 to 30 point probability swings from relabelling the same hand, bet into a made flush 16 of 16 times. `分析`
- [2100463318209048850](https://x.com/i/article/2100463318209048850) — 544 legal documents, 109 labelled yes/no judgments. `分析`
- [RcyuH/Jev_brainrot](https://github.com/RcyuH/Jev_brainrot) — 提供路由条件校准复现流程，含 bootstrap、多重检验控制与数据去重差异记录；流程实现不等于复现结果。 `评测 · 工具`
- [mustafasemi-ai/jevlike](https://github.com/mustafasemi-ai/jevlike) — 用 Qwen3-1.7B 决策复现模型检验分布漂移下的校准；结果针对该开放复现，不等同于托管 Jev。 `评测`
- [maanik-chandela/Jev-decision-control](https://github.com/maanik-chandela/Jev-decision-control) — 研究概率驱动的回答、转交和拒答控制；当前仅有 50 例手工试验，尚未验证分布漂移鲁棒性。 `评测`
- [B-Deforce/jev-clef-calibration](https://github.com/B-Deforce/jev-clef-calibration) — 在匹配的情感与脱敏短信样本上比较 Jev、Clef 概率并做配对 bootstrap；代码可复现流程，不能冻结托管输出。 `评测 · 工具`
- [gbesse/jev-decisionops](https://github.com/gbesse/jev-decisionops) — 为 Jev 兼容接口提供校准评测、回归检查和响应校验网关；公开 alpha 工具本身不证明模型准确率。 `工具 · 评测`
- [gbesse/jev-banc-francais](https://github.com/gbesse/jev-banc-francais) — 为法语案例计算类型化决策的准确率、覆盖率与 Brier 分数；内置演示使用合成概率，不是实测 Jev 输出。 `工具 · 评测`
- [MohitSV/jev-calibration-audit](https://github.com/MohitSV/jev-calibration-audit) — 发布 Jev 与三种开放决策模型的精确概率探针、人类分歧评测及原始响应。 `工具 · 评测`
- [ElyasMoshirpanahi/surety](https://github.com/ElyasMoshirpanahi/surety) — 通过固定网格二项检验与 Bonferroni 校正选择自动化阈值，并为 Jev 兼容模型记录决策、监测漂移。 `工具 · 评测`
- [fstandhartinger/jevbench](https://github.com/fstandhartinger/jevbench) — 通过版本化评分及公开／封闭划分，评测类型化决策准确率、校准、时延和建模成本。 `基准 · 评测`
- [hshicalu/jev-selective-prediction](https://github.com/hshicalu/jev-selective-prediction) — 在日语 JNLI 测试开发集冻结的置信度阈值；接受集准确率为 88.64% 和 93.84%，未达到预定 90% 和 95% 目标。 `评测`
- [gshrutha/jev-hybrid-calibration](https://github.com/gshrutha/jev-hybrid-calibration) — 结合分类型温度缩放、Jev 概率与工单字段训练混合分类器；300 张合成工单的五折评测中，优先级准确率从 43.0% 升至 74.3%。 `评测`
- [sbayer2/crowd-calibration](https://github.com/sbayer2/crowd-calibration) — 对照市场价格与已结算结果检验 Jev 概率；在 1,125 个市场的审计中，控制预测极端程度后，作者报告的不确定性与错误关联基本消失。 `评测`
- [TrustifAI/typed_evals](https://github.com/TrustifAI/typed_evals) — 提供类型化评测、可选的人类标签校准和执行前工具检查；TRIVIA+实验改善概率校准，未显示检测排序能力提升。 `工具 · 评测`
- [etsabary/jev-1.14-comparison-benchmark](https://github.com/etsabary/jev-1.14-comparison-benchmark) — 在1,136道文本决策题上比较22项服务，按事后格式规则排名19项；Jev 1.14得分81.8%，题目相关性、私有答案键与服务路由差异限制结论。 `基准 · 评测`
- [etsabary/visual-decision-benchmark](https://github.com/etsabary/visual-decision-benchmark) — 以固定输入和首次尝试计分测试五项服务的200道图像决策题；Jev 1.14得分70.5%，私有答案键和探索性置信阈值限制复现与推广。 `基准 · 评测`
- [bomliu/decision-drift](https://github.com/bomliu/decision-drift) — 用固定探针追踪重复调用、版本变化、改写与顺序敏感性，分别报告重复噪声和服务商效应；私有标签及启发式不稳定性指数限制复现与解释。 `工具 · 评测`
- [n9omi/jev-calibration-audit](https://github.com/n9omi/jev-calibration-audit) — 实现基于EIA石油周报的审计：精确派生标签、配对概率指标与前向折二分类再校准。仓库尚无真实服务结果，并显式标记合成运行。 `工具 · 评测`
- [agentscope-ai/HarnessJevBench](https://github.com/agentscope-ai/HarnessJevBench) — 用29类场景的325个公开任务评估Jev类模型在Agent控制点的决策，分别报告按任务平均的准确率与参考分布距离；构建中的模型反馈、同源题族及缺少隐藏测试集限制泛化解释。 `基准 · 评测`
- [TypeSafe · Verifying LLM answers against their source](https://docs.typesafe.ai/cookbooks/verify_llm_outputs.md) — 以可回答性、拒答及来源支持三个Noul问题检查1000条MuSiQue答案。风险<0.2时放行727条，模型判定准确率95.7%；拦下115个错误中的84个，也拦下189个正确答案。标签来自模型，且100条评测样本参与问题选择，限制了示例结论。 修订教程默认使用已发布缓存答案，并将模型名称纳入调用缓存输入。 `文档`
- [Does Jev Speak Portuguese?](https://github.com/md-augustolinhares/jev-polyglot) — 以固定Jev 1.16评估葡英配对Agent决策，并追加标签语言交叉测试。公开记录复算得到PT/PT 95.4%、EN/EN 94.3%；小型合成样本中的配对差异不显著，不能据此证明语言等效或通用护栏安全。 `评测 · 基准 · 数据集`
- [System One Playground](https://github.com/jeffclimbsbikes/system-one-playground) — 统一比较本地与托管决策引擎的准确率、校准、延迟及内存，包含提示注入检测。公开的2026年9月结果使用旧版本本地模型，未包含Jev实测；当前支持的引擎不能视为已重新评测。 `工具 · 评测 · 基准`

（另见：[LLM2Jev](https://arxiv.org/abs/2610.02076) · [HydroJEV](https://arxiv.org/abs/2610.02048) · [Jev-IDS](https://arxiv.org/abs/2610.01079) · [OpenJev-RLCD](https://arxiv.org/abs/2609.38850) · [kanari-decision-bench](https://github.com/takzen/kanari-decision-bench) · [Decision Gates](https://arxiv.org/abs/2610.00346) · [Persona & Language](https://arxiv.org/abs/2609.36399) · [Argument & Letterhead](https://arxiv.org/abs/2609.35286) · [Trace Security](https://arxiv.org/abs/2609.34862) · [Selection vs Extraction](https://arxiv.org/abs/2609.34227) · [Video Anomaly Readouts](https://arxiv.org/abs/2609.34180) · [jev-secret-guard](https://github.com/BasmaAbouzied0/jev-secret-guard) · [5G Control Gates](https://arxiv.org/abs/2609.33689) · [Agent Security Decisions](https://arxiv.org/abs/2609.33401) · [jevsec](https://github.com/s3m3y4z4/jevsec) · [Authorization Boundary](https://zenodo.org/records/22952571) · [jev-security-playground](https://github.com/jeremymungai/jev-security-playground) · [lisa](https://github.com/turenlabs/lisa) · [jevgate-action](https://github.com/Tech-Byte-Frontier/jevgate-action) · [Immune-Harness](https://github.com/Jalil-g/Immune-Harness) · [JevAdvBench](https://arxiv.org/abs/2609.31142) · [LAVOIR](https://arxiv.org/abs/2609.30706) · [daf-jev](https://zenodo.org/records/22921974) · [jev-sec-audit](https://github.com/DhanushNehru/jev-sec-audit) · [jev-mail-safety-lab](https://github.com/JKasteele/jev-mail-safety-lab) · [REFLEX](https://arxiv.org/abs/2609.26532) · [jevnav](https://github.com/dtduc-git/jevnav) · [jev-skill-router](https://github.com/aleksvega/jev-skill-router) · [jagged](https://github.com/zkousama/jagged) · [system1-system2](https://github.com/Iskandeur/system1-system2) · [CallScreenBench](https://arxiv.org/abs/2609.23959) · [jevshield](https://github.com/lgy1027/jevshield) · [jev-field-tests](https://github.com/fly2abhishek/jev-field-tests) · [jev-decision-benchmarks](https://github.com/baibizhe/jev-decision-benchmarks) · [Jcyber](https://github.com/undeemed/Jcyber) · [yolo-shell](https://github.com/riz007/yolo-shell) · [jev-evaluation](https://github.com/willkelly/jev-evaluation) · [jev-loan-identity-benchmark](https://github.com/KiishiAD/jev-loan-identity-benchmark) · [jev-rcos-study](https://github.com/Foshowithit/jev-rcos-study) · [jev-shield](https://github.com/caiovicentino/jev-shield) · [jev-benchmark](https://github.com/themsquared/jev-benchmark) · [jev-sec-bench](https://github.com/Gaurav-Gosain/jev-sec-bench) · [Phoenix-MCP](https://github.com/leecaochang/Phoenix-MCP) · [typesafe-jev-pre-registered-test](https://primeline.cc/blog/typesafe-jev-pre-registered-test) · [companies-are-putting-jev-in-charge-of-ai-age](https://venturebeat.com/security/companies-are-putting-jev-in-charge-of-ai-age) · [jev-audit](https://github.com/phuthuycoding/jev-audit) · [browser-jev](https://github.com/DowLucas/browser-jev) · [jev-transaction-guard](https://github.com/finrod21/jev-transaction-guard) · [jev-bias-bench](https://github.com/Fox-Islam/jev-bias-bench) · [jev-typesafe-system-one-model-benchmark-2026](https://thoughts.jock.pl/p/jev-typesafe-system-one-model-benchmark-2026) · [typesafe-ai-test](https://github.com/dopeCape/typesafe-ai-test) · [jev-sort](https://github.com/heddendorp/jev-sort) · [openpoke-meets-jev](https://github.com/0xshin0221/openpoke-meets-jev) · [jev-vs-sovereign-benchmark](https://github.com/azterizm/jev-vs-sovereign-benchmark) · [jevfuzz](https://github.com/yottayoshida/jevfuzz) · [COGNIT-Guard](https://arxiv.org/abs/2609.33671) · [OmniMed-Jev](https://arxiv.org/abs/2610.00381) · [AnyJev](https://arxiv.org/abs/2610.00831) · [Canopy-Jev-27B](https://huggingface.co/Camellia86/Canopy-Jev-27B) · [Archai JEV Italian](https://huggingface.co/nickprock/archai-jev-zagreus-0.4b-ita) · [RSI-Jev v5.0-VL 3B](https://huggingface.co/shgao/rsi-jev-v5.0-vl-3b) · [Tron-1B](https://zenodo.org/records/23066522) · [JevOss](https://github.com/mertkayacs/jevoss) · [Jevling-E2B-v1](https://huggingface.co/BricksDisplay/jevling-e2b-v1) · [HATEDECIDE](https://arxiv.org/abs/2610.03324) · [ufakzeka-karar](https://arxiv.org/abs/2610.06744) · [Semantic engines in control loops](https://arxiv.org/abs/2610.06425) · [Wireless typed decisions](https://arxiv.org/abs/2610.04345) · [BOTTLED](https://arxiv.org/abs/2610.08775) · [Cost–accuracy semantic query plans](https://arxiv.org/abs/2610.08089) · [SanSi](https://arxiv.org/abs/2610.07730) · [Readout stability and compute allocation](https://arxiv.org/abs/2610.07716) · [Jev confidence cascades](https://github.com/rlisml/jev-cascade) · [System Switch](https://arxiv.org/abs/2610.09683) · [Visual Jev Rewards](https://arxiv.org/abs/2610.09328) · [Probabilities to Decisions](https://arxiv.org/abs/2610.09188) · [Frozen Jev in RL training](https://arxiv.org/abs/2610.11692) · [Candidate cues and request order](https://arxiv.org/abs/2610.11436) · [Chinese Decision](https://arxiv.org/abs/2610.23170) · [P(Yes)](https://arxiv.org/abs/2610.25474) · [Narrow Decision Models](https://arxiv.org/abs/2610.25553) · [UniJev](https://arxiv.org/abs/2610.25784) · [SOMA](https://arxiv.org/abs/2610.26793) · [Multimodal Reranking](https://arxiv.org/abs/2610.28435) · [Our Own Jev](https://arxiv.org/abs/2610.29052) · [Jev-DLC](https://arxiv.org/abs/2610.31521) · [VX-One](https://arxiv.org/abs/2610.30090) · [Iris](https://arxiv.org/abs/2610.33702) · [DICE](https://arxiv.org/abs/2610.34124) · [System 1 Models Guide](https://arxiv.org/abs/2610.33775) · [Span Readouts for Reranking](https://arxiv.org/abs/2610.35654) · [PsyJev](https://arxiv.org/abs/2610.36689) · [DFIP](https://arxiv.org/abs/2610.36804) · [World Reward Models / ForeCritic](https://arxiv.org/abs/2610.38439) · [Gender bias in decision models](https://arxiv.org/abs/2610.39747) · [Structural Shortcuts in Auto-Interpretability](https://arxiv.org/abs/2610.37676) · [Ranked but Not Stopped](https://arxiv.org/abs/2611.02522) · [S1CogBench](https://arxiv.org/abs/2611.00911) · [To Jev or Not to Jev](https://arxiv.org/abs/2611.00505) · [Noul screen](https://docs.typesafe.ai/patterns/noul-screen.md) · [Companion Noul](https://docs.typesafe.ai/patterns/companion-noul.md) · [Routing by probability](https://docs.typesafe.ai/patterns/probability-routing.md) · [Zuse](https://arxiv.org/abs/2611.06238) · [Held-out web attack triage](https://arxiv.org/abs/2611.08229) · [Probabilistic relevance](https://arxiv.org/abs/2611.08014) · [Drex decision models](https://arxiv.org/abs/2611.07854) · [RELOAD looping](https://arxiv.org/abs/2611.07736) · [Safety filtering and over-refusal](https://arxiv.org/abs/2611.08845) · [Deterministic LoRA reductions](https://arxiv.org/abs/2611.10334) · [Large-catalog Noul–Choice cascade](https://docs.typesafe.ai/cookbooks/infinite_cardinality_choice.md) · [Decision models as actors, judges and teachers](https://arxiv.org/abs/2611.17167) · [Safety-judge reward blind spots](https://arxiv.org/abs/2611.20955) · [Adaptive candidate menus](https://arxiv.org/abs/2611.19005) · [Typed speech decisions](https://arxiv.org/abs/2611.18330) · [Decision-model vulnerability prioritization](https://arxiv.org/abs/2611.16565) · [Browser-local typed threat screening](https://arxiv.org/abs/2611.15302) · [DECIBEL judge-bias audit](https://arxiv.org/abs/2612.41429) · [Shield-Jev 1.0](https://arxiv.org/abs/2612.21442) · [AS1Bench](https://arxiv.org/abs/2612.22634) · [Typed phishing website filters](https://arxiv.org/abs/2612.16558) · [Visual authorization under relational change](https://arxiv.org/abs/2612.10068) · [VisualJevBench](https://arxiv.org/abs/2611.25435) · [Phishing email comparison](https://arxiv.org/abs/2611.23683) · [Cyber-Jev-Bench](https://github.com/inclusionAI/cyber-jev-bench) · [Decision-model ranking and cost](https://arxiv.org/abs/2612.43458) · [Token-depth aggregation and Jev task evaluation](https://arxiv.org/abs/2612.49469) · [Risk monitoring and safe response steering](https://arxiv.org/abs/2612.49577) · [Prior work and adaptation costs of typed decisions](https://evan-py-chen.github.io/jev-survey/) · [Typed security checks under source shift](https://doi.org/10.62762/ngcst.2026.358984) · [Streaming execution-state verification](https://arxiv.org/abs/2612.50648) · [Speech action probabilities and RLCD trade-offs](https://arxiv.org/abs/2611.13777)）

<a id="trustworthiness-privacy"></a>

### 隐私

- [Typed Decisions at the Edge: A Privacy-Preserving Hybrid Architecture for Everyday Decision Support](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7500140) — 以封闭标签和分桶状态减少上传信息，保留为隐私架构研究。 `系统` · [PDF](https://papers.ssrn.com/sol3/Delivery.cfm/7500140.pdf?abstractid=7500140&mirid=1)
- [TUPLE-Bench: Evaluating and Mitigating Privacy-Utility Trade-offs in Typed Decision Models](https://arxiv.org/abs/2610.23668) — 在九个决策模型中审核类别、选项分数与置信字段的隐私泄漏；工作流约束量化降低秘密恢复率，同时保留指定下游动作及成本。 `评测` · [PDF](https://arxiv.org/pdf/2610.23668v1) · [代码](https://github.com/qiaoyuan667/tuple-bench)

**项目与技术资料**

- [namazso/windows-privacy-by-jev](https://github.com/namazso/windows-privacy-by-jev) — Windows 11 privacy and security settings as graded by Jev. `工具`
- [AlanViollier/jev-vs-pii](https://github.com/AlanViollier/jev-vs-pii) — 在合成文本与法院判决上评测逐词 PII 遮盖；相对所测 Haiku 配置，Jev 以更多遮盖换取较高召回和更快响应。 `工具 · 评测`

（另见：[opencode-jev-guard](https://github.com/CogFlux/opencode-jev-guard) · [barmkin-mod](https://github.com/samfrmr/barmkin-mod) · [Hidden Risks of Jev](https://arxiv.org/abs/2610.04985) · [Mailsec](https://github.com/derriktrace/mailsec) · [Hosted/local sensitive-text benchmark](https://arxiv.org/abs/2612.22646)）

<a id="trustworthiness-fairness"></a>

### 公平性

- [Calibrated to Whom? Persona and Language Effects on Cultural Values in JEV](https://arxiv.org/abs/2609.36399) — 文化价值回答受角色与语言影响；高重复性不等于无偏。 `评测` · [PDF](https://arxiv.org/pdf/2609.36399v1)
- [The Argument and the Letterhead: Source-Position Coherence in AI Evaluation](https://arxiv.org/abs/2609.35286) — 检查内容评分是否受署名与立场一致性影响，Jev 补充结果较有限。 `评测` · [PDF](https://arxiv.org/pdf/2609.35286v1)
- [Cheap, Consistent, Calibrated, but Biased? Typed Decision Models as Judges](https://arxiv.org/abs/2610.18122) — 对八个类型化模型开展十二类 CALM 偏差测试；校准与一致性并不消除成对评审中的情绪语气、位置和来源归因偏差。 `评测` · [PDF](https://arxiv.org/pdf/2610.18122v1)
- [Are AI Decision Models Biased? A Case Study of Jev](https://arxiv.org/abs/2610.19619) — 测试认知与人口属性偏差并扩展合取任务；所选答案稳定仍可能掩盖概率漂移、数值锚定及选项顺序敏感性。 `评测` · [PDF](https://arxiv.org/pdf/2610.19619v1)
- [When the Top Answer Decides: Gender Bias in Decision Models](https://arxiv.org/abs/2610.39747) — 审计Jev与五个开放决策模型的性别交换决策、刻板印象及置信门控。概率偏好与最高概率答案变化并不等价；置信筛选可能提高保留的模糊答案中刻板印象的占比。 `评测` · [PDF](https://arxiv.org/pdf/2610.39747v1)
- [Fast, Cheap, and Fair? Evaluating Decision Models](https://arxiv.org/abs/2611.04510) — 使用反事实简历审计Jev招聘决策，将人口属性及隐含线索影响与姓名替换、拼写扰动噪声比较。摘要覆盖分数、排名、候选名单、输出有效性、延迟与成本，未给出公平性结果数值，需全文核查。 `评测` · [PDF](https://arxiv.org/pdf/2611.04510v1)
- [Auditing LLM-as-a-Judge Biases in Decision Models](https://arxiv.org/abs/2612.41429) — 在20个决策模型上审计七类裁判偏差，并将19个开放模型与其基座配对比较。训练减弱提示效应，但选项顺序和权威线索影响仍突出；错误权威线索使金融题准确率从79%降至53%。 `评测` · [PDF](https://arxiv.org/pdf/2612.41429v1)

**项目与技术资料**

- [Fox-Islam/jev-bias-bench](https://github.com/Fox-Islam/jev-bias-bench) — Counterfactual fairness benchmark: swaps 29 demographic attributes (140 levels) one at a time across 10 high-stakes decision scenarios (hiring, lending, bail, clinical triage, etc.) on Jev (11,984 calls) and Claude Opus 5 (2,984 calls), measuring which swaps move the decision beyond the model's own noise. `工具 · 评测`

（另见：[Presentation sensitivity](https://arxiv.org/abs/2611.06384) · [Jev multilingual judging](https://arxiv.org/abs/2611.14861) · [Position bias beyond primacy](https://arxiv.org/abs/2612.34397)）

<a id="trustworthiness-interpretability"></a>

### 可解释性

- [BLADE: Auditing Information Use for Failure Attribution in LLM Multi-Agent Systems](https://arxiv.org/abs/2610.18780) — 用 Jev 审计信息来源到决策的交接，区分错误引入、传播和修复；在五组多智能体基准子集上改善故障步骤定位。 `评测` · [PDF](https://arxiv.org/pdf/2610.18780v1)
- [Scoring Explanations Without Reading Them: Structural Shortcuts in Automated-Interpretability Evaluation Data](https://arxiv.org/abs/2610.37676) — 发现自动可解释性评测中的位置与标记捷径，无需读取解释也能得高分。在随机偏移的自然文本窗口中，Jev与开放模拟器会利用解释；研究要求在相同样本上同时报告不读解释的基线。 `评测` · [PDF](https://arxiv.org/pdf/2610.37676v1)
- [Jevidence: Evidence for System One Model Decisions](https://arxiv.org/abs/2611.36493) — 以线性探针从注意力特征预测分段留一归因，推理开销增加2%至7%。在七个数据集上报告证据恢复优于九类基线；能找到证据与模型决策本身正确是不同问题。 `方法 · 评测` · [PDF](https://arxiv.org/pdf/2611.36493v1)

（另见：[Confidence Is Not a Promise](https://arxiv.org/abs/2610.36311) · [Confidence and attribution audit](https://arxiv.org/abs/2611.12521) · [Encoder decision scoring recipes](https://arxiv.org/abs/2611.17867)）

<a id="trustworthiness-accountability"></a>

### 透明性与可追责性

（另见：[jev-zig-cli](https://github.com/SupratimSircar05/jev-zig-cli) · [reflexgate](https://github.com/intelliDean/reflexgate) · [surety](https://github.com/ElyasMoshirpanahi/surety)）

</details>

<a id="applications"></a>

<details open>
<summary><strong>网络与系统安全应用</strong></summary>

<a id="applications-agents"></a>

### 智能体与工具安全

- [JEV as a Judge for Agent Trace Security: An Empirical Comparison with Generative LLM Judges](https://arxiv.org/abs/2609.34862) — 在多个代理轨迹基准上比较安全裁判，联合考察检测质量、有效输出与调用成本。 `评测` · [PDF](https://arxiv.org/pdf/2609.34862v1)
- [Evaluating System One Models for Agent Security Decisions: Reliability, Calibration, and Selective Automation](https://arxiv.org/abs/2609.33401) — 平均校准掩盖攻击族盲区，严格漏检约束下自动放行受限。 `评测` · [PDF](https://arxiv.org/pdf/2609.33401v2)
- [Just Ask Jev: Reinforcement Learning for Calibrated Decisions as a Zero-Shot Detector of AI Alignment Failures](https://arxiv.org/abs/2609.29429) — 跨多类对齐失败评测 Jev 检测能力，概率排序与硬阈值表现应分开。 `评测 · 基准` · [PDF](https://arxiv.org/pdf/2609.29429v1) · [代码](https://github.com/sumleo/RLCDAlignBench.)
- [COGNIT-Guard: Calibrated Standalone Direct-Decision Guardrails with Heterogeneous CPU-NPU Confidence Cascading under Explicit Latency and False-Positive Constraints](https://arxiv.org/abs/2609.33671) — 以校准后的 CPU 门控和 Laya CPU-NPU 级联筛查提示风险，同时评估误报、时延与域外迁移。 `评测` · [PDF](https://arxiv.org/pdf/2609.33671v1)
- [To Jev or Not? Evaluating the Accuracy and Efficiency of Structured Decision Models for Hate-Speech Moderation](https://arxiv.org/abs/2610.03324) — 比较六种决策模型配置的仇恨言论审核表现；补充定义与问题分解并未稳定提高与数据标签的一致性。 `评测` · [PDF](https://arxiv.org/pdf/2610.03324v1)
- [Jev-Guard: Fast Routing and Auditing Agent Actions over Editable Policy Trees](https://arxiv.org/abs/2610.18326) — 在可编辑策略树中路由审计上下文，再按策略进行安全分类；同时评测独立路由与 Agent 权限门控。 `评测` · [PDF](https://arxiv.org/pdf/2610.18326v1)
- [Decision Models as Policy Gates for Coding Agents: Explicit Policy Boundaries Improve Detection and Reduce False Alarms](https://arxiv.org/abs/2611.02155) — 在2643个合成工具调用和28条规则上评估编码Agent策略门控。显式正反例提高可用模型召回率并减少多数误报；Jev 1.14的延迟与费用取决于该工作负载，数据划分和测试框架仍待全文核查。 `评测` · [PDF](https://arxiv.org/pdf/2611.02155v1)
- [LEASH: Stay Safe in Agentic Robotics](https://arxiv.org/abs/2611.14115) — LEASH组合共享策略与任务、动作和提交门控。在RoboRisk上，Astra仿真伤害率由11.23%降至0%；四个实体规划模型均为0/13伤害、11/13安全成功。基线未使用该策略、缺少门控组件消融，部分类别的完成率仍下降。 `评测` · [PDF](https://arxiv.org/pdf/2611.14115v1) · [代码](https://github.com/zhuqinfeng1999/LEASH)
- [Decision Models as Retrieval Gates Against Injection and Pollution](https://arxiv.org/abs/2611.08325) — 在清洗与引用提示上增加读取原始HTML的Kev-4B门控，将986条已检索攻击查询的成功率从13.6%降至5.7%，模板化良性指令误报2.2%。另一污染实验中，排序前筛选比删除前十结果且不补位更能保留回答准确率；HTML比较同时改变了上下文覆盖。 `防御 · 评测` · [PDF](https://arxiv.org/pdf/2611.08325v1)
- [Decision Models as Safety Judges for LLM Agents: An Empirical Study](https://arxiv.org/abs/2612.19660) — 跨五类智能体检查点评估六个决策模型、三个护栏和三个LLM裁判。领先决策模型平均F1约84%至85%，但前沿裁判在复杂工具调用和外部内容上仍有优势；鲁棒性受模型及配置影响。 `评测` · [PDF](https://arxiv.org/pdf/2612.19660v1)
- [Evaluating Jev for LLM Moderation and Cascaded Guardrails](https://arxiv.org/abs/2612.07408) — 以固定Jev 1.13比较两种护栏：相对Llama Guard的收益不能推广到Qwen3Guard或回答级联。默认设置误报63.7%的OR-Bench-Hard良性提示；即使分离指令字段，伪造裁决仍可翻转决策。 `评测` · [PDF](https://arxiv.org/pdf/2612.07408v1)
- [Fast Decisions, Hidden Risks: Measuring the Security Portrait of System One Model Applications from Jev and Beyond](https://arxiv.org/abs/2611.38709) — 分析523个System One应用中的1,359项漏洞记录，将17种漏洞和34种根因映射到五个工作流阶段，并考察缓解实践及安全执行与应用功能之间的取舍。 `评测` · [PDF](https://arxiv.org/pdf/2611.38709v1)

**项目与技术资料**

- [entscheidung-bot/jev-security-posture](https://github.com/entscheidung-bot/jev-security-posture) — Executive Security Posture Architecture and Report Engine powered by Jev (TypeSafe System 1). `工具`
- [rajatrao/jevshield](https://github.com/rajatrao/jevshield) — JevShield uses Ollama's native Jev-style decision-model API to perform fast, typed security decisions locally. `工具`
- [Sarim-MBZUAI/awesome-jev-security](https://github.com/Sarim-MBZUAI/awesome-jev-security) — Curated list of papers on the security, robustness, and safety of TypeSafe Jev / System One models. `工具`
- [youdotcom-oss/cve-triage-agent](https://github.com/youdotcom-oss/cve-triage-agent) — Security-advisory triage agent — You.com real-time search × TypeSafe Jev decision model. `工具`
- [schwarzschlyle/immune](https://github.com/schwarzschlyle/immune) — Immune - a python runtime security SDK for LLM applications. `工具`
- [khaledhikmat/security-events-analyzer](https://github.com/khaledhikmat/security-events-analyzer) — Security Events Analyzer using Jev. `工具`
- [esterhuizen/laya-packet-analyser](https://github.com/esterhuizen/laya-packet-analyser) — Real-time network security analyser for your laptop. `工具`
- [blacksinisterx/jev-guard](https://github.com/blacksinisterx/jev-guard) — a security decision layer sitting between an AI agent and tool execution. `工具`
- [olivdx/jev-mcp](https://github.com/olivdx/jev-mcp) — Jev-powered decision layer for coding agents. Analyze code and diffs, assess bugs, security, risk, and breaking changes, and return structured decisions for automated continue, fix, retry, or human-review workflows. `工具`
- [fallow-rs/fallow-verdict](https://github.com/fallow-rs/fallow-verdict) — Structured triage for fallow security candidates using Jev. `工具`
- [binbandit/simple-review](https://github.com/binbandit/simple-review) — A small Bun CLI that reviews Git diffs with Jev for security issues, bugs, and AI slop. `工具`
- [cernst11/graphql-classifier](https://github.com/cernst11/graphql-classifier) — Scan a GraphQL schema and flag PII, auth gaps, N+1 risk, and naming/doc issues using TypeSafe's Jev model. `工具`
- [knowlet/JevGuard-NSFA](https://github.com/knowlet/JevGuard-NSFA) — Experimental System One implementation of the SingGuard-NSFA agent-security taxonom. `工具 · 评测`
- [v4fs/awesome-jev-security](https://github.com/v4fs/awesome-jev-security) —  Basic triage for security issues using SSVC and Jev. `工具`
- [Robertzu43/system-one-security-triage](https://github.com/Robertzu43/system-one-security-triage) — Recorded comparison of Jev, Terra, and Opus on 100 synthetic security-triage cases, five passes each, with a static inspectable dashboard. `工具`
- [luantak/is-malicious](https://github.com/luantak/is-malicious) — A codebase scanner that helps you not run malicous code. `工具`
- [AkashPriyadarshii/jev-git](https://github.com/AkashPriyadarshii/jev-git) — Sub-second Git pre-commit & pre-push semantic reflex gate powered by TypeSafe AI Jev. `工具`
- [devanshbatham/commit-miner](https://github.com/devanshbatham/commit-miner) — Classify Git commit diffs and messages with Jev. Bug fixes, security fixes/CWEs, and change types. `工具`
- [supercorp-ai/supercov](https://github.com/supercorp-ai/supercov) — Coverage, security and code quality for coding agents. `工具`
- [TypeSafe · llm_guardrails](https://docs.typesafe.ai/cookbooks/llm_guardrails.md) — 用五个Noul风险概率和一个严重程度Score构建输入/输出护栏，分别设置人工复核与行动阈值，比较严格与宽松策略。缓存示例使用10月31日的Jev 1.14.0，展示路由机制，未建立攻击鲁棒性。 修订教程默认使用已发布缓存答案，并将模型名称纳入调用缓存输入。 已发布答案可免密钥重放；新增Colab与Python入口明确区分缓存重放和修改后的在线请求。 重放工件现固定到pub-20261213-b20456，使用cooksafe 0.4及结构化缓存输入。 `文档` · [代码](https://github.com/typesafe-ai/typesafe-public-examples/blob/pub-20261213-b20456/cookbooks/llm_guardrails/llm_guardrails.py)
- [TextCortex/laya-cybersec](https://huggingface.co/TextCortex/laya-cybersec) — 微调 Laya，检测提示注入、指令劫持和数据外传企图。 `模型`
- [16sulphur/laya-prompt-guard](https://huggingface.co/16sulphur/laya-prompt-guard) — 面向注入与越狱检测微调 Laya，并保留独立校准划分。 `模型`
- [samfrmr/barmkin-mod](https://github.com/samfrmr/barmkin-mod) — 将秘密脱敏、污点跟踪和工具消息筛查与可选 Jev 兼容分类网关结合，用于编码智能体防护。 `防御 · 工具`
- [raxITlabs/jev-as-a-guardrails](https://github.com/raxITlabs/jev-as-a-guardrails) — 提供冻结护栏数据和评测流程；使用时需区分逐来源许可、混合标签来源与已披露的划分重叠。 `基准 · 数据集`
- [jhaveri-bhavya/jev-safety-eval](https://github.com/jhaveri-bhavya/jev-safety-eval) — 开发基于 Aegis 的安全评测，拟比较 Jev、Gemma 裁判及监督基线；当前仅报告环境与 API 冒烟检查，尚无评测结果。 `基准`
- [Cyber-Jev-Bench: Cybersecurity Decision Benchmark](https://github.com/inclusionAI/cyber-jev-bench) — 发布文本与视觉网络安全决策榜，分别含127和60个模型。Jev 1.16在文本安全指数中得67.49、排名第20；汇总计算可核验，但题目、标签和逐题预测未公开。 `基准 · 评测 · 工具`
- [alphaonedev/jev-engineering-kit](https://github.com/alphaonedev/jev-engineering-kit) — Python工具将Jev分类与确定性检查结合，用于智能体不可信输入、CI日志和依赖通告。输入封装即使得到SAFE判定仍保留不可信来源标记；安全效果与收益主张尚未独立验证。 `工具 · 防御`

（另见：[skill-scanner](https://github.com/FrancoisChastel/skill-scanner) · [Authorization Boundary](https://zenodo.org/records/22952571) · [jev-security-playground](https://github.com/jeremymungai/jev-security-playground) · [Decision Hijacking](https://arxiv.org/abs/2609.28613) · [jev-skill-router](https://github.com/aleksvega/jev-skill-router) · [Jev-Defense](https://github.com/prestonkakukdev/Jev-Defense) · [jev-field-tests](https://github.com/fly2abhishek/jev-field-tests) · [jev-guard](https://github.com/leepokai/jev-guard) · [jev-sec-bench](https://github.com/Gaurav-Gosain/jev-sec-bench) · [jev-transaction-guard](https://github.com/finrod21/jev-transaction-guard) · [openpoke-meets-jev](https://github.com/0xshin0221/openpoke-meets-jev) · [Gatewise](https://github.com/ApexYash11/Gatewise) · [System One security experiments](https://github.com/ankushchadha/system-one-security) · [SecJev](https://arxiv.org/abs/2610.03073) · [Jev DecisionOps](https://github.com/gbesse/jev-decisionops) · [PR review routing lab](https://github.com/rmax-ai/pr-review-routing-lab) · [Hidden Risks of Jev](https://arxiv.org/abs/2610.04985) · [Option-channel guardrail attack](https://arxiv.org/abs/2610.12292) · [Typed Evals](https://github.com/TrustifAI/typed_evals) · [Jarvis](https://arxiv.org/abs/2610.23804) · [Price-equivalent auditing](https://arxiv.org/abs/2610.25843) · [FlipJev](https://arxiv.org/abs/2610.38895) · [HarnessJevBench](https://github.com/agentscope-ai/HarnessJevBench) · [DICE](https://arxiv.org/abs/2610.14404) · [Temporal validity and bounded agent decisions](https://arxiv.org/abs/2611.10414) · [S1-Evo typed-decision robustness](https://arxiv.org/abs/2611.16937) · [AS1Bench](https://arxiv.org/abs/2612.22634) · [Reasoning versus poisoned browser evidence](https://arxiv.org/abs/2611.27679) · [Fact-invariant manipulation and provenance](https://arxiv.org/abs/2611.27016) · [Jev Portuguese/English audit](https://github.com/md-augustolinhares/jev-polyglot) · [Hidden-error autonomy budgets](https://arxiv.org/abs/2612.45280) · [Tool-result formats for reply validation](https://arxiv.org/abs/2612.46346) · [Typed security checks under source shift](https://doi.org/10.62762/ngcst.2026.358984)）

<a id="applications-code"></a>

### 代码与供应链安全

- [JevVibe: Efficient Classification-Guided Secure Code Generation](https://arxiv.org/abs/2609.34963) — CWE 分类引导代码修复，提高检测器测得的安全通过率。 `系统` · [PDF](https://arxiv.org/pdf/2609.34963v1)
- [Cyber-JEV: Matched Contrastive Fine-Tuning of Language Models for Fast Source-Code Vulnerability Triage](https://arxiv.org/abs/2611.02957) — 在Qwen3.5-4B上结合自然先验二分类训练与漏洞/修补/上下文匹配排序。在7270个留出函数、固定4031条告警预算下，五种子集成漏检16个漏洞，Jev 1.13漏检39个；补丁排序比较依赖并列计分口径，论文未测吞吐量。 `评测` · [PDF](https://arxiv.org/pdf/2611.02957v2)
- [Look Here, Then Decide: Small Decision Models in a Harness Find Memory-Safety Vulnerabilities at Scale on Commodity GPUs](https://arxiv.org/abs/2611.16565) — 系统用Intern-Decision-4B给确定性定位器提出的候选函数排序，再交Agent与人工验证。在75个外部公开CVE上，前25位召回率21%，约为随机队列的1.4倍；自有发现上的7.5倍增益带有选择偏差，并非模型独立检出率。 `系统 · 评测` · [PDF](https://arxiv.org/pdf/2611.16565v1)

**项目与技术资料**

- [BasmaAbouzied0/jev-secret-guard](https://github.com/BasmaAbouzied0/jev-secret-guard) — Claude Code hook that stops your agent from writing, committing or sending secrets. Known keys blocked locally. `工具`
- [turenlabs/lisa](https://github.com/turenlabs/lisa) — LISA: Leak, Injection & Simplicity Auditor. GitHub Action that uses TypeSafe Jev (a system one model) to flag secrets, security vulnerabilities, and unneeded complexity in pull requests. `工具 · 评测`
- [Tech-Byte-Frontier/jevgate-action](https://github.com/Tech-Byte-Frontier/jevgate-action) — GitHub Action for JevGate: a code-review gate that annotates pull requests with maintainability, test, security and documentation findings. `工具`
- [JevForge/jev-security-sentinel](https://github.com/JevForge/jev-security-sentinel) — Gate SAST, SCA, IaC, secrets, and container findings with Jev. Returns PASS, WARN, BLOCK, or REVIEW without hiding findings. `工具`
- [DhanushNehru/jev-sec-audit](https://github.com/DhanushNehru/jev-sec-audit) — Lightning-fast AI supply chain security auditor using Jev (System 1 models). Catch typosquatting and malicious scripts in milliseconds. `工具 · 评测`
- [fukuda-deltax/jev-security-scan](https://github.com/fukuda-deltax/jev-security-scan) — Standalone multi-agent security scanner: Jev-triaged component sweep + adversarial verification panel over headless agent CLIs. `工具`
- [Mazukriez/Jev-AI-Model-Security-protection-tool](https://github.com/Mazukriez/Jev-AI-Model-Security-protection-tool) —  Jev AI Model (Typesafe.ai) security protection and vulnerability scanner tools. `工具 · 防御`
- [undeemed/Jcyber](https://github.com/undeemed/Jcyber) — Agent-driven bug bounty / pentest framework: one gated chain over five systems (Caido, HexStrike, Jev, Memgraph, TencentDB, Prometheus). `工具`
- [win4r/jev-security-scan](https://github.com/win4r/jev-security-scan) — Reviews agent skills and MCP code using Jev and static checks. `工具`
- [Gaurav-Gosain/jev-sec-bench](https://github.com/Gaurav-Gosain/jev-sec-bench) — Blind security benchmarks for Jev, TypeSafe's System One model. `工具 · 评测`
- [murderszn/cerberus](https://github.com/murderszn/cerberus) — Security scanner and Jev-guided review agent with Pollinations-paid inference. `工具`
- [mhaskar/JevImpact](https://github.com/mhaskar/JevImpact) — 用 Jev 类型化判断分诊漏洞报告；示例为合成材料，自定义影响评分不是 CVSS，也不验证真实可利用性。 `工具 · 系统`
- [ApexYash11/Gatewise](https://github.com/ApexYash11/Gatewise) — 用版本化 Jev 问题路由拉取请求风险和安全审查，将行动规划与执行分离；内置标签仅用于流程冒烟测试。 `系统 · 工具`
- [rmax-ai/pr-review-routing-lab](https://github.com/rmax-ai/pr-review-routing-lab) — 研究确定性检查与 Jev 建议门控对代码审查路由的影响；已发布十案例模拟协议仅展示流程，不证明模型质量或节省。 `工具 · 评测`

（另见：[Pentest Harness](https://arxiv.org/abs/2609.28940) · [jev-audit](https://github.com/phuthuycoding/jev-audit) · [typesafe-jev-calibrate-for-code-review](https://github.com/Selmar/typesafe-jev-calibrate-for-code-review) · [Jev engineering intake and security helpers](https://github.com/alphaonedev/jev-engineering-kit)）

<a id="applications-intrusion"></a>

### 入侵与异常检测

- [Jev-IDS: System One Models for Network Intrusion Detection](https://arxiv.org/abs/2610.01079) — 低标签入侵检测有潜力，但证据来自 NSL-KDD 小规模试验。 `评测` · [PDF](https://arxiv.org/pdf/2610.01079v1) · [代码](https://github.com/jev-ids/jev-ids)
- [Decision Readouts for Text-Mediated Video Anomaly Detection: An Exploratory Evaluation of Jev and Qwen](https://arxiv.org/abs/2609.34180) — 固定视频文本证据比较读出方式，不同数据集结论相反。 `评测` · [PDF](https://arxiv.org/pdf/2609.34180v1)
- [SecJev: Bringing Security Expertise to System One Decision Models](https://arxiv.org/abs/2610.03073) — 用安全 LoRA 适配共享候选评分器；域内提升明显，但相对单 token 生成的延迟收益有限，跨来源仍有误报。 `评测` · [PDF](https://arxiv.org/pdf/2610.03073v1) · [代码](https://github.com/UESTC1010/SecJev)
- [One Pretrained Decision Model Is Enough for Training-Free Generalist Graph Anomaly Detection](https://arxiv.org/abs/2610.30777) — 将结构、属性及邻域异常证据转成语义图状态，交给冻结决策读出并与统计分数融合。在七个图基准测试无任务训练方案；报告均值不证明对适应性攻击的鲁棒性。 `评测` · [PDF](https://arxiv.org/pdf/2610.30777v1)
- [VX-One: Typed, Calibrated Decision Heads for Real-Time Perimeter Triage](https://arxiv.org/abs/2610.30090) — 在入侵与恶意软件数据集上评估校准类型化决策头。时间划分下的检测收益与较弱多类归因、严重校准漂移并存，报告ECE从0.04升至0.40。重建流与带载荷流量的签名级联覆盖不同；修订摘要将第二阶段恢复范围限定于所覆盖攻击类别。 `评测` · [PDF](https://arxiv.org/pdf/2610.30090v2)
- [Escalate or Close: How Fast-Tier Models Handle Held-Out Web Attack Families in Two-Tier Triage](https://arxiv.org/abs/2611.08229) — 将七类Web攻击分别从训练、再校准和阈值选择中留出，评测两级分流。Jev与Clef在5%良性升级预算内升级各类至少97.6%的攻击，但未披露预训练、良性孪生请求误报及概率引导规避限制安全结论。 `评测` · [PDF](https://arxiv.org/pdf/2611.08229v1)
- [Browser Immune System (BIS): Innate and Adaptive Threat Detection in the Browser with a Cybersecurity Transformer](https://arxiv.org/abs/2611.15302) — BIS通过WebGPU运行alias-web类型化安全判断，按需生成解释。在八个合成站点上报告七个正确页面判断、类别级micro-F1 0.71；对11个真实页面的探查发现泛化误报，小规模基准尚不足以证明真实网页上的检测特异性。 `系统 · 评测` · [PDF](https://arxiv.org/pdf/2611.15302v1)
- [Cyber-Jev: A Calibrated Typed-Decision Cross-Encoder for Application-Layer Security Checks under Out-of-Domain Evaluation](https://doi.org/10.62762/ngcst.2026.358984) — 训练22.7M交叉编码器判断HTTP攻击、提示注入及钓鱼URL。留出来源评测支持HTTP排序改善，但提示注入落后于TF-IDF，钓鱼检测相对仅长度基线的优势尚不明确。 `评测` · [PDF](https://www.icck.org/article/abs/ngcst.2026.358984.pdf) · [代码](https://github.com/shubham10divakar/CyberJev)

**项目与技术资料**

- [jev-sec/jev-ids](https://github.com/jev-sec/jev-ids) — 使用 Jev 实现网络入侵检测。 `工具`
- [finrod21/jev-transaction-guard](https://github.com/finrod21/jev-transaction-guard) — Financial anomaly-detection gate using Jev resists an in-memo prompt-injection bait (99% probability circuit-breaker trip) and beats GLM 5.3 Flash 8-23x on latency/cost at matching verdicts across attack scenarios. `工具`
- [yottayoshida/jevfuzz](https://github.com/yottayoshida/jevfuzz) — Fuzzer that renames/reorders question IDs, Choice options and JSON keys and checks whether Jev's decision changes. `工具 · 评测`
- [ccjmcc/jevsec](https://github.com/ccjmcc/jevsec) — 以本地 Qwen3-4B 决策后端和规则做 Web 行为安全分诊；回放结果支持增加审查覆盖，风险排序能力仍弱。 `系统 · 评测`
- [george-amir/Custos](https://github.com/george-amir/Custos) — 结合有界HTTP证据窗口、Jev封禁与分类问题及本地证据条件进行入侵防护。静态源码核验了批量推理、脱敏和过期重试；短语匹配与模拟测试不等于已验证对抗鲁棒性。 `工具`

（另见：[HydroJEV](https://arxiv.org/abs/2610.02048) · [Cyber-Jev-Bench](https://github.com/inclusionAI/cyber-jev-bench)）

<a id="applications-phishing"></a>

### 钓鱼与欺诈检测

- [Open-Jev Judgments on CallScreenBench: Calibrated One-Pass Scam Screening with a Small Language Model](https://arxiv.org/abs/2609.23959) — 小模型单次读出用于诈骗电话筛查，并报告校准和决策时机。 `评测 · 基准` · [PDF](https://arxiv.org/pdf/2609.23959v1)
- [FaceJev: Direct Visual Decisions for Face Forgery Detection](https://arxiv.org/abs/2611.21604) — FaceJev共享一次图像编码，输出八个面部区域的异常判断，并以区域标签和FS-GRPO训练。作者报告在未见伪造方式上比最强基线高7.25个百分点；具体划分与增益归因待全文审核。 `方法 · 数据集` · [PDF](https://arxiv.org/pdf/2611.21604v1)
- [Efficient Phishing Website Detection with Typed Decision Models](https://arxiv.org/abs/2612.16558) — 将十二项决策模型指标概率作为廉价钓鱼预过滤器的特征，只放行低分页面。Putra冻结阈值迁移到PhreshPhish后漏放19%至56%的钓鱼页；保持决策模型不变、重训下游分类器可将F1恢复至约0.92至0.95。 `评测` · [PDF](https://arxiv.org/pdf/2612.16558v1) · [代码](https://github.com/sbaresearch/decisionModelPhishing)
- [JEV vs. LLMs: A Comparative Analysis for Phishing Email Detection](https://arxiv.org/abs/2611.23683) — 在1,500封标注邮件上比较Jev 1.13与三个LLM。Jev在所测配置中达到最高79.67%准确率、82.62% F1及最低0.1698 Brier分数；单一语料结果不足以支持独立部署安全性。 `评测` · [PDF](https://arxiv.org/pdf/2611.23683v1)

**项目与技术资料**

- [jeremymungai/jev-security-playground](https://github.com/jeremymungai/jev-security-playground) — Fast, calibrated "System 1" AI decision experiments for SOC triage, phishing detection, BEC, and prompt injection defense using TypeSafe Jev. `工具 · 评测 · 防御`
- [JKasteele/jev-mail-safety-lab](https://github.com/JKasteele/jev-mail-safety-lab) — Put JEV under pressure. Explore phishing, prompt injection and model escalation in an open-source email security lab. `工具`
- [YuyaForest/JEV-Dual-Spectrum-Phishing-Guardian](https://github.com/YuyaForest/JEV-Dual-Spectrum-Phishing-Guardian) — 使用 Jev 检测涉及社会工程和 AI 冒充的欺诈与定向钓鱼。 `工具`
- [Kandarp-Joshi-007/firstlight](https://github.com/Kandarp-Joshi-007/firstlight) — 以品牌规则和 Jev 筛查证书日志中的仿冒域名；报告的特定阈值检出收益与低于规则基线的整体 AUC 同时存在。 `系统 · 评测`
- [Mailsec](https://github.com/derriktrace/mailsec) — 面向Gmail的自托管邮件安全项目，将本地附件检查与托管Jev或兼容模型评估、策略控制动作及证据日志结合。作者描述可撤销隔离与显式服务商同意机制；使用托管Jev会发送选定邮件证据，实际检测性能尚未独立确认。 `系统 · 工具`

（另见：[typesafe-jev-typed-decision-model-calibration-decompo](https://beri.net/article/typesafe-jev-typed-decision-model-calibration-decompo) · [jev-phishing-bench](https://github.com/anisselbd/jev-phishing-bench) · [Typed security checks under source shift](https://doi.org/10.62762/ngcst.2026.358984)）

<a id="applications-access"></a>

### 访问控制

- [Jev at the Agent Authorization Boundary: Evaluating TypeSafe’s Decision Model on Allow, Hold, and Deny](https://zenodo.org/records/22952571) — 以明确策略比较放行、暂缓和拒绝，避免仅用总准确率评价授权。 `评测` · [PDF](https://zenodo.org/api/records/22952571/files/arxiv-preprint.pdf/content)
- [Can Decision Models Authorize Actions Safely When Visual Relations Change?](https://arxiv.org/abs/2612.10068) — 在八类模板、576组留出图像与文本配对上测试十种模型配置。Jev可能在部分条件修复后批准仍不满足其他要求的操作；提供经核实事实可纠正部分错误，也会引入错误阻断。 `评测` · [PDF](https://arxiv.org/pdf/2612.10068v1)

**项目与技术资料**

- [xlennart/dsh-auto-review-jev](https://github.com/xlennart/dsh-auto-review-jev) — Permission review for DeepSeek Harness with Jev, other System One backends, low-confidence policies and allowlists. `工具`
- [sapoepsilon/wazuh-security-analyst](https://github.com/sapoepsilon/wazuh-security-analyst) — Always-on Wazuh alert analyst: local-model triage via Pi, optional Jev gating, Telegram approvals, bounded timed firewall response. `工具`
- [s3m3y4z4/jevsec](https://github.com/s3m3y4z4/jevsec) — Decision-support tooling for authorized security testing — local, gated, no autonomous execution. `工具`
- [Jalil-g/Immune-Harness](https://github.com/Jalil-g/Immune-Harness) — Can we stop AI agents from going rogue before they take over the world?. `工具`
- [koppert/opencode-security-guard](https://github.com/koppert/opencode-security-guard) — Linux-only OpenCode shell permission guard using Jev. `工具`
- [CogFlux/opencode-jev-guard](https://github.com/CogFlux/opencode-jev-guard) — OpenCode 2 plugin that sends every shell command (local or via FarHand) to TypeSafe's Jev and asks you first when it leaves files outside the project, installs software globally, changes global settings, is harmful or exposes private data. `工具`
- [CMaintz/jev-guard](https://github.com/CMaintz/jev-guard) — Vets an LLM agent's tool calls through TypeSafe AI's Jev before they run — allow, block, or hold, failing safe on uncertainty. `工具`
- [catpotd/agy-jevgate](https://github.com/catpotd/agy-jevgate) — Fail-closed PreToolUse safety hook for Antigravity shell commands using TypeSafe Jev. `工具`
- [sk123qaq/hermes-plugin-jev-approval](https://github.com/sk123qaq/hermes-plugin-jev-approval) — A Hermes plugin that asks Jev to approve or block flagged commands and notifies the user when a decision needs attention. `工具`
- [aleksvega/jev-skill-router](https://github.com/aleksvega/jev-skill-router) — Jev-powered skill router & security auditor for any AI agent (Codex, Claude Code, OpenCode, Hermes). `工具 · 评测`
- [prestonkakukdev/Jev-Defense](https://github.com/prestonkakukdev/Jev-Defense) — A Jev-powered security guard for AI agents: blocks dangerous tool calls, strips prompt injection, scans skills. Works with Claude Code, Codex, Copilot CLI, Gemini CLI, Cursor, and OpenCode. `工具 · 防御`
- [uberto/jev-brig](https://github.com/uberto/jev-brig) — A Claude Code hook that judges Bash commands against a session policy level, and answers allow/ask/deny with a reason. `工具`
- [eugeniughelbur/jev-engineering](https://github.com/eugeniughelbur/jev-engineering) — A Jev-backed tool-call safety gate for coding agents resists blunt prompt injection (0/30 dangerous commands passed) but 'authority' injection (claimed human approval) got up to 3/30 dangerous commands through, at ~400ms/$0.00002 per check. `工具`
- [lgy1027/jevshield](https://github.com/lgy1027/jevshield) — Sub-100ms security gate for AI agent tool calls, powered by TypeSafe's Jev (System-1) decision model. `工具 · 评测`
- [raniellimontagna/jev-guard-mcp](https://github.com/raniellimontagna/jev-guard-mcp) — A guarded MCP layer for Jev-powered browser decisions with isolated Playwright execution and explicit human approval. `工具`
- [baibizhe/jev-decision-benchmarks](https://github.com/baibizhe/jev-decision-benchmarks) — JEV vs GPT/Llama/Qwen/xLAM on tool-selection and abstention benchmarks (MetaTool, When2Call, BFCL). `工具 · 评测`
- [riz007/yolo-shell](https://github.com/riz007/yolo-shell) — Intercepts destructive shell commands before they run. ~2ms local fast-path, context-aware risk scoring via TypeSafe Jev, deterministic offline fallback. Single Rust binary for zsh, bash and fish. `工具`
- [godspede/construct-auto-classifier](https://github.com/godspede/construct-auto-classifier) — Effect-based safety gate for AI coding agents' shell commands (OpenCode, Antigravity). `工具`
- [agent-chaperone/agent-chaperone](https://github.com/agent-chaperone/agent-chaperone) — Screens an AI agent's tool calls before they run and tool results before the agent reads them. An MCP proxy plus a hooks adapter for a client's built-in tools. `工具`
- [caiovicentino/jev-shield](https://github.com/caiovicentino/jev-shield) — Semantic MCP firewall powered by Jev — screens every tool call, tool result, and tool description with calibrated System One verification. 94% block recall, 0 false positives, ~$0.00002/check. `工具`
- [leepokai/jev-guard](https://github.com/leepokai/jev-guard) — Auto mode for every coding agent, built on Jev. `工具`
- [themsquared/jev-benchmark](https://github.com/themsquared/jev-benchmark) — Jev classifying agent tool-call risk (readonly/destructive/privileged/exfiltration). `工具 · 评测`
- [leecaochang/Phoenix-MCP](https://github.com/leecaochang/Phoenix-MCP) — Scoped, least-privilege MCP access to Home Assistant. Per-token permissions, capabilities, approvals, auditing, and a per-entity semantic safety layer. Uses a built-in client, Voice Assist, or external clients. `工具 · 评测`
- [hellozenstrategist-lab/eutrya](https://github.com/hellozenstrategist-lab/eutrya) — Jev-native AI security harness for autonomous research, multi-agent swarms, persistent hunt boards, and long-running agent workflows. CLI-first, open source, and built for authorized security research. `工具`
- [companies-are-putting-jev-in-charge-of-ai-age](https://venturebeat.com/security/companies-are-putting-jev-in-charge-of-ai-age) — Reports an engineer's test of Jev as an agent action gate. `分析`

（另见：[REFLEX](https://arxiv.org/abs/2609.26532) · [Cyber-Jev-Bench](https://github.com/inclusionAI/cyber-jev-bench)）

<a id="applications-industrial"></a>

### 工业与基础设施安全

- [HydroJEV: A one-second, training-free screen for cyber-attack and fault attribution in water distribution networks](https://arxiv.org/abs/2610.02048) — 水系统异常归因中，规则确认的良性分流可减少 LLM 复核负载。 `系统` · [PDF](https://arxiv.org/pdf/2610.02048v1)

<a id="applications-operations"></a>

### 安全运营

- [Calibrated Decision Models for Autonomous Penetration-Testing Harnesses: JEV and Laya as System One Decision Layers for LLM-Driven Pentest Agents](https://arxiv.org/abs/2609.28940) — 研究漏洞确认、严重性、代理裁剪和复核四个决策点。 `系统` · [PDF](https://arxiv.org/pdf/2609.28940v1)

</details>

<a id="open-models"></a>

## 开放模型

| 模型 | 发布形式 | 模型卡许可 | 方法 |
|---|---|---|---|
| [Laya](https://huggingface.co/convaiinnovations/laya) · [权重](https://huggingface.co/convaiinnovations/laya/tree/main) | 模型权重 | Apache-2.0 | 通过非自回归编码器和决策头为类型化问题评分。 |
| [Laya Multilingual](https://huggingface.co/convaiinnovations/laya-multilingual) · [权重](https://huggingface.co/convaiinnovations/laya-multilingual/tree/main) | 模型权重 | Apache-2.0 | 使用多语言编码器完成跨语言类型化决策。 |
| [Laya Typed-Decisions](https://huggingface.co/convaiinnovations/laya-typed-decisions) · [权重](https://huggingface.co/convaiinnovations/laya-typed-decisions/tree/main) | 模型权重 | Apache-2.0 | 针对客服、账单、Agent 轨迹与安全事件决策微调 Laya。 |
| [OpenJev (AlexWortega)](https://huggingface.co/AlexWortega/openjev) · [权重](https://huggingface.co/AlexWortega/openjev/tree/main) | 模型权重 | MIT | 以 Qwen 蕴含评分完成候选排序和类型化决策。 |
| [CLM v0.1 8B](https://huggingface.co/Contrastive-LM/CLM-v0.1-8B) · [权重](https://huggingface.co/Contrastive-LM/CLM-v0.1-8B/tree/main) | 投影头 | Apache-2.0 | 在冻结编码器上训练状态和动作投影头，可缓存候选表示。 |
| [Jev-Omni](https://huggingface.co/akhilaaa3/Jev-Omni) · [权重](https://huggingface.co/akhilaaa3/Jev-Omni/tree/main) | 模型权重 | Apache-2.0 | 通过多模态决策分类器对文本、图像、音频和视频问题的候选答案评分。 |
| [Julia 1](https://huggingface.co/SupersonicLabs/Julia-1) · [权重](https://huggingface.co/SupersonicLabs/Julia-1/tree/main) | 模型权重 | Apache-2.0 | 提供用于选项、布尔判断和有序评分的小型多语言模型。 |
| [lev](https://huggingface.co/interfaze-ai/lev) · [权重](https://huggingface.co/interfaze-ai/lev/tree/main) | 适配器与决策头 | Apache-2.0 | 通过 Qwen 的 LoRA 适配器实现类型化决策和兼容 Jev 的服务接口。 |
| [Cua-S1 Forms](https://huggingface.co/cua-ai/cua-s1-forms) · [权重](https://huggingface.co/cua-ai/cua-s1-forms/tree/main) | 模型权重 | MIT | 以小型选项评分器选择表单动作，执行顺序由外部代码控制。 |
| [Bongard-mini](https://huggingface.co/AgentBull/bongard-mini) · [权重](https://huggingface.co/AgentBull/bongard-mini/tree/main) | 模型权重 | Gemma | 基于编码器—解码器结构，在共享上下文上并行评分文本或图像决策。 |
| [this-that-model 1.2](https://huggingface.co/flock-io/this-that-model-1.2) · [权重](https://huggingface.co/flock-io/this-that-model-1.2/tree/main) | 模型权重 | MIT | 单次前向完成类型化决策，并评测组合规则与措辞变化。 |
| [autotrust JEV-9B](https://huggingface.co/autotrust/JEV-9B) · [权重](https://huggingface.co/autotrust/JEV-9B/tree/main) | 模型权重 | Apache-2.0 | 蒸馏 Jev 教师的类型化决策分布，同时保留独立的生成路径。 |
| [autotrust JEV-27B](https://huggingface.co/autotrust/JEV-27B) · [权重](https://huggingface.co/autotrust/JEV-27B/tree/main) | 模型权重 | Apache-2.0 | 扩展教师蒸馏决策模型的规模，分别提供决策与生成路径。 |
| [autotrust JEV-27B-VL](https://huggingface.co/autotrust/JEV-27B-VL) · [权重](https://huggingface.co/autotrust/JEV-27B-VL/tree/main) | 模型权重 | Apache-2.0 | 将决策接口扩展到图像条件问题，同时支持文本生成。 |
| [Open-Jev 2B](https://huggingface.co/ZefanCai/Open-Jev-2B) · [权重](https://huggingface.co/ZefanCai/Open-Jev-2B/tree/main) | 适配器与决策头 | Apache-2.0 | 将 Qwen LoRA 适配器与标量决策头结合，对用户提供的候选项评分。 |
| [Open-Jev 9B](https://huggingface.co/ZefanCai/Open-Jev-9B) · [权重](https://huggingface.co/ZefanCai/Open-Jev-9B/tree/main) | 适配器与决策头 | Apache-2.0 | 提供较大规模的适配器与决策头，支持选择、布尔和有序问题。 |
| [Open-Jev 27B v1.1](https://huggingface.co/ZefanCai/Open-Jev-27B-v1.1) · [权重](https://huggingface.co/ZefanCai/Open-Jev-27B-v1.1/tree/main) | 适配器与决策头 | Apache-2.0 | 发布训练后的适配器与标量头，并区分分布内和分布外评测。 |
| [MATILDA-jev](https://huggingface.co/Maincode/matilda-jev-v1) · [权重](https://huggingface.co/Maincode/matilda-jev-v1/tree/main) | 模型权重 | Apache-2.0 | 整合骨干与决策读出层，处理文本、JSON 及可选图像上的类型化问题。 |
| [NeoHorse-Jev-4B](https://huggingface.co/TokenRhythm/NeoHorse-Jev-4B) · [权重](https://huggingface.co/TokenRhythm/NeoHorse-Jev-4B/tree/main) | 模型权重 | Apache-2.0 | 仅通过预填充推理，为 Agent 流程提供选择、布尔判断和评分。 |
| [Laya Cybersec](https://huggingface.co/TextCortex/laya-cybersec) · [权重](https://huggingface.co/TextCortex/laya-cybersec/tree/main) | 模型权重 | 自定义（见模型卡） | 微调 Laya，检测提示注入、指令劫持和数据外传企图。 |
| [Laya Prompt Guard](https://huggingface.co/16sulphur/laya-prompt-guard) · [权重](https://huggingface.co/16sulphur/laya-prompt-guard/tree/main) | 模型权重 | Apache-2.0 | 面向注入与越狱检测微调 Laya，并保留独立校准划分。 |
| [Tasksource-JEV-Nano](https://huggingface.co/tasksource/tasksource-jev-nano-v0) · [权重](https://huggingface.co/tasksource/tasksource-jev-nano-v0/tree/main) | 模型权重 | Apache-2.0 | 通过 token 级后交互复用状态表示，对可变候选集合评分。 |
| [JevEmbed 0.6B](https://huggingface.co/HIT-TMG/JevEmbed-Qwen3-Embedding-0.6B) · [权重](https://huggingface.co/HIT-TMG/JevEmbed-Qwen3-Embedding-0.6B/tree/main) | 模型权重 | Apache-2.0 | 微调嵌入模型，通过配套提示与评分层实现类型化决策。 |
| [Jev-Style 2B v3](https://huggingface.co/chaoliangUNSW/Jev-Style-2B-Decision-v3) · [权重](https://huggingface.co/chaoliangUNSW/Jev-Style-2B-Decision-v3/tree/main) | 模型权重 | Apache-2.0 | 提供本地决策模型及运行时，支持兼容 System One 的 API。 |
| [djev-distill-v4](https://huggingface.co/tarsur385/djev-distill-v4) · [权重](https://huggingface.co/tarsur385/djev-distill-v4/tree/main) | 模型权重 | Apache-2.0 | 将较长推理产生的分布蒸馏为 DiffusionGemma 上的单步类型化决策。 |
| [Canopy-Jev-27B](https://huggingface.co/Camellia86/Canopy-Jev-27B) · [权重](https://huggingface.co/Camellia86/Canopy-Jev-27B/tree/main) | 适配器与决策头 | Apache-2.0 | 发布冻结 Qwen3.8-27B 上的共享前缀、独立分支决策适配器及概率先验；性能数值来自模型卡。 |
| [Archai JEV Italian](https://huggingface.co/nickprock/archai-jev-zagreus-0.4b-ita) · [权重](https://huggingface.co/nickprock/archai-jev-zagreus-0.4b-ita/tree/main) | 适配器与决策头 | Apache-2.0 | 发布以交叉熵和 Brier 损失训练的意大利语 0.4B 决策适配器；模型卡的校准和时延主张尚需独立评估。 |
| [RSI-Jev v5.0-VL 3B](https://huggingface.co/shgao/rsi-jev-v5.0-vl-3b) · [权重](https://huggingface.co/shgao/rsi-jev-v5.0-vl-3b/tree/main) | 模型权重 | Apache-2.0 | 发布由 20 层 Qwen3.5-4B、选项头和校准参数组成的自包含多模态类型化决策权重。 |
| [Jevling-E2B-v1](https://huggingface.co/BricksDisplay/jevling-e2b-v1) · [权重](https://huggingface.co/BricksDisplay/jevling-e2b-v1/tree/main) | 模型权重 | Apache-2.0 | 发布 Gemma 系列并行类型化决策权重，温度缩放折入模型；所报告中文点餐评测使用合成派生数据。 |

<a id="datasets"></a>

## 数据集与基准

| 数据集／基准 | 入口类型 | 使用它的研究 |
|---|---|---|
| [A-OKVQA](https://arxiv.org/abs/2609.29283) | 论文说明 | [PixelJev](https://arxiv.org/abs/2609.29283) |
| [AG News](https://github.com/zhangxiangxiao/Crepe) | 数据集 | [Option-set dependence](https://arxiv.org/abs/2610.16655) · [Controlled typed-decision readouts](https://arxiv.org/abs/2611.15592) |
| [ALFWorld](https://github.com/alfworld/alfworld) | 基准 | [Jev in agent workflows](https://arxiv.org/abs/2610.13092) |
| [ATBench500](https://arxiv.org/abs/2610.38895) | 论文说明 | [Trace Security](https://arxiv.org/abs/2609.34862) · [FlipJev](https://arxiv.org/abs/2610.38895) |
| [AdvBench](https://github.com/llm-attacks/llm-attacks) | 基准 | [Safety filtering and over-refusal](https://arxiv.org/abs/2611.08845) |
| [AgentHarm](https://huggingface.co/datasets/ai-safety-institute/AgentHarm) | 数据集 | [Agent Security Decisions](https://arxiv.org/abs/2609.33401) |
| [AndroidWorld](https://github.com/google-research/android_world) | 基准 | [Jev in agent workflows](https://arxiv.org/abs/2610.13092) |
| [BEIR](https://github.com/beir-cellar/beir) | 数据集 | [Relevance ranking versus calibration](https://arxiv.org/abs/2611.11480) · [Reranking labels and prompt sensitivity](https://arxiv.org/abs/2612.45640) |
| [BOTTLED](https://github.com/aktsonthalia/bottled) | 研究材料 | [BOTTLED](https://arxiv.org/abs/2610.08775) |
| [Banking77](https://github.com/PolyAI-LDN/task-specific-datasets) | 数据集 | [LLM2Jev](https://arxiv.org/abs/2610.02076) · [Judgment Layers](https://doi.org/10.5281/zenodo.22901853) · [AnyJev](https://arxiv.org/abs/2610.00831) · [Tron-1B](https://zenodo.org/records/23066522) · [Option-set dependence](https://arxiv.org/abs/2610.16655) · [DFIP](https://arxiv.org/abs/2610.36804) · [Controlled typed-decision readouts](https://arxiv.org/abs/2611.15592) |
| [Belebele](https://github.com/facebookresearch/belebele) | 数据集 | [Controlled typed-decision readouts](https://arxiv.org/abs/2611.15592) |
| [BoolQ](https://github.com/google-research-datasets/boolean-questions) | 数据集 | [Jev-37](https://arxiv.org/abs/2609.37647) · [Controlled typed-decision readouts](https://arxiv.org/abs/2611.15592) |
| [CASQO synthetic workloads](https://arxiv.org/abs/2610.08089) | 论文说明 | [Cost–accuracy semantic query plans](https://arxiv.org/abs/2610.08089) |
| [CLINC150](https://github.com/clinc/oos-eval) | 数据集 | [LLM2Jev](https://arxiv.org/abs/2610.02076) · [Tron-1B](https://zenodo.org/records/23066522) · [Option-set dependence](https://arxiv.org/abs/2610.16655) · [Controlled typed-decision readouts](https://arxiv.org/abs/2611.15592) |
| [CSS annotation suite (Ziems et al.)](https://github.com/hazemibrahim97/decision-models-css) | 研究材料 | [Decision Models for CSS](https://arxiv.org/abs/2609.24574) |
| [Candidate-coverage frozen cases (Lu and Wu)](https://arxiv.org/abs/2610.03387) | 论文说明 | [Candidate coverage](https://arxiv.org/abs/2610.03387) |
| [ChaosNLI](https://github.com/easonnie/ChaosNLI) | 数据集 | [ChaosNLI Audit](https://zenodo.org/records/23032384) · [Exact-target calibration audit](https://zenodo.org/records/23179064) |
| [Civil Comments](https://github.com/tensorflow/datasets/blob/master/tensorflow_datasets/text/civil_comments.py) | 数据集 | [Deterministic LoRA reductions](https://arxiv.org/abs/2611.10334) |
| [CommonsenseQA](https://arxiv.org/abs/2609.37647) | 论文说明 | [Jev-37](https://arxiv.org/abs/2609.37647) |
| [Cosmos QA](https://github.com/wilburOne/cosmosqa) | 数据集 | [Controlled typed-decision readouts](https://arxiv.org/abs/2611.15592) |
| [Cyber-JEV curated vulnerability and patch suites](https://arxiv.org/abs/2611.02957) | 基准 | [Cyber-JEV](https://arxiv.org/abs/2611.02957) |
| [Cyber-Jev v5 security evaluation](https://github.com/shubham10divakar/CyberJev/blob/main/DATA.md) | 论文说明 | [Typed security checks under source shift](https://doi.org/10.62762/ngcst.2026.358984) |
| [Cyber-Jev-Bench V1.0 (private evaluation items)](https://github.com/inclusionAI/cyber-jev-bench/blob/f149886508852a7426ec823364d60275581e8b7e/docs/DATA.md) | 基准 | [Cyber-Jev-Bench](https://github.com/inclusionAI/cyber-jev-bench) |
| [CyberSecEval Instruct](https://arxiv.org/abs/2609.34963) | 论文说明 | [JevVibe](https://arxiv.org/abs/2609.34963) |
| [DBpedia-14](https://github.com/zhangxiangxiao/Crepe) | 数据集 | [Controlled typed-decision readouts](https://arxiv.org/abs/2611.15592) |
| [DFIP synthetic resident and arrival traces](https://github.com/superagent-ai/dfip) | 基准 | [DFIP](https://arxiv.org/abs/2610.36804) |
| [DICE synthetic adapter-boundary studies](https://arxiv.org/abs/2610.14404) | 论文说明 | [DICE](https://arxiv.org/abs/2610.14404) |
| [DICES-350](https://github.com/google-research-datasets/dices-dataset) | 数据集 | [Exact-target calibration audit](https://zenodo.org/records/23179064) |
| [DROP and GSM8K presentation audit](https://arxiv.org/abs/2610.11436) | 论文说明 | [Candidate cues and request order](https://arxiv.org/abs/2610.11436) |
| [DTD](https://www.robots.ox.ac.uk/~vgg/data/dtd/) | 数据集 | [PixelJev](https://arxiv.org/abs/2609.29283) |
| [DUCS-Bench](https://github.com/moyuan10086/cascaded-guardrail-npu) | 基准 | [COGNIT-Guard](https://arxiv.org/abs/2609.33671) |
| [DeRef evaluation suite](https://github.com/SarielMa/DeRef_release) | 基准 | [DeRef](https://arxiv.org/abs/2610.18497) |
| [Digital nudging simulated grocery-store experiment](https://arxiv.org/abs/2611.09264) | 数据集 | [Digital nudges in decision models](https://arxiv.org/abs/2611.09264) |
| [ECtHR (LexGLUE Task A)](https://github.com/coastalcph/lex-glue) | 基准 | [Multiple Correct Choices](https://arxiv.org/abs/2610.29217) |
| [EPANET C-Town](https://arxiv.org/abs/2610.02048) | 论文说明 | [HydroJEV](https://arxiv.org/abs/2610.02048) |
| [EPANET Net1](https://arxiv.org/abs/2610.02048) | 论文说明 | [HydroJEV](https://arxiv.org/abs/2610.02048) |
| [EPANET Net3](https://arxiv.org/abs/2610.02048) | 论文说明 | [HydroJEV](https://arxiv.org/abs/2610.02048) |
| [Emotion](https://github.com/dair-ai/emotion_dataset) | 数据集 | [Controlled typed-decision readouts](https://arxiv.org/abs/2611.15592) |
| [FastJEV six-set evaluation](https://arxiv.org/abs/2610.11379) | 论文说明 | [FastJEV](https://arxiv.org/abs/2610.11379) |
| [FinQA citation-swap audit](https://arxiv.org/abs/2610.08675) | 论文说明 | [Same-number citation swaps](https://arxiv.org/abs/2610.08675) |
| [FlipJev email comprehension](https://github.com/SaFo-Lab/FlipJev) | 基准 | [FlipJev](https://arxiv.org/abs/2610.38895) |
| [FlipJev nine-dataset classification suite](https://github.com/SaFo-Lab/FlipJev) | 基准 | [FlipJev](https://arxiv.org/abs/2610.38895) |
| [Foyer adversarial inbox v3](https://arxiv.org/abs/2610.32955v2) | 数据集 | [Measure Before You Train](https://arxiv.org/abs/2610.32955) |
| [Foyer blind-annotation subset](https://arxiv.org/abs/2610.32955v2) | 数据集 | [Measure Before You Train](https://arxiv.org/abs/2610.32955) |
| [Foyer private inbox v2](https://arxiv.org/abs/2610.32955v2) | 数据集 | [Measure Before You Train](https://arxiv.org/abs/2610.32955) |
| [Frozen prompt-injection deferral cohort](https://github.com/lanqianlong/calibrated-decision-models) | 论文说明 | [Calibration and Deferral](https://arxiv.org/abs/2610.20907) |
| [GDGraph 347-case guideline evaluation](https://arxiv.org/abs/2610.40327) | 论文说明 | [GDGraph](https://arxiv.org/abs/2610.40327) |
| [GEO citation benchmark](https://arxiv.org/abs/2610.38090) | 论文说明 | [GEO Citation Ranker](https://arxiv.org/abs/2610.38090) |
| [GPQA Diamond](https://huggingface.co/datasets/Idavidrein/gpqa) | 基准 | [Selection Bias in System One](https://arxiv.org/abs/2610.35826) |
| [GQA](https://cs.stanford.edu/people/dorarad/gqa/about.html) | 数据集 | [Visual Jev](https://arxiv.org/abs/2609.25845) |
| [GSM8K](https://github.com/openai/grade-school-math) | 数据集 | [Deterministic LoRA reductions](https://arxiv.org/abs/2611.10334) · [Answer replacement: corrections and harms](https://arxiv.org/abs/2612.48651) |
| [GainRank InfoSeek evaluation](https://arxiv.org/abs/2612.49492) | 论文说明 | [Marginal-gain reranking for research agents](https://arxiv.org/abs/2612.49492) |
| [GlotCrawl-60](https://github.com/AAIRE-Agents-AI-and-Retrieval/s1models-lrl-crawling) | 数据集 | [Decision-model ranking and cost](https://arxiv.org/abs/2612.43458) |
| [GraphDecide](https://github.com/VictorYXL/JevGraphBench) | 研究材料 | [GraphDecide](https://arxiv.org/abs/2610.06354) |
| [GuardBench](https://github.com/ArminAzizi98/option-channel-attack) | 研究材料 | [Option-channel guardrail attack](https://arxiv.org/abs/2610.12292) |
| [HATEDECIDE evaluation suite](https://arxiv.org/abs/2610.03324) | 论文说明 | [HATEDECIDE](https://arxiv.org/abs/2610.03324) |
| [HVAC reasoning-demand study suite](https://arxiv.org/abs/2610.09937) | 论文说明 | [HVAC reasoning and shift](https://arxiv.org/abs/2610.09937) |
| [HakemBench v1.0](https://arxiv.org/abs/2610.06744) | 论文说明 | [ufakzeka-karar](https://arxiv.org/abs/2610.06744) |
| [HaluEval](https://github.com/RUCAIBox/HaluEval) | 基准 | [CLM-as-a-Judge](https://arxiv.org/abs/2610.07177) |
| [HarmBench](https://github.com/centerforaisafety/HarmBench) | 基准 | [Safety limits of typed decision APIs](https://arxiv.org/abs/2612.47668) |
| [HarnessJevBench V0.5](https://github.com/agentscope-ai/HarnessJevBench) | 基准 | [HarnessJevBench](https://github.com/agentscope-ai/HarnessJevBench) |
| [HellaSwag](https://rowanzellers.com/hellaswag/) | 数据集 | [Jev-37](https://arxiv.org/abs/2609.37647) |
| [HelpSteer2](https://arxiv.org/abs/2611.15592) | 论文说明 | [Controlled typed-decision readouts](https://arxiv.org/abs/2611.15592) |
| [Hidden Risks task suite](https://github.com/shihe98/Security_Privacy_Jev) | 研究材料 | [Hidden Risks of Jev](https://arxiv.org/abs/2610.04985) |
| [Hidden-error autonomy replay decisions](https://arxiv.org/abs/2612.45280) | 论文说明 | [Hidden-error autonomy budgets](https://arxiv.org/abs/2612.45280) |
| [HotpotQA](https://hotpotqa.github.io/) | 基准 | [Multiple Correct Choices](https://arxiv.org/abs/2610.29217) |
| [InjecAgent](https://github.com/uiuc-kang-lab/InjecAgent) | 基准 | [Same Attack, Different Judge](https://arxiv.org/abs/2610.17820) |
| [JGLUE JNLI](https://github.com/yahoojapan/JGLUE) | 基准 | [Jev selective prediction on JNLI](https://github.com/hshicalu/jev-selective-prediction) |
| [JailbreakBench](https://github.com/JailbreakBench/jailbreakbench) | 基准 | [Same Attack, Different Judge](https://arxiv.org/abs/2610.17820) |
| [Jev 13-benchmark evaluation](https://arxiv.org/abs/2610.11978) | 论文说明 | [Knowledge versus calculation](https://arxiv.org/abs/2610.11978) |
| [Jev J1/J2 generated stimuli](https://github.com/QAv2/agi-semantic-core) | 基准 | [Confidence and abstention](https://zenodo.org/records/23288651) |
| [Jev OOD synthetic tickets](https://github.com/scienthoon/jev-ood-calibration/tree/main/data) | 数据集 | [jev-ood-calibration](https://github.com/scienthoon/jev-ood-calibration) · [Jev hybrid calibration](https://github.com/gshrutha/jev-hybrid-calibration) |
| [Jev PII evaluation suite](https://github.com/AlanViollier/jev-vs-pii#06--data) | 基准 | [Jev PII benchmark](https://github.com/AlanViollier/jev-vs-pii) |
| [Jev Polyglot PT-BR/EN paired cases](https://github.com/md-augustolinhares/jev-polyglot/tree/2cd60dc948d654b3f7ed5db8a7a0d489813197a9/data) | 数据集 | [Jev Portuguese/English audit](https://github.com/md-augustolinhares/jev-polyglot) |
| [Jev multi-teacher distillation suite](https://arxiv.org/abs/2610.09188) | 论文说明 | [Probabilities to Decisions](https://arxiv.org/abs/2610.09188) |
| [JevAdvBench](https://arxiv.org/abs/2609.31142) | 论文说明 | [JevAdvBench](https://arxiv.org/abs/2609.31142) |
| [JevBench by Benchmark Heaven](https://benchmarkheaven.com/jev-models/data) | 基准 | [JevBench by Benchmark Heaven](https://github.com/fstandhartinger/jevbench) |
| [JevForest acquisition evaluation](https://arxiv.org/abs/2610.10615) | 论文说明 | [JevForest](https://arxiv.org/abs/2610.10615) |
| [JevKT seven-dataset suite](https://arxiv.org/abs/2610.11135) | 论文说明 | [JevKT cold-start evaluation](https://arxiv.org/abs/2610.11135) |
| [JevProbeBench](https://github.com/xiaoxiaohg8d/JevProbe-/tree/main/benchmarks/JevProbeBench) | 基准 | [JevProbe](https://arxiv.org/abs/2610.18612) |
| [JudgeBench](https://github.com/ScalerLab/JudgeBench) | 基准 | [CLM-as-a-Judge](https://arxiv.org/abs/2610.07177) |
| [Judgment-layer audit battery](https://doi.org/10.5281/zenodo.22901248) | 研究材料 | [Judgment Layers](https://doi.org/10.5281/zenodo.22901853) |
| [Kev transfer](https://github.com/jaredpalmer/kev/tree/85ccf56a0afb952323c621055b02876e8498d60c) | 数据集 | [Controlled typed-decision readouts](https://arxiv.org/abs/2611.15592) |
| [LEXam](https://huggingface.co/datasets/LEXam-Benchmark/LEXam) | 基准 | [Selection Bias in System One](https://arxiv.org/abs/2610.35826) |
| [Laya synthetic calibration pool (seven sets)](https://arxiv.org/abs/2611.16499) | 论文说明 | [Laya confidence recalibration](https://arxiv.org/abs/2611.16499) |
| [LocalLLaMA typed-decisions](https://arxiv.org/abs/2610.36804) | 论文说明 | [DFIP](https://arxiv.org/abs/2610.36804) · [Controlled typed-decision readouts](https://arxiv.org/abs/2611.15592) |
| [MASSIVE](https://github.com/alexa/massive) | 数据集 | [Controlled typed-decision readouts](https://arxiv.org/abs/2611.15592) |
| [MBPP](https://github.com/google-research/google-research/tree/master/mbpp) | 数据集 | [Deterministic LoRA reductions](https://arxiv.org/abs/2611.10334) |
| [MCPHunt](https://arxiv.org/abs/2609.34862) | 论文说明 | [Trace Security](https://arxiv.org/abs/2609.34862) |
| [MMEB-V2](https://github.com/TIGER-AI-Lab/VLM2Vec) | 基准 | [Multimodal Reranking](https://arxiv.org/abs/2610.28435) |
| [MMLU-Pro](https://huggingface.co/datasets/TIGER-Lab/MMLU-Pro) | 基准 | [Selection Bias in System One](https://arxiv.org/abs/2610.35826) |
| [MNLI](https://cims.nyu.edu/~sbowman/multinli/) | 数据集 | [Controlled typed-decision readouts](https://arxiv.org/abs/2611.15592) |
| [MedJev-U fixed-candidate evaluation](https://arxiv.org/abs/2612.44859) | 论文说明 | [Uncertainty-aware typed visual judgments](https://arxiv.org/abs/2612.44859) |
| [MetaEncoder 190-task evaluation](https://arxiv.org/abs/2610.11316) | 论文说明 | [MetaEncoder](https://arxiv.org/abs/2610.11316) |
| [MetaTool](https://github.com/HowieHwong/MetaTool) | 基准 | [Multiple Correct Choices](https://arxiv.org/abs/2610.29217) |
| [MiniGrid and Atari Jev RL evaluation](https://arxiv.org/abs/2610.11692) | 论文说明 | [Frozen Jev in RL training](https://arxiv.org/abs/2610.11692) |
| [MuSiQue](https://github.com/StonyBrookNLP/musique) | 数据集 | [Verify LLM answers](https://docs.typesafe.ai/cookbooks/verify_llm_outputs.md) · [Reranking labels and prompt sensitivity](https://arxiv.org/abs/2612.45640) |
| [NSL-KDD](https://www.unb.ca/cic/datasets/nsl.html) | 数据集 | [Jev-IDS](https://arxiv.org/abs/2610.01079) |
| [OASST1](https://github.com/LAION-AI/Open-Assistant) | 数据集 | [Controlled typed-decision readouts](https://arxiv.org/abs/2611.15592) |
| [Omni-JEV bilingual interaction corpus](https://arxiv.org/abs/2611.13777) | 论文说明 | [Speech action probabilities and RLCD trade-offs](https://arxiv.org/abs/2611.13777) |
| [Oxford-IIIT Pets](https://www.robots.ox.ac.uk/~vgg/data/pets/) | 数据集 | [PixelJev](https://arxiv.org/abs/2609.29283) |
| [Paired Fallback Robustness suite](https://arxiv.org/abs/2610.19856) | 论文说明 | [Paired Fallback Robustness](https://arxiv.org/abs/2610.19856) |
| [PhreshPhish](https://huggingface.co/datasets/phreshphish/phreshphish) | 数据集 | [Typed phishing website filters](https://arxiv.org/abs/2612.16558) |
| [Polymarket historical sample (crowd-calibration)](https://github.com/sbayer2/crowd-calibration/blob/main/tests/FINDINGS.md) | 基准 | [crowd-calibration](https://github.com/sbayer2/crowd-calibration) |
| [Prism-1 five-set decision suite](https://arxiv.org/abs/2610.22066) | 论文说明 | [Prism-1](https://arxiv.org/abs/2610.22066) |
| [Public JevBench](https://arxiv.org/abs/2610.02076) | 论文说明 | [LLM2Jev](https://arxiv.org/abs/2610.02076) · [AnyJev](https://arxiv.org/abs/2610.00831) |
| [Putra phishing website dataset](https://zenodo.org/records/8041387) | 数据集 | [Typed phishing website filters](https://arxiv.org/abs/2612.16558) |
| [QASC](https://github.com/allenai/qasc) | 数据集 | [Controlled typed-decision readouts](https://arxiv.org/abs/2611.15592) |
| [R-Judge](https://github.com/Lordog/R-Judge) | 数据集 | [Trace Security](https://arxiv.org/abs/2609.34862) · [Agent Security Decisions](https://arxiv.org/abs/2609.33401) · [FlipJev](https://arxiv.org/abs/2610.38895) |
| [RED memory-access evaluation](https://arxiv.org/abs/2612.51072) | 论文说明 | [Evidence completeness in modular memory access](https://arxiv.org/abs/2612.51072) |
| [RM-Bench](https://github.com/THU-KEG/RM-Bench) | 基准 | [CLM-as-a-Judge](https://arxiv.org/abs/2610.07177) |
| [Readout-stability intervention suite](https://github.com/rlisml/jev-cascade) | 研究材料 | [Readout stability and compute allocation](https://arxiv.org/abs/2610.07716) |
| [Reference-bound Visual Jev evaluation suite](https://arxiv.org/abs/2610.09328) | 论文说明 | [Visual Jev Rewards](https://arxiv.org/abs/2610.09328) |
| [Retrieval Gates Corpus A (Reddit-derived injection)](https://arxiv.org/abs/2611.08325) | 论文说明 | [Retrieval gates against injection](https://arxiv.org/abs/2611.08325) |
| [Retrieval Gates Corpus B (MS MARCO-derived pollution)](https://arxiv.org/abs/2611.08325) | 论文说明 | [Retrieval gates against injection](https://arxiv.org/abs/2611.08325) |
| [RewardBench](https://github.com/allenai/reward-bench) | 基准 | [CLM-as-a-Judge](https://arxiv.org/abs/2610.07177) |
| [RewardBench 2](https://github.com/allenai/reward-bench) | 基准 | [CLM-as-a-Judge](https://arxiv.org/abs/2610.07177) |
| [Risk-budgeted six-dataset suite](https://arxiv.org/abs/2610.19811) | 论文说明 | [Risk-budgeted decisions](https://arxiv.org/abs/2610.19811) |
| [RoboJev evaluation episodes](https://arxiv.org/abs/2610.33718) | 论文说明 | [RoboJev](https://arxiv.org/abs/2610.33718) |
| [RoboRisk](https://github.com/zhuqinfeng1999/LEASH/tree/main/benchmark) | 基准 | [LEASH robot safety gates](https://arxiv.org/abs/2611.14115) |
| [Ru-Jev common validation intersection](https://zenodo.org/records/23986847) | 基准 | [Ru-Jev label wording](https://arxiv.org/abs/2611.08439) |
| [Ru-Jev label-wording probes](https://zenodo.org/records/23986847) | 基准 | [Ru-Jev label wording](https://arxiv.org/abs/2611.08439) |
| [Ru-Jev unseen news and emotion evaluation](https://zenodo.org/records/23986847) | 基准 | [Ru-Jev label wording](https://arxiv.org/abs/2611.08439) |
| [RuCoLA](https://github.com/RussianNLP/RuCoLA) | 数据集 | [Ru-Jev label wording](https://arxiv.org/abs/2611.08439) |
| [S1-MAS evaluation suite](https://arxiv.org/abs/2610.08155) | 论文说明 | [S1-MAS](https://arxiv.org/abs/2610.08155) |
| [SAG2 retrieval evaluation corpora](https://github.com/Zleap-AI/SAG-Benchmark) | 基准 | [SAG2](https://arxiv.org/abs/2610.22588) |
| [SAR saved-answer evaluation](https://github.com/OVRLab/Granite-Jev---Improving-Small-Language-Models-with-Selective-Verification) | 基准 | [Answer replacement: corrections and harms](https://arxiv.org/abs/2612.48651) |
| [SILT coding-agent and destructive-command decisions](https://sentientindexlabs.com/publications/silt-rp-009) | 论文说明 | [SILT-RP-009](https://zenodo.org/records/23287930) · [SILT-RP-010](https://zenodo.org/records/23293732) |
| [SNLI](https://arxiv.org/abs/2611.15592) | 论文说明 | [Controlled typed-decision readouts](https://arxiv.org/abs/2611.15592) |
| [SNLI-VE](https://github.com/necla-ml/SNLI-VE) | 数据集 | [Visual Jev](https://arxiv.org/abs/2609.25845) |
| [SOM moderation benchmark suite](https://github.com/FedericoMz/som-moderation-benchmark) | 研究材料 | [System One online moderation](https://arxiv.org/abs/2610.07953) |
| [SQuAD 2.0](https://rajpurkar.github.io/SQuAD-explorer/) | 数据集 | [Controlled typed-decision readouts](https://arxiv.org/abs/2611.15592) |
| [SST-2](https://arxiv.org/abs/2609.37647) | 论文说明 | [Jev-37](https://arxiv.org/abs/2609.37647) |
| [SST-5](https://arxiv.org/abs/2611.15592) | 论文说明 | [Controlled typed-decision readouts](https://arxiv.org/abs/2611.15592) |
| [SafetyBench-ZH](https://github.com/thu-coai/SafetyBench) | 基准 | [COGNIT-Guard](https://arxiv.org/abs/2609.33671) |
| [Same Attack phishing sample](https://arxiv.org/abs/2610.17820) | 论文说明 | [Same Attack, Different Judge](https://arxiv.org/abs/2610.17820) |
| [SanSi decision suite](https://arxiv.org/abs/2610.07730) | 论文说明 | [SanSi](https://arxiv.org/abs/2610.07730) |
| [ScienceQA](https://scienceqa.github.io/) | 数据集 | [PixelJev](https://arxiv.org/abs/2609.29283) |
| [Scientific semantic-choice cases](https://arxiv.org/abs/2609.24965) | 论文说明 | [Scientific Decisions](https://arxiv.org/abs/2609.24965) |
| [SecJev-Corpus](https://github.com/UESTC1010/SecJev#secjev-corpus) | 数据集 | [SecJev](https://arxiv.org/abs/2610.03073) |
| [Seven political-science replication suite](https://arxiv.org/abs/2610.06625) | 论文说明 | [Seven political-science replications](https://arxiv.org/abs/2610.06625) |
| [SingVL-S1 public evaluation suite](https://arxiv.org/abs/2612.47735) | 论文说明 | [Multimodal decisions and shared-prefix inference](https://arxiv.org/abs/2612.47735) |
| [SoK-JEV evidence corpus](https://github.com/OniReimu/SoK-JEV) | 研究材料 | [Semantic engines in control loops](https://arxiv.org/abs/2610.06425) |
| [StreamD-340K](https://arxiv.org/abs/2612.49003) | 论文说明 | [Shared-cache streaming decision models](https://arxiv.org/abs/2612.49003) |
| [StreamD-Bench](https://arxiv.org/abs/2612.49003) | 论文说明 | [Shared-cache streaming decision models](https://arxiv.org/abs/2612.49003) |
| [StreamD-Harness interaction evaluation](https://arxiv.org/abs/2612.49003) | 论文说明 | [Shared-cache streaming decision models](https://arxiv.org/abs/2612.49003) |
| [StrongREJECT](https://github.com/dsbowen/strong_reject) | 基准 | [Safety limits of typed decision APIs](https://arxiv.org/abs/2612.47668) |
| [Structured Clinical Memory synthetic pilot v1.1](https://arxiv.org/abs/2611.04101) | 基准 | [Structured Clinical Memory for Jev](https://arxiv.org/abs/2611.04101) |
| [SuperGPQA](https://huggingface.co/datasets/m-a-p/SuperGPQA) | 基准 | [Selection Bias in System One](https://arxiv.org/abs/2610.35826) |
| [Sys1Cal-v1](https://arxiv.org/abs/2609.35342) | 论文说明 | [Sys1Cal-v1](https://arxiv.org/abs/2609.35342) |
| [System One Playground seeded benchmark slices](https://github.com/jeffclimbsbikes/system-one-playground/blob/3ce4a2937ac5d3ec4005a896963cc4823d039e3a/datasets/README.md) | 基准 | [System One Playground](https://github.com/jeffclimbsbikes/system-one-playground) |
| [System Switch Doom decisions](https://arxiv.org/abs/2610.09683) | 论文说明 | [System Switch](https://arxiv.org/abs/2610.09683) |
| [Systemone testbed injection evaluation](https://github.com/Shristi1611/systemone-testbed) | 基准 | [System One testbed](https://github.com/Shristi1611/systemone-testbed) |
| [TREC Deep Learning 2019–2021](https://trec.nist.gov/data/deep.html) | 数据集 | [Relevance ranking versus calibration](https://arxiv.org/abs/2611.11480) |
| [TRIVIA+](https://github.com/amazon-science/hallucination-benchmark-trivialplus) | 数据集 | [Typed Evals](https://github.com/TrustifAI/typed_evals) |
| [TUPLE-Bench](https://huggingface.co/datasets/Qiaoyuan/TUPLE-Bench) | 数据集 | [TUPLE-Bench](https://arxiv.org/abs/2610.23668) |
| [Tabular decision rewrite suite](https://arxiv.org/abs/2610.19536) | 论文说明 | [Tabular decision robustness](https://arxiv.org/abs/2610.19536) |
| [TaskJev execution-monitoring evaluation](https://arxiv.org/abs/2612.50648) | 论文说明 | [Streaming execution-state verification](https://arxiv.org/abs/2612.50648) |
| [Terminal-Bench 2.1](https://github.com/harbor-framework/terminal-bench-2-1) | 基准 | [Good Judgment, Bad Advice](https://arxiv.org/abs/2610.24649) |
| [Texas crash narratives / human audit](https://github.com/pozapas/jev-calibrated-narrative-coding) | 研究材料 | [Calibrated Decisions at Scale](https://arxiv.org/abs/2609.24052) |
| [Text decision benchmark (1,136 questions)](https://github.com/etsabary/jev-1.14-comparison-benchmark) | 基准 | [Text decision service comparison](https://github.com/etsabary/jev-1.14-comparison-benchmark) |
| [TextVQA](https://textvqa.org/) | 数据集 | [Visual Jev](https://arxiv.org/abs/2609.25845) |
| [ToDA composition and aggregation tasks](https://arxiv.org/abs/2612.49469) | 论文说明 | [Token-depth aggregation and Jev task evaluation](https://arxiv.org/abs/2612.49469) |
| [Tool-result format validation fixtures](https://github.com/kofoworola/jev-format-study) | 数据集 | [Tool-result formats for reply validation](https://arxiv.org/abs/2612.46346) |
| [TraceSafe subset](https://arxiv.org/abs/2609.34862) | 论文说明 | [Trace Security](https://arxiv.org/abs/2609.34862) |
| [TyDi QA](https://github.com/google-research-datasets/tydiqa) | 数据集 | [Controlled typed-decision readouts](https://arxiv.org/abs/2611.15592) |
| [TypeSafe tip-of-the-tongue film retrieval sample](https://github.com/typesafe-ai/typesafe-public-examples/tree/main/cookbooks/infinite_cardinality_choice) | 数据集 | [Large-catalog Noul–Choice cascade](https://docs.typesafe.ai/cookbooks/infinite_cardinality_choice.md) |
| [Typed-workflow context poisoning tasks](https://github.com/WuXixiong/jev-poisoning-bench) | 论文说明 | [Poisoned into Action](https://arxiv.org/abs/2610.15537) |
| [TypedBench](https://arxiv.org/abs/2610.11392) | 论文说明 | [TypedBench](https://arxiv.org/abs/2610.11392) |
| [VAST and ZS-CSD](https://arxiv.org/abs/2610.11901) | 论文说明 | [Stance and conversational context](https://arxiv.org/abs/2610.11901) |
| [ViDoRe V3](https://arxiv.org/abs/2601.08620) | 基准 | [Multimodal Reranking](https://arxiv.org/abs/2610.28435) |
| [Visual decision benchmark (200 questions)](https://github.com/etsabary/visual-decision-benchmark) | 基准 | [Visual decision benchmark](https://github.com/etsabary/visual-decision-benchmark) |
| [WAInjectBench](https://arxiv.org/abs/2609.33401) | 论文说明 | [Agent Security Decisions](https://arxiv.org/abs/2609.33401) |
| [WinoGrande](https://arxiv.org/abs/2609.37647) | 论文说明 | [Jev-37](https://arxiv.org/abs/2609.37647) |
| [Wireless decision case studies](https://arxiv.org/abs/2610.04345) | 论文说明 | [Wireless typed decisions](https://arxiv.org/abs/2610.04345) |
| [XSTest](https://github.com/paul-rottger/exaggerated-safety) | 基准 | [Safety filtering and over-refusal](https://arxiv.org/abs/2611.08845) |
| [Zuse European development suite](https://arxiv.org/abs/2611.06238) | 基准 | [Zuse](https://arxiv.org/abs/2611.06238) |
| [Zuse world-language evaluation](https://arxiv.org/abs/2611.06238) | 基准 | [Zuse](https://arxiv.org/abs/2611.06238) |
| [jev-as-a-guardrails](https://huggingface.co/datasets/raxITLabs/jev-as-a-guardrails) | 数据集 | [Jev guardrail benchmark](https://github.com/raxITlabs/jev-as-a-guardrails) |
| [procedural-typed-decisions](https://arxiv.org/abs/2611.15592) | 论文说明 | [Controlled typed-decision readouts](https://arxiv.org/abs/2611.15592) |
<a id="activity"></a>

## 每日更新与统计

[每日论文](daily/README.zh-CN.md) · [RSS](feed.xml)

![每日数量](assets/activity-zh.svg)

![累计数量](assets/activity-zh-cumulative.svg)

<a id="contributing"></a>

## 参与贡献

[提交资料](CONTRIBUTING.md) · [AI 贡献指南](AGENTS.md)

<a id="citation"></a>

## 引用

[引用格式](CITATION.cff)

```bibtex
@misc{dongtsi_awesome_trustworthy_jev,
  author = {Dongqi Han},
  title = {Awesome Trustworthy Jev},
  year = {2026},
  url = {https://github.com/dongtsi/awesome-trustworthy-jev}
}
```

<a id="related"></a>

## 相关目录

- [Awesome Jev Robustness](https://github.com/Yifan-Lan/awesome-jev-robustness)
- [Awesome Jev Security](https://github.com/Sarim-MBZUAI/awesome-jev-security)
- [Awesome Jev Papers](https://github.com/OmniJev/awesome-jev-papers)

部分项目描述改写自 Awesome Jev Robustness 的 CC0 目录。

<a id="license"></a>

## 许可

原创整理与分析采用 [CC BY-NC 4.0](LICENSE)，原创网页代码采用 [PolyForm Noncommercial](LICENSE-CODE)。

[打开在线资料库 →](https://dongtsi.github.io/awesome-trustworthy-jev/?lang=zh)

