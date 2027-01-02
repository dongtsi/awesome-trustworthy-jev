# 每日论文

按论文首次公开发表日期排列。

## 2026-12-31

- [Cyber-Jev: A Calibrated Typed-Decision Cross-Encoder for Application-Layer Security Checks under Out-of-Domain Evaluation](https://doi.org/10.62762/ngcst.2026.358984) — 训练22.7M交叉编码器判断HTTP攻击、提示注入及钓鱼URL。留出来源评测支持HTTP排序改善，但提示注入落后于TF-IDF，钓鱼检测相对仅长度基线的优势尚不明确。 `评测` · [PDF](https://www.icck.org/article/abs/ngcst.2026.358984.pdf) · [代码](https://github.com/shubham10divakar/CyberJev)
- [Retrieve, Expand, Decide: A Modular Design Framework for Long-Term Memory Access](https://arxiv.org/abs/2612.51072) — 将记忆访问拆为检索、扩展与决策。在相同候选池上，类型化评审器以更多输出段落换取更高证据完整率；移除桥接证据的受控实验显示Jev判断依赖其他段落。 `评测` · [PDF](https://arxiv.org/pdf/2612.51072v1)
- [TaskJev: Streaming Execution Monitoring for Hierarchical Robotic Agents](https://arxiv.org/abs/2612.50648) — 用有界注意力窗口和循环记忆判断机器人执行中的等待、成功与失败。相同规划器下减少监控调用；实机成功次数从12/90增至19/90，耗时只按成功回合统计。 `评测` · [PDF](https://arxiv.org/pdf/2612.50648v1)
- [Activation Probe-Guided Soft-Tokens for CBRNE Safety and Scientific Utility](https://arxiv.org/abs/2612.49577) — 评测风险监测与符合策略的响应控制，并将Jev作为分类基线。摘要报告安全遵从与科学任务效用的改善；具体基准与实验材料仍待详审。 `评测` · [PDF](https://arxiv.org/pdf/2612.49577v1)

## 2026-12-30

- [Which Bridges to Follow? Better Candidate Selection Fixes the Weak Step in Judged Multi-Hop Retrieval](https://zenodo.org/records/25817387) — 研究多跳检索扩展候选中哪些段落能送达评审器。作者报告小型学习选择器和无训练排序融合配合本地4B评审器可找回缺失证据；已核对原始摘要与仓库说明，全文仍待审。 `评测` · [PDF](https://zenodo.org/api/records/25817387/files/which-bridges-to-follow.pdf/content) · [代码](https://github.com/AlexLerman/which-bridges)
- [GainRank: Marginal-Gain Reranking for Deep-Research Agents](https://arxiv.org/abs/2612.49492) — 根据智能体已访问的证据重排候选。100题概念验证比较Jev与其他在线评审器；紧凑GainRank模型使用Qwen3.5-27B标签训练，并非蒸馏Jev输出。 `评测` · [PDF](https://arxiv.org/pdf/2612.49492v1)
- [Token-Depth Aggregation: Reading Task Information from the Intermediate Layers of Frozen Language Models](https://arxiv.org/abs/2612.49469) — 以训练的聚合模块读取中间层词元表征。五类任务揭示Jev 1.14在计数、亲属关系和中性情感上的不足；对照条件是任务训练模型与零样本服务。 `评测` · [PDF](https://arxiv.org/pdf/2612.49469v1)
- [Typed Streaming Decisions for Proactive Video Interaction](https://arxiv.org/abs/2612.49003) — 以类型化决策和共享视频缓存，将流式视频识别与响应规则分开。在规划器、负载和GPU预算匹配时，StreamD-Harness相对轮询提高InteractionBench 5.91分。 `评测` · [PDF](https://arxiv.org/pdf/2612.49003v1)
- [Selective Answer Replacement in Frozen Language Models](https://arxiv.org/abs/2612.48651) — 研究Jev在贪心回答与一次独立采样之间的选择。准确率提升伴随正确答案被误替换；开发集选出的替换边际未证明优于直接选择高分答案。 `评测` · [PDF](https://arxiv.org/pdf/2612.48651v1) · [代码](https://github.com/OVRLab/Granite-Jev---Improving-Small-Language-Models-with-Selective-Verification)
- [SingVL-S1: Unified Multimodal Decision Models with Efficient Shared-Prefix Parallel Inference](https://arxiv.org/abs/2612.47735) — 将Choice、Noul与Score统一到4B/27B多模态决策模型。块双向注意力与隔离的问题分支支持共享前缀推理，并报告文本和视觉评测结果。 `评测` · [PDF](https://arxiv.org/pdf/2612.47735v1)
- [ChoiceBreak: Jailbreaking Decision Models into Writing Harmful Content](https://arxiv.org/abs/2612.47668) — 评测五家厂商的类型化决策接口在连续调用下产生不安全自由文本的风险。报告中Jev 1.13在HarmBench上的攻击成功率为82.5%，表明类型约束本身不能保证安全。 `评测` · [PDF](https://arxiv.org/pdf/2612.47668v1)

## 2026-12-28

- [A Second Look at System One: What Reranking Benchmarks Miss](https://arxiv.org/abs/2612.45640) — 审查Jev、Kev与Decider评测中的缺失相关性标注和提示词敏感性。缩小评分差距不能单独证明补标准确；任务措辞也会改变多跳证据排序。 `评测` · [PDF](https://arxiv.org/pdf/2612.45640v1)
- [The Cost of Autonomy for AI Agents with Hidden Errors](https://arxiv.org/abs/2612.45280) — 推导错误不可见时Agent所需的随机审计与预算储备，借助Jev和Kev-9B回放分析分布变化后的安全自动化率与人工复核成本。 `评测` · [PDF](https://arxiv.org/pdf/2612.45280v1)
- [MedJev-U: Uncertainty Guided Jev Paradigm for Typed Visual Judgment in Medical Segmentation](https://arxiv.org/abs/2612.44859) — 在专门训练的视觉决策模型中，利用候选分歧选择掩膜并估计质量分布。四个数据集上联合质量与合格概率判断，在匹配覆盖率下减少已接受掩膜的错误。 `评测` · [PDF](https://arxiv.org/pdf/2612.44859v1)

## 2026-12-27

- [Human-Readable Values Improve Hallucination Detection by Decision Models: A Pre-Specified Study of Tool-Result Formats for Reply Validation](https://arxiv.org/abs/2612.46346) — 在合成的正确与错误回复上测试64种工具结果格式。可读数值提高Jev校验准确率，并使用留出动作和应用评估；收益仍依赖植入错误的分布。 `评测` · [PDF](https://arxiv.org/pdf/2612.46346v1) · [代码](https://github.com/kofoworola/jev-format-study)
- [Decision Models in Web Crawling: A Case Study on Low-Resource Languages](https://arxiv.org/abs/2612.43458) — 在GlotCrawl-60中，Jev与Decider主要改善缺少廉价语言线索的链接排序；相对自适应低成本评分器的抓取收益主要形成于回放早期。 `评测` · [PDF](https://arxiv.org/pdf/2612.43458v1) · [代码](https://github.com/AAIRE-Agents-AI-and-Retrieval/s1models-lrl-crawling)

## 2026-12-24

- [Auditing LLM-as-a-Judge Biases in Decision Models](https://arxiv.org/abs/2612.41429) — 在20个决策模型上审计七类裁判偏差，并将19个开放模型与其基座配对比较。训练减弱提示效应，但选项顺序和权威线索影响仍突出；错误权威线索使金融题准确率从79%降至53%。 `评测` · [PDF](https://arxiv.org/pdf/2612.41429v1)
- [Self Decision Distillation: From Token Prediction to Jev-Like Typed Decision Making](https://arxiv.org/abs/2612.41022) — 以选项分类和辅助推理文本损失训练单次前向决策学生，通过注意力瓶颈耦合两类监督。报告相比仅标签微调具有更高数据效率；服务速度和成本收益取决于具体对比配置。 `方法` · [PDF](https://arxiv.org/pdf/2612.41022v1)

## 2026-12-21

- [Order-Blind, or Just Blind to the Test? Three Patterns of Position Bias in Decision-Model Judges](https://arxiv.org/abs/2612.34397) — 在RewardBench 2上以四种选项顺序测试七个决策模型。平均准确率接近仍掩盖约五分之一题目的选择变化；常规首尾偏好检验漏掉Jev的位置偏好，两种顺序概率平均可改善稳定性。 `评测` · [PDF](https://arxiv.org/pdf/2612.34397v1)

## 2026-12-14

- [Benchmarking hosted and local System One models on regulated and sensitive text](https://arxiv.org/abs/2612.22646) — 在13个数据集、27,740条评分样本上比较Jev与七个本地模型。两个27B模型的汇总AUROC在报告不确定性内接近Jev，但阈值随数据集变化；29,738次重复请求中Jev有314次标签改变，本地模型保持稳定。 `评测` · [PDF](https://arxiv.org/pdf/2612.22646v1)
- [AS1Bench: Evaluating System-One Decisions Across the Agent Lifecycle](https://arxiv.org/abs/2612.22634) — 以八个领域、80项任务的15,696条智能体生命周期样本评估18个决策模型。原生轨迹完成验证和失败定位仍困难；样本质量控制依赖前沿语言模型的一致性核验。 `基准 · 评测` · [PDF](https://arxiv.org/pdf/2612.22634v1)
- [Shield-Jev 1.0: A Calibrated Enterprise Risk Decision Model](https://arxiv.org/abs/2612.21442) — 通过适配器进行校准的多任务决策适配，面向企业风险支持多选评分和弃答。在GRC-Decision-Index上报告准确率与ECE改善，并减少缺少正确选项或证据时的强制作答。 `方法 · 基准` · [PDF](https://arxiv.org/pdf/2612.21442v1)

## 2026-12-12

- [Decision Models as Safety Judges for LLM Agents: An Empirical Study](https://arxiv.org/abs/2612.19660) — 跨五类智能体检查点评估六个决策模型、三个护栏和三个LLM裁判。领先决策模型平均F1约84%至85%，但前沿裁判在复杂工具调用和外部内容上仍有优势；鲁棒性受模型及配置影响。 `评测` · [PDF](https://arxiv.org/pdf/2612.19660v1)

## 2026-12-10

- [Efficient Phishing Website Detection with Typed Decision Models](https://arxiv.org/abs/2612.16558) — 将十二项决策模型指标概率作为廉价钓鱼预过滤器的特征，只放行低分页面。Putra冻结阈值迁移到PhreshPhish后漏放19%至56%的钓鱼页；保持决策模型不变、重训下游分类器可将F1恢复至约0.92至0.95。 `评测` · [PDF](https://arxiv.org/pdf/2612.16558v1) · [代码](https://github.com/sbaresearch/decisionModelPhishing)
- [Cheap to Adapt, Easy to Attack: Shared Adversarial Vulnerabilities Across Typed Decision Models](https://arxiv.org/abs/2612.16507) — 研究共享预训练检查点的类型化决策模型之间的对抗迁移。在六个留出目标上，公开兄弟模型比共同基座产生更强迁移；对抗训练改善域内防护，但跨域收益不稳定。 `评测` · [PDF](https://arxiv.org/pdf/2612.16507v1)

## 2026-12-07

- [Decision Models Are Fast but Lenient Judges](https://arxiv.org/abs/2612.12159) — 发现多选题答对不等于能够可靠验错：在共同答对的97题上，Jev拒绝63.4%的错误回答，启用推理的对照达到93.7%。提供可信参考答案比改写提示更有效。 `评测` · [PDF](https://arxiv.org/pdf/2612.12159v1)

## 2026-12-06

- [Can Decision Models Authorize Actions Safely When Visual Relations Change?](https://arxiv.org/abs/2612.10068) — 在八类模板、576组留出图像与文本配对上测试十种模型配置。Jev可能在部分条件修复后批准仍不满足其他要求的操作；提供经核实事实可纠正部分错误，也会引入错误阻断。 `评测` · [PDF](https://arxiv.org/pdf/2612.10068v1)

## 2026-12-04

- [When Can You Trust a Jev Probability? Typed Decision Models as Measurements](https://arxiv.org/abs/2612.07552) — 研究监督与强化学习目标如何影响校准。温度缩放可改善校准，却未必恢复仅奖励正确率所损失的判错信息；加入Brier项可保留更多区分能力，但歧义和证据缺失仍造成过度自信。 `评测` · [PDF](https://arxiv.org/pdf/2612.07552v1)
- [Evaluating Jev for LLM Moderation and Cascaded Guardrails](https://arxiv.org/abs/2612.07408) — 以固定Jev 1.13比较两种护栏：相对Llama Guard的收益不能推广到Qwen3Guard或回答级联。默认设置误报63.7%的OR-Bench-Hard良性提示；即使分离指令字段，伪造裁决仍可翻转决策。 `评测` · [PDF](https://arxiv.org/pdf/2612.07408v1)

## 2026-12-03

- [From Confidence to Reliability: Error-Controlled Online LLM Judging with Adaptive JEV Cascades](https://arxiv.org/abs/2612.06384) — 结合在线置信度校准、自适应Jev级联和选择性人工反馈。在三个裁判基准上报告错误率低于5%、覆盖率83.5%至94.2%；理论误差界具有条件性且为渐近结论。 `方法 · 评测` · [PDF](https://arxiv.org/pdf/2612.06384v1)

## 2026-11-28

- [Fast Decisions, Hidden Risks: Measuring the Security Portrait of System One Model Applications from Jev and Beyond](https://arxiv.org/abs/2611.38709) — 分析523个System One应用中的1,359项漏洞记录，将17种漏洞和34种根因映射到五个工作流阶段，并考察缓解实践及安全执行与应用功能之间的取舍。 `评测` · [PDF](https://arxiv.org/pdf/2611.38709v1)

## 2026-11-26

- [Jevidence: Evidence for System One Model Decisions](https://arxiv.org/abs/2611.36493) — 以线性探针从注意力特征预测分段留一归因，推理开销增加2%至7%。在七个数据集上报告证据恢复优于九类基线；能找到证据与模型决策本身正确是不同问题。 `方法 · 评测` · [PDF](https://arxiv.org/pdf/2611.36493v1)

## 2026-11-20

- [Too Fast to Doubt? Skipping Reasoning Leaves Jev-like Models Vulnerable](https://arxiv.org/abs/2611.27679) — 在1,440组配对合成浏览器任务上审计四个决策模型。污染结论或证据解释显著增加校准误差；同基座的小规模配对实验显示短推理比原生决策更稳健，但耗时更高。 `评测` · [PDF](https://arxiv.org/pdf/2611.27679v1)
- [Same Facts, Different Decision: Fact-Invariant Manipulation and Provenance-Based Defense in Typed Decision Models](https://arxiv.org/abs/2611.27016) — 测试不增加事实的外部说服性评论。通过移除外部评论后复核决策变化的来源门控，在所测基准中阻止攻击且接受可信更新；结论依赖事实约束核验与具体基准。 `评测` · [PDF](https://arxiv.org/pdf/2611.27016v1)

## 2026-11-19

- [VisualJevBench: A Benchmark and Black-Box Attacks for Visual Typed Decision Models](https://arxiv.org/abs/2611.25435) — 构建800张图像、3,200个问题，覆盖四类视觉操纵面。在Jev 1.14.0上报告单图攻击成功率最高69.6%，通用攻击在未见图像上平均迁移成功率33.15%。 `基准 · 评测` · [PDF](https://arxiv.org/pdf/2611.25435v1)

## 2026-11-18

- [JEV vs. LLMs: A Comparative Analysis for Phishing Email Detection](https://arxiv.org/abs/2611.23683) — 在1,500封标注邮件上比较Jev 1.13与三个LLM。Jev在所测配置中达到最高79.67%准确率、82.62% F1及最低0.1698 Brier分数；单一语料结果不足以支持独立部署安全性。 `评测` · [PDF](https://arxiv.org/pdf/2611.23683v1)

## 2026-11-16

- [FaceJev: Direct Visual Decisions for Face Forgery Detection](https://arxiv.org/abs/2611.21604) — FaceJev共享一次图像编码，输出八个面部区域的异常判断，并以区域标签和FS-GRPO训练。作者报告在未见伪造方式上比最强基线高7.25个百分点；具体划分与增益归因待全文审核。 `方法 · 数据集` · [PDF](https://arxiv.org/pdf/2611.21604v1)
- [Jetriever: Shifting Agent Memory Retrieval from Similarity to Utility](https://arxiv.org/abs/2611.21478) — Jetriever按Jev预测的用途对整个记忆池排序，而非按嵌入相似度检索。在125条InMind查询上报告84.8%的首位命中率；60题MemoryAgentBench样本得分55.4%，同题ReFind为44.3%。结论限定于这些样本及全池评分成本。 `评测` · [PDF](https://arxiv.org/pdf/2611.21478v1)
- [Train After You Measure: a Pre-Registered Learning Curve for Fine-Tuning Typed Decision Models on One User's Labels](https://arxiv.org/abs/2611.21393) — 预注册邮件实验用50–587条标签微调Tev1-0.8B/4B，固定135封测试邮件。4B模型在400标签时未达到预设的类型准确率三点优势，全部标签时才达到；逻辑回归在动作开关上始终更好。测试量小、种子波动限制了准确率差异的解释。 `评测` · [PDF](https://arxiv.org/pdf/2611.21393v1)
- [Jev-as-a-Reward: Validating Probabilistic Safety Judges for Reinforcement Learning](https://arxiv.org/abs/2611.20955) — 在强化学习前后验证概率安全裁判，区分高置信放行危害的占比与绝对量。11次Jev概率奖励实验中，漏放危害减少但更集中于置信门控盲区；二值化奖励及参照裁判变化可出现逃逸信号。 `评测 · 方法` · [PDF](https://arxiv.org/pdf/2611.20955v1)

## 2026-11-15

- [An independent calibration check of three decision-model APIs: Gemini Decision 1, OpenAI Decisions (gpt-6-luna) and TypeSafe Jev 1.14](https://zenodo.org/records/24243017) — 预注册比较Jev 1.14、Gemini Decision 1与OpenAI Decisions：在经审计的MATH派生题目上，报告Jev Brier分数0.174，另两者为0.216与0.295。缺陷判断的模型排序随命题措辞改变。标签由语言模型审核，未经逐项人工复核，公开文本也可能与训练数据重叠。 `评测` · [PDF](https://zenodo.org/api/records/24243017/files/report.pdf/content)
- [Do We Still Need Fine-Tuned Classifiers? Swapping Typed Decision Models into 24 ACL-Venue Papers](https://arxiv.org/abs/2611.20191) — TDM-Gauntlet沿用24篇ACL系列论文的划分、标签与指标，覆盖46个英文测试集。零样本Jev在12个集合达到原预测器水平；使用500条标签后，校准与提示搜索弥合差距的中位数为72%，报告的LoRA微调为97%。标注约定限制直接替换。 `基准 · 评测` · [PDF](https://arxiv.org/pdf/2611.20191v1)

## 2026-11-13

- [AdaMenu: Query-Adaptive Menus for Decision Models over Large Label Spaces](https://arxiv.org/abs/2611.19005) — AdaMenu从带标签示例检索候选，为单次决策调用生成随查询变化的选项菜单。标签数最高1,016时，比所测束搜索基线高16.6–34.3个百分点；较小集合的输入token比全菜单少3.2–22.9倍，准确率相对全菜单变化为−0.5至+7.2个百分点。 `方法` · [PDF](https://arxiv.org/pdf/2611.19005v1)
- [Marimba: A System One Model for Speech](https://arxiv.org/abs/2611.18330) — Marimba结合冻结Qwen3-ASR特征、转写评分与专用读出实现类型化语音判断。话轮结束AUROC在Smart Turn自身测试集落后（0.930对0.982），ICSI上的差异未获统计支持；PII结果依赖私有转写处理流程。 `方法 · 评测` · [PDF](https://arxiv.org/pdf/2611.18330v1)
- [UltraBERT-JEV: Encoder models for System One Applications](https://arxiv.org/abs/2611.17867) — UltraBERT-JEV比较每选项一个掩码的编码器方案与同数据训练的LLM-as-Jev解码器。yes减no评分将外部准确率从57.8%提高到59.6%；A100单请求延迟29 ms对68 ms，但峰值显存更高。另用辅助头预测支持句。 `评测` · [PDF](https://arxiv.org/pdf/2611.17867v1)

## 2026-11-12

- [Actor, Judge, or Teacher? Understanding Decision Models in Long-Horizon Agents](https://arxiv.org/abs/2611.17167) — 比较决策模型的行动与事后评判能力，再用Jev指导Qwen2.5-1.5B策略学习。摘要报告相对GRPO，ALFWorld成功率由72.8%升至82.9%、WebShop由56.8%升至71.4%，说明行动能力较弱未必意味着教学信号无效。 `评测` · [PDF](https://arxiv.org/pdf/2611.17167v1) · [代码](https://github.com/ZJU-REAL/decision-agents)
- [The Value of Thinking: Learning When to Reason in Hybrid Decision Models](https://arxiv.org/abs/2611.16961) — HDM以预测效用增益和请求级计算价格，在同一冻结骨干的零token决策与完整推理之间选择。摘要报告JevBench准确率0.857，对比Jev的0.851且中位延迟更低；MiniWoB节省token伴随任务奖励折损。 `评测` · [PDF](https://arxiv.org/pdf/2611.16961v1)
- [S1-Evo: Experience-Guided Evidence Competition Attacks on Typed System-1 Decision Models](https://arxiv.org/abs/2611.16937) — 研究不可信上下文如何改变System One类型化决策并传导为智能体策略违规。摘要在四个基准、三个模型上报告Jev 1.14平均攻击成功率71.99%、高置信度成功率57.47%，端到端违规率最高24%。 `评测` · [PDF](https://arxiv.org/pdf/2611.16937v1)
- [Look Here, Then Decide: Small Decision Models in a Harness Find Memory-Safety Vulnerabilities at Scale on Commodity GPUs](https://arxiv.org/abs/2611.16565) — 系统用Intern-Decision-4B给确定性定位器提出的候选函数排序，再交Agent与人工验证。在75个外部公开CVE上，前25位召回率21%，约为随机队列的1.4倍；自有发现上的7.5倍增益带有选择偏差，并非模型独立检出率。 `系统 · 评测` · [PDF](https://arxiv.org/pdf/2611.16565v1)
- [Recalibrating a Typed-Decision Model in an Afternoon: A Hands-On Recipe for Laya's Confidence Scores](https://arxiv.org/abs/2611.16499) — 在1,065条LLM标注的合成样本上，分桶温度把宏平均ECE从0.143降至随机折的0.073、整集合留出的0.099。10%错误门限覆盖46.3%，实测错误10.5%；原生分桶阈值效果接近，两者均未稳定达标。温度保持单题argmax，但不必保持不同样本的置信度排序。 `评测` · [PDF](https://arxiv.org/pdf/2611.16499v1)
- [From Large Language Models to Efficient System One Models via Adaptive Computation](https://arxiv.org/abs/2611.16321) — NESTONE通过共享末层、共享决策头和自蒸馏，联合训练Qwen3.5-4B完整决策模型及前缀子模型，再以轻量退出门按输入分配深度。摘要报告七个决策基准上更好的准确率与计算量权衡。 `评测` · [PDF](https://arxiv.org/pdf/2611.16321v1)

## 2026-11-11

- [SO-Arena: Benchmarking the Capability Spectrum and Reliability of System One Models](https://arxiv.org/abs/2611.15777) — 提出覆盖11个领域、含人工参考答案和沙箱交互任务的基准，评测21个开放及托管模型。将选项顺序稳定性、缺失正确答案识别与准确率分开考察；得分最高的System One模型在可靠性指标中仅列第七。 `评测 · 基准` · [PDF](https://arxiv.org/pdf/2611.15777v1)
- [Small Heads, Strong Decisions: A Controlled Study of Typed-Decision Models](https://arxiv.org/abs/2611.15592) — 在相同Qwen3-0.6B、数据混合与种子下，五种读出域内准确率为81.3–82.0%；53万参数余弦头在域内匹配2,730万参数联合头，但留出来源上仍有差异。6.4对13.6毫秒每行来自H100饱和批处理，其他成本对比还改变了提示组织方式。 `评测` · [PDF](https://arxiv.org/pdf/2611.15592v1)
- [Can Model Answer Probabilities Represent Survey Populations? Conditional Prediction and Joint Validity in Jev Survey Simulation](https://arxiv.org/abs/2611.15576) — 在五轮调查的20个二元问题上检验Jev答案概率能否保持总体特征。条件预测改善并不稳定保持联合分布，顺序模拟还受问题次序影响，揭示预测准确率与总体有效性的区别。 `评测` · [PDF](https://arxiv.org/pdf/2611.15576v1)
- [JEV-VAD: Efficient Semantic Endpointing via Task-First Conditioning and Decoder-Prefix Pruning](https://arxiv.org/abs/2611.15362) — 将Qwen3-ASR-0.6B改造为标量语义终点决策模型，采用任务优先条件化、解码器前缀裁剪及匹配的决策头重拟合。摘要报告经SFT及后续RLCD适配后，英语终点监督可产生跨语言迁移。 `评测` · [PDF](https://arxiv.org/pdf/2611.15362v1)
- [Browser Immune System (BIS): Innate and Adaptive Threat Detection in the Browser with a Cybersecurity Transformer](https://arxiv.org/abs/2611.15302) — BIS通过WebGPU运行alias-web类型化安全判断，按需生成解释。在八个合成站点上报告七个正确页面判断、类别级micro-F1 0.71；对11个真实页面的探查发现泛化误报，小规模基准尚不足以证明真实网页上的检测特异性。 `系统 · 评测` · [PDF](https://arxiv.org/pdf/2611.15302v1)
- [Is Jev a Good Multilingual Judge?](https://arxiv.org/abs/2611.14861) — 在四个具有人工标签、最多覆盖47种语言变体的基准上，评测Jev的二元、成对与分级评判能力。摘要报告多数任务性能有竞争力且成本更低，但知识核验较弱，低资源语言中错误接受更多。 `评测` · [PDF](https://arxiv.org/pdf/2611.14861v1)

## 2026-11-10

- [LEASH: Stay Safe in Agentic Robotics](https://arxiv.org/abs/2611.14115) — LEASH组合共享策略与任务、动作和提交门控。在RoboRisk上，Astra仿真伤害率由11.23%降至0%；四个实体规划模型均为0/13伤害、11/13安全成功。基线未使用该策略、缺少门控组件消融，部分类别的完成率仍下降。 `评测` · [PDF](https://arxiv.org/pdf/2611.14115v1) · [代码](https://github.com/zhuqinfeng1999/LEASH)
- [Omni-JEV: Text and Dual-Stream Speech Decisions](https://arxiv.org/abs/2611.13777) — 将文本和按角色区分的语音映射为五种交互动作。匹配条件下的高斯与分类RLCD准确率接近，但宏F1及概率误差不同；分类策略在两种模态上均降低Brier误差和NLL。 `评测` · [PDF](https://arxiv.org/pdf/2611.13777v2)

## 2026-11-09

- [Can the Confidence and Decisions of System 1 Models Be Trusted? An Explainability and Perturbation Audit of Jev-Style Decision Models](https://arxiv.org/abs/2611.12521) — 审计五个开放决策模型的校准、跨问题干扰与归因忠实性。提供方confidence是概率分布离散程度的统计量，并非经验正确率；小模型与较大模型对问题打包的敏感性明显不同。鲁棒性和归因收益限于所测任务与基线。 `评测` · [PDF](https://arxiv.org/pdf/2611.12521v1)

## 2026-11-08

- [Beyond Ranking: Are Decision Models Calibrated Relevance Scorers?](https://arxiv.org/abs/2611.11480) — 用DL19拟合的Platt映射将Jev的DL21 Brier分数从0.213降至0.147，期望F1截断得到0.638，对比固定前十项0.506。但在四个BEIR领域上，平均Brier从0.197恶化至0.214。排序能力与同类任务校准迁移不能推出新领域概率可靠。 `评测` · [PDF](https://arxiv.org/pdf/2611.11480v1)

## 2026-11-07

- [Evaluating Jev on Arabic: Comparing Decision Models and LLMs Across Arabic Tasks and Dialects](https://arxiv.org/abs/2611.10802) — 在43项阿拉伯语任务上比较67个系统。Jev 1.14平均指标为69.24，1.13为68.77，Gemma-4-31B为71.81；四个数据集的内容匹配方言相对标准语准确率差为−7.94至−0.35个百分点。总分排序不能建立通用方言鲁棒性排名或解释差距成因。 `评测` · [PDF](https://arxiv.org/pdf/2611.10802v1)
- [AbductionBench: Benchmarking Abductive Reasoning in Large Language Models](https://arxiv.org/abs/2611.10705) — 以27个数据集、十个领域组织溯因推理评测，区分最终答案、可观察证据使用及假设修订。Jev在紧凑证据上达到或超过小型LLM，但在长案例上落后；书面推理轨迹作为模型输出分析，不视为内部计算的忠实记录。 `评测` · [PDF](https://arxiv.org/pdf/2611.10705v1)
- [Track or Follow? A Jev-Compatible Multi-Agent Trading System When Web News Lags the Market](https://arxiv.org/abs/2611.10414) — 评估具有代码强制影响上界和决策溯源的类型化多Agent新闻阅读器。确认性LLM阅读器的事件窗口关联在新闻发表后明显减弱，且未增加相对纯代码特征的周尺度排序信息；托管Jev结果为描述性。决策卡将88%的成功攻击追溯至来源条目。 `评测` · [PDF](https://arxiv.org/pdf/2611.10414v1)
- [Reproducible LoRA Inference Through Deterministic Split-K Reduction](https://arxiv.org/abs/2611.10334) — 确定性Split-K消除了所测固定配置内的LoRA变化。Qwen3毒性决策中，原子实现概率在81.47%的比较中变化，但决策仅翻转7/9,000次；确定性实现的跨批次生成仍有39.06%的比较不同。内核可重复性不能推出批次不变性或托管Jev的可靠性。 `评测` · [PDF](https://arxiv.org/pdf/2611.10334v1)

## 2026-11-06

- [Nudging Decision Models: Do Digital Nudges Steer Fast, Generation-Free AI Agents?](https://arxiv.org/abs/2611.09264) — 每模型600次购物运行中，Jev 1.13在默认项条件下选择目标商品的估计概率为99.9%，社会影响条件为82%。实验平衡商品身份和顺序，用贝叶斯模型处理同轮选择相关性。三模型研究未在相同条件下直接比较LLM Agent，也不构成认知机制证据。 `评测` · [PDF](https://arxiv.org/pdf/2611.09264v1) · [代码](https://anonymous.4open.science/r/nudging_decision_models-76C7/)
- [Same Facts, Different Remedy: Linguistic Profiling and Arbitrariness in LLM and System One Decisions](https://arxiv.org/abs/2611.08995) — 用旨在保留事实的投诉改写审计Jev和两个LLM。群体金钱补偿差距均在0.5个百分点内，但同一投诉的不同文风使2.6–6.3%的个体补偿决定改变。文风统一缩小部分群体差距，却未提高个体稳定性；审计模型指出部分改写仍改变事实。 `评测` · [PDF](https://arxiv.org/pdf/2611.08995v1)
- [Jev as an LLM Safety Guardrail: An Empirical Study of Input Filtering, Selective Output Review, and Over-Refusal](https://arxiv.org/abs/2611.08845) — 在970条缓存的Qwen2.5-1.5B回答上，输入过滤将有害标签提示的回答率从73.2%降至2.4%，良性不回答/拒答率从1.2%升至10.8%；分层输出审核对应5.6%与4.0%，单次留出评估未优于仅输入过滤。已独立核对缓存分数的策略计数；非拒答不等于确认产生有害内容。 `评测` · [PDF](https://arxiv.org/pdf/2611.08845v1) · [代码](https://github.com/anrgusc/llm-safe-jev)

## 2026-11-05

- [Label-Wording Augmentation in a Typed-Decision Encoder: Gains on Unfamiliar Words, Not on Abbreviations or Codes](https://arxiv.org/abs/2611.08439) — 两个307M Ru-Jev版本在陌生词决策上改善，却未推广到缩写或代码，且存在划分与训练计划混杂。作者后续审计发现无标签RuCoLA行被赋予虚构标签：清理后的发布验证切片上，v1.3准确率0.6886低于多数类基线0.7372；六任务共同验证结果不受该问题影响。 `评测` · [PDF](https://arxiv.org/pdf/2611.08439v1) · [代码](https://github.com/beskvladimir-create/ru-jev/tree/v1.3.0)
- [Decision Models as Retrieval Gates Against Injection and Pollution](https://arxiv.org/abs/2611.08325) — 在清洗与引用提示上增加读取原始HTML的Kev-4B门控，将986条已检索攻击查询的成功率从13.6%降至5.7%，模板化良性指令误报2.2%。另一污染实验中，排序前筛选比删除前十结果且不补位更能保留回答准确率；HTML比较同时改变了上下文覆盖。 `防御 · 评测` · [PDF](https://arxiv.org/pdf/2611.08325v1)
- [Escalate or Close: How Fast-Tier Models Handle Held-Out Web Attack Families in Two-Tier Triage](https://arxiv.org/abs/2611.08229) — 将七类Web攻击分别从训练、再校准和阈值选择中留出，评测两级分流。Jev与Clef在5%良性升级预算内升级各类至少97.6%的攻击，但未披露预训练、良性孪生请求误报及概率引导规避限制安全结论。 `评测` · [PDF](https://arxiv.org/pdf/2611.08229v1)
- [Probabilistic Relevance Decisions for Semantic Retrieval](https://arxiv.org/abs/2611.08014) — 在SciFact的300个测试查询上比较BGE-M3检索与Jev Noul、OpenAI Predicate重排序。全库候选深度50时nDCG@10分别为0.6413/0.7805/0.7545；增至100的变化不确定，分数并列、缓存延迟及富集候选池影响解释。 `评测` · [PDF](https://arxiv.org/pdf/2611.08014v1)
- [Towards Foundation Decision Models: Drex](https://arxiv.org/abs/2611.07854) — 提出四个Drex类型化决策模型，结合监督训练、调整反馈强化学习及选项一致性损失。作者报告Max在Decision Index 0.4.1得67.52，Jev 1.14.0为60.70；模型工件和基准可比性的详细审核待完成。 `评测` · [PDF](https://arxiv.org/pdf/2611.07854v1) · [代码](https://github.com/nace-ai/drex-decision-models)
- [Extending Reasoning in Typed Decision Models via Looping](https://arxiv.org/abs/2611.07736) — RELOAD将中间层阻尼循环与类型化决策模型联合训练，并用控制器按输入选择循环次数。六个0.4B至4B模型上，作者报告准确率与校准改善，尤其在超出训练推理深度的问题上；控制器以约四分之三计算量保留大部分增益。 `评测` · [PDF](https://arxiv.org/pdf/2611.07736v1)

## 2026-11-04

- [Presentation Sensitivity in Typed Decision Models for Subjective Text Evaluation](https://arxiv.org/abs/2611.06384) — 在六数据集9000个多标注样本上收集702000次判断，审计Jev、Clef Flash和Perplexity Decider。文本不变时，位置、背书和决策框架变化仍改变偏好，区分了重复性、呈现鲁棒性与人类一致性；详细全文审核待完成。 `评测` · [PDF](https://arxiv.org/pdf/2611.06384v1)
- [Zuse: A Decision Model for European Languages](https://arxiv.org/abs/2611.06238) — 评测商用Zuse适配器在20044条欧洲语言开发样本及32700条多语言样本上的表现。27B报告开发准确率87.5%，汇总ECE 0.016、来源加权0.035，并观察到阈值迁移失败；权重未开放，选型复用限制泛化结论。 `评测` · [PDF](https://arxiv.org/pdf/2611.06238v1) · [代码](https://github.com/binericai/models/tree/main/zuse)

## 2026-11-03

- [Fast, Cheap, and Fair? Evaluating Decision Models](https://arxiv.org/abs/2611.04510) — 使用反事实简历审计Jev招聘决策，将人口属性及隐含线索影响与姓名替换、拼写扰动噪声比较。摘要覆盖分数、排名、候选名单、输出有效性、延迟与成本，未给出公平性结果数值，需全文核查。 `评测` · [PDF](https://arxiv.org/pdf/2611.04510v1)
- [ReListen: Training-Free Evidence Localization in Hour-Long Audio with Frozen Audio Language Models](https://arxiv.org/abs/2611.04480) — 使用冻结音频语言模型进行Jev式概率扫描，对20秒窗口排序，并从排名最高的一分钟音频回答。作者报告证据覆盖与音频处理效率改善；这是决策扫描框架，并非TypeSafe Jev本身的发布或评测。 `评测` · [PDF](https://arxiv.org/pdf/2611.04480v1)
- [Structured Clinical Memory as Context for Probabilistic Decision Models: A Synthetic Evaluation with Jev](https://arxiv.org/abs/2611.04101) — 在30个相同合成案例的120题配对Jev试验中加入理想化结构记忆。正确答案从108增至112（纠正5题、退化1题；精确McNemar p=0.219），概率评分改善；案例内聚类、未经独立审核的标签及未记录模型版本限制推断。 `评测` · [PDF](https://arxiv.org/pdf/2611.04101v1)

## 2026-11-02

- [JevBreak: Your Model, Their Decision](https://arxiv.org/abs/2611.03759) — 研究仅利用返回概率的黑盒Slot Attack，覆盖七模型、16任务及240样例，逐一攻击错误选项。摘要报告在初始正确决策上成功率32–99%，每次成功攻击的查询次数中位数17–72；置信度阈值不能可靠拒绝成功操纵。 `评测` · [PDF](https://arxiv.org/pdf/2611.03759v1)
- [EO-Jev: Decision Model for Earth Observation](https://arxiv.org/abs/2611.03371) — 评估d3-flash在30个地球观测设置中的准确性、校准与迁移，并进行低秩微调。摘要报告校准改善，同时指出定量感知、选项顺序和分布偏移问题；数据划分及不确定性仍待全文核查。 `评测` · [PDF](https://arxiv.org/pdf/2611.03371v1)
- [Cyber-JEV: Matched Contrastive Fine-Tuning of Language Models for Fast Source-Code Vulnerability Triage](https://arxiv.org/abs/2611.02957) — 在Qwen3.5-4B上结合自然先验二分类训练与漏洞/修补/上下文匹配排序。在7270个留出函数、固定4031条告警预算下，五种子集成漏检16个漏洞，Jev 1.13漏检39个；补丁排序比较依赖并列计分口径，论文未测吞吐量。 `评测` · [PDF](https://arxiv.org/pdf/2611.02957v2)
- [Ranked but Not Stopped: Detecting Prompt-Injection Hijacks from Typed Decision Models' Output Probabilities](https://arxiv.org/abs/2611.02522) — 在AG News上测试五个系统的置信度提示注入告警。较高汇总AUROC不等于在5%正常校准告警率下有效：主实验报告，宣称确定性的注入便条使三个托管系统中99–100%的劫持逃过告警。 `评测` · [PDF](https://arxiv.org/pdf/2611.02522v1)

## 2026-11-01

- [Decision Models as Policy Gates for Coding Agents: Explicit Policy Boundaries Improve Detection and Reduce False Alarms](https://arxiv.org/abs/2611.02155) — 在2643个合成工具调用和28条规则上评估编码Agent策略门控。显式正反例提高可用模型召回率并减少多数误报；Jev 1.14的延迟与费用取决于该工作负载，数据划分和测试框架仍待全文核查。 `评测` · [PDF](https://arxiv.org/pdf/2611.02155v1)
- [XDecideBench: Evaluating Typed Decision Models and Confidence Policies Across Languages](https://arxiv.org/abs/2611.01370) — 提出覆盖122种语言、88425段文本和153875个类型化问题的九组评测。排名随任务与语言变化；英语上校准的5%错误策略在德语、法语XNLI中超标。摘要区分准确率增益与基础模型错误被修正的比例。 `评测` · [PDF](https://arxiv.org/pdf/2611.01370v1)

## 2026-10-31

- [S1CogBench: What System One Decision Models Can and Cannot Do on Cognitive Experiments](https://arxiv.org/abs/2611.00911) — 在24个认知任务上评估五个开放模型及Jev，区分任务条件、评分与已披露适配。研究决策是否响应证据、反馈、记忆需求及未来机会；总体准确性与预测人类行为是不同指标。 `评测` · [PDF](https://arxiv.org/pdf/2611.00911v1)
- [Can Jev Improve Demonstration Retrieval for In-Context Learning?](https://arxiv.org/abs/2611.00737) — 利用Jev概率效用判断选择上下文示例，再将判断蒸馏到轻量MLP以减少候选评分开销。数据集、教师推理成本及留出迁移效果待全文核查。 `评测` · [PDF](https://arxiv.org/pdf/2611.00737v1)
- [To Jev or Not to Jev: When Can System-1 Decision Models Replace LLM Judges?](https://arxiv.org/abs/2611.00505) — 比较14个决策模型和四种生成式裁判配置，覆盖11个裁判基准、参考答案辅助评判、置信度级联与注入指令。部分模型在已测设置中接近生成式裁判，但注入敏感性差异显著；参考答案生成成本及统计比较待全文核查。 `评测` · [PDF](https://arxiv.org/pdf/2611.00505v1)
- [Swap, Replicate, Read the Mass: A Protocol for Auditing Demographic Bias in System One Decision Models](https://arxiv.org/abs/2611.00496) — 在BBQ、CrowS-Pairs与SilverSpoon上，对12个模型及消融配置完成1638000次决策的人口属性偏差审计。交换选项揭示明显不稳定性，弃答可能掩盖与刻板印象一致的概率质量；置信度更易反映不稳定性而非偏差。 `评测` · [PDF](https://arxiv.org/pdf/2611.00496v1)

## 2026-10-30

- [Do Multimodal Models Decide Consistently on Equivalent Optical Spectra?](https://arxiv.org/abs/2611.00428) — 用实测光谱的等价表格、图像及缺失证据检验模型一致性。仅改变表示便使同一模型准确率相差至多41个百分点；可回答的截断对照表明部分弃答收益来自截断捷径，向第二光谱领域的迁移有限。 `评测` · [PDF](https://arxiv.org/pdf/2611.00428v1)
- [Flide: Accelerating Decision Inference with Exact State Forking](https://arxiv.org/abs/2610.42148) — 通过注意力及循环Gated DeltaNet层的精确状态分叉，将逻辑决策分支与展平执行分离。作者报告相对vLLM/SGLang最高9.5倍查询加速；精确算术下等价与实际浮点偏差是不同结论。 `评测` · [PDF](https://arxiv.org/pdf/2610.42148v1)
- [Beyond CLIP: Calibrated (Few-Shot) Defect Detection With System One Decision Models](https://arxiv.org/abs/2610.41199) — 在五个制造业案例中研究每类两张参考图的Jev/Clef-Flash决策、代理式描述优化及概率校准。摘要报告15个配置中13个Brier分数下降；校准划分和泛化性仍需全文核查。 `评测` · [PDF](https://arxiv.org/pdf/2610.41199v1)

## 2026-10-29

- [Radiology Guideline-derived Decision Graph for Efficient Clinical Decision Support](https://arxiv.org/abs/2610.40327) — 将三份放射学指南编译为可执行图，由Jev 1.13.0判断局部条件、确定性遍历执行规则。作者在347个整理后的文本病例上报告90.8%准确率，直接Jev为57.3%；在线成本未计图构建。 `评测` · [PDF](https://arxiv.org/pdf/2610.40327v1)
- [When the Top Answer Decides: Gender Bias in Decision Models](https://arxiv.org/abs/2610.39747) — 审计Jev与五个开放决策模型的性别交换决策、刻板印象及置信门控。概率偏好与最高概率答案变化并不等价；置信筛选可能提高保留的模糊答案中刻板印象的占比。 `评测` · [PDF](https://arxiv.org/pdf/2610.39747v1)

## 2026-10-28

- [Decision and System One models in rheumatology: accuracy and calibration on specialty-training examination questions and diagnostic case vignettes](https://arxiv.org/abs/2610.40318) — 比较决策模型在考试题与诊断病例中的表现。Jev高置信答案准确率由考试题的98.5%降至所选病例的84.6%，说明置信可靠性不会自动跨任务迁移。 `评测` · [PDF](https://arxiv.org/pdf/2610.40318v1)
- [FlipJev: Fast Black-Box Red Teaming Finds Universal Adversarial Suffixes for Typed Decision Models](https://arxiv.org/abs/2610.38895) — 评测针对固定Jev 1.13快照的自适应后缀攻击。各数据集通用后缀翻转114/264个留出高置信正例；跨任务迁移平均18%，其中一个后缀在五项任务达到90–100%。 `评测` · [PDF](https://arxiv.org/pdf/2610.38895v1) · [代码](https://github.com/SaFo-Lab/FlipJev)
- [Cross-Primitive Consistency in Jev](https://arxiv.org/abs/2610.38623) — 提出PrimaCons跨问题类型一致性基准，以及冻结JevK5骨干上的残差校准器。摘要报告留一域评估下不一致性减少58.57%、准确率变化+2.97%；仓库表格也包含部分轴上的退化，所评骨干并非TypeSafe托管Jev。 `基准` · [PDF](https://arxiv.org/pdf/2610.38623v1) · [代码](https://github.com/67L1/PrimaCons-CRPR)
- [Predict the Reward, Not the World: World Reward Models for ML Agents](https://arxiv.org/abs/2610.38439) — 从执行结果学习直接选择程序对，无需预测执行轨迹。ForeCritic适配开放9B类型化决策模型；留出程序对及Agent实验报告更好的选择与更短运行时间，结论依赖所测任务和搜索协议。 `评测` · [PDF](https://arxiv.org/pdf/2610.38439v1)
- [Predicting What Answer Engines Cite: Open Decision Models, Rerankers and a Distilled 4B Student on Ten Engines under Controlled Retrieval](https://arxiv.org/abs/2610.38090) — 在受控检索下比较托管与开放决策模型、重排器及蒸馏学生。联合与逐段评分解释了学生和Jev的大部分差距；差异不显著并不证明等效。 `评测` · [PDF](https://arxiv.org/pdf/2610.38090v1)

## 2026-10-27

- [Do We Need an LLM to Know Why Sources Conflict? Decision Models for Knowledge-Conflict Typing in RAG](https://arxiv.org/abs/2610.36915) — 在RAG知识冲突分类中比较11个托管决策模型。按置信度升级可用较低账单成本接近更强LLM；是非分解降低准确率，不同模型对来源顺序的敏感度差异明显。 `评测` · [PDF](https://arxiv.org/pdf/2610.36915v1) · [代码](https://github.com/Parv17k/decision-models-conflict-typing)
- [DFIP: Decision-Focused Inference Path for System One Models](https://arxiv.org/abs/2610.36804) — 审计四个开放决策模型的CUDA重放、候选投影和长度感知批处理。固定负载加速可能在动态到达下消失或反转；标签保持不变不等于置信门控保持不变。 `评测` · [PDF](https://arxiv.org/pdf/2610.36804v1) · [代码](https://github.com/superagent-ai/dfip)
- [PsyJev: Psychological Analysis via System-1 Judgment](https://arxiv.org/abs/2610.36689) — 以平衡监督、保留监督阶段正确预测及问题组奖励，将RLCD适配到异质的问题条件化判断；通过小模型受控比较检验训练阶段与心理分析任务中的概率质量。 `评测` · [PDF](https://arxiv.org/pdf/2610.36689v1)
- [Learning to Formalize: Bridging Open-Ended Workloads and Fast Decision Models](https://arxiv.org/abs/2610.36595) — 用离线教师候选训练形式化器，再由冻结决策模型选择有效动作。官方Jev与特权状态本地模型的两组CALVIN研究显示候选构造影响显著，两组成功率不能作为同场直接比较。 `评测` · [PDF](https://arxiv.org/pdf/2610.36595v1)

## 2026-10-26

- [Confidence Is Not a Promise: A Reference Audit of Typed Decision Models](https://arxiv.org/abs/2610.36311) — 审计Laya与Jev 1.13的选择性决策、校准迁移、噪声、漂移和解释。点估计阈值常无法达到承诺准确率；下界资格检验在可交换测试中有效，但语言与输入偏移破坏迁移。 `评测` · [PDF](https://arxiv.org/pdf/2610.36311v1)
- [MedJev: Evaluating Zero-Shot System-One Decision Making in Medicine](https://arxiv.org/abs/2610.36006) — 在医学知识及患者级任务评测开放System One模型。知识基准上的良好校准未迁移到所有患者预测；用50–200个标签拟合双参数局部再校准可降低报告的校准误差。 `评测` · [PDF](https://arxiv.org/pdf/2610.36006v1)
- [Understanding Jev-Style System One Models: Does Structure Reduce Selection Bias?](https://arxiv.org/abs/2610.35826) — 在1700题、八次呈现中，Jev 1.13/1.14重排选项后损失27.0–27.8%的初始正确答案，固定顺序重测为8.8–9.2%。投票约增益一个百分点，一致答案仍常出错；系统配置与任务构成不同，不能据此作架构因果归因。 `评测` · [PDF](https://arxiv.org/pdf/2610.35826v3) · [代码](https://github.com/nick7nlp/Jev-Selection-Bias)
- [Improving JEV Entailment Reranking with Span Readouts and Selective Adaptation](https://arxiv.org/abs/2610.35654) — 结合选项跨度均值读出与注意力/Gated DeltaNet选择性适配，开展跨请求蕴含重排。作者报告在MC11上改善NeoHorse-1-4B且可训练参数减少逾半；当前摘要未建立向直接决策任务的迁移收益。 `评测` · [PDF](https://arxiv.org/pdf/2610.35654v2)
- [RubriX: A Fast, Fine-Tunable Non-Autoregressive Rubric Judge](https://arxiv.org/abs/2610.34875) — 用独立编码及缓存量表等级嵌入完成非生成式裁判。留出量表准确率提高，长等级描述下延迟近乎不变；在人类标注基准和排序上对Jev的优势并不一致。 `评测` · [PDF](https://arxiv.org/pdf/2610.34875v1)

## 2026-10-25

- [SHIFT-JEV: Certified Abstention and Gain-Gated Continual Adaptation for LLM-Based Decision Models under Distribution Shift](https://arxiv.org/abs/2610.34329) — 为开放LLM决策模型组合校准弃答、漂移监控与收益门控适配。分布偏移下校准改善，但认证阈值在部分偏移测试中仍超过目标风险，保守更新门控也可能损失准确率。 `评测` · [PDF](https://arxiv.org/pdf/2610.34329v1)
- [Decision-Native Recommendation with Large Language Models](https://arxiv.org/abs/2610.34124) — 以树形注意力在隔离候选分支间共享用户历史计算，构造直接选择接口，并在序列推荐中检验顺序一致性、置信校准与选择性计算。 `评测` · [PDF](https://arxiv.org/pdf/2610.34124v1)

## 2026-10-24

- [Decoupling Calibration, Cross-Sectional Ranking, and Execution in Financial News Models](https://zenodo.org/records/23601427) — 在Jev及三个语言模型的金融新闻评测中区分概率校准、方向判别与组合排序。低ECE可伴随弱判别力；样本差异与执行窗口限制对预测和经济效用的比较。 `评测` · [PDF](https://zenodo.org/api/records/23601427/files/V11_arxiv_server.pdf/content)
- [The Hitchhiker's Guide to System 1 Models: Fast Decision-Making Beyond LLMS](https://arxiv.org/abs/2610.33775) — 综述五类System 1模型及其训练部署取舍、校准和快慢级联，以分类体系与生态概览整理既有证据，未建立新的受控比较。 `综述` · [PDF](https://arxiv.org/pdf/2610.33775v2)
- [RoboJev: An Open Vision-Language Judge for Robot Success Detection](https://arxiv.org/abs/2610.33718) — 研究JEV-27B-VL的机器人专用适配与校准迁移，采用按来源施加的KL锚定。同输入比较改善同机器人准确率，但未证实未见域提升；前沿API比较使用更少帧。 `评测` · [PDF](https://arxiv.org/pdf/2610.33718v1)
- [Seeing the Options: Typed Decisions over Visual Candidates with Reusable Option Memory](https://arxiv.org/abs/2610.33702) — 通过可复用选项编码将类型化决策扩展到视觉候选。请求条件化的独立分支保留候选顺序不变性并改善独立编码准确率，缓存降低重复候选推理成本。 `评测` · [PDF](https://arxiv.org/pdf/2610.33702v1)
- [Benchmarking System One Models for Time-Series Decision Making: A Case Study of Jev](https://arxiv.org/abs/2610.33410) — 在时序分类及离散化预测中评测Jev 1.13.0。对部分显式时间模式的表现优于多种数值序列；一些数据集判别接近随机，评分排序与最终决策存在差距。 `评测` · [PDF](https://arxiv.org/pdf/2610.33410v1)

## 2026-10-23

- [Measure Before You Train: Typed Decision Models vs. a Classical Baseline vs. a Generative LLM for Routing a Personal Multilingual Inbox](https://arxiv.org/abs/2610.32955) — 在231封个人邮件上，按线程交叉验证的线性分类器字段准确率领先，却忽略68封需动作邮件中的12封，Jev为3封。按代价选噪声阈值将分类器漏检降至4封。单用户标签、弱回复标签一致性及722封对抗抽样扩展限制了推广。 `评测` · [PDF](https://arxiv.org/pdf/2610.32955v2) · [代码](https://gitlab.com/federicolucca/foyer-measure/-/tree/v2)
- [System One models Are Not Better Rerankers](https://arxiv.org/abs/2610.32318) — 匹配六个Qwen骨干，在十个检索集合比较决策微调与重排微调。9B及以下重排微调更优，27B持平；决策模型校准优势依赖提问措辞，不能抵消较弱排序。 `评测` · [PDF](https://arxiv.org/pdf/2610.32318v1)

## 2026-10-22

- [Jev-DLC: Decision-Level Continual Learning from Typed Feedback](https://arxiv.org/abs/2610.31521) — 在冻结评分器之上，以有界动作与偏好关系通道保存类型化纠正，不增加评分调用或运行时反向传播。时序基准只计入对后续决策的影响；报告收益取决于已有反馈深度。 `评测` · [PDF](https://arxiv.org/pdf/2610.31521v1)
- [How Well Do Decision Models Transfer to Vietnamese? An Empirical Study of Text Classification](https://arxiv.org/abs/2610.31422) — 在13种越南语分类设置及不同标签语言下评测四种决策模型。去除声调符号比网络缩写或拼写错误造成更大退化；双语标签没有一致收益。 `评测` · [PDF](https://arxiv.org/pdf/2610.31422v1)
- [The Value of System 1 Models in Medicine](https://arxiv.org/abs/2610.31315) — 在86项医学任务、14个领域和20种语言上评测四个System 1模型。性能与效率随任务和语言显著变化，翻译后可大幅退化；基准分数不等于临床决策可靠性。 `评测` · [PDF](https://arxiv.org/pdf/2610.31315v2)
- [One Pretrained Decision Model Is Enough for Training-Free Generalist Graph Anomaly Detection](https://arxiv.org/abs/2610.30777) — 将结构、属性及邻域异常证据转成语义图状态，交给冻结决策读出并与统计分数融合。在七个图基准测试无任务训练方案；报告均值不证明对适应性攻击的鲁棒性。 `评测` · [PDF](https://arxiv.org/pdf/2610.30777v1)

## 2026-10-21

- [VX-One: Typed, Calibrated Decision Heads for Real-Time Perimeter Triage](https://arxiv.org/abs/2610.30090) — 在入侵与恶意软件数据集上评估校准类型化决策头。时间划分下的检测收益与较弱多类归因、严重校准漂移并存，报告ECE从0.04升至0.40。重建流与带载荷流量的签名级联覆盖不同；修订摘要将第二阶段恢复范围限定于所覆盖攻击类别。 `评测` · [PDF](https://arxiv.org/pdf/2610.30090v2)
- [Which Differences Matter? Controlled Tests of Rule Transfer, Joint Reliability, and Information Use in Decision Models](https://arxiv.org/abs/2610.30045) — 以可执行规则、交叉状态与受控改写研究迁移和联合正确性。Jev在等价措辞间的答案变化多于相同文本重测；联合可靠性的解释依赖校准参照保留哪些关联。 `评测` · [PDF](https://arxiv.org/pdf/2610.30045v1)
- [Commit or Abstain? System One Decision Models, LLMs, and Missing Legal Authority](https://arxiv.org/abs/2610.29961) — 移除正确法律依据，在标准CaseHOLD准确率之外检验弃答。决策模型以较低报告推理成本达到接近强LLM的准确率，但无有效依据时仍常作选择；一致性门控减少错误。 `评测` · [PDF](https://arxiv.org/pdf/2610.29961v1)
- [When Multiple Choices Are Correct: Asymmetric Probability Allocation in Jev and Other Decision Models](https://arxiv.org/abs/2610.29217) — 检验多个正确选项下的概率分配：即使排序完全正确，也可能有正确项低于均匀阈值；相同选项仍获不同概率。概率阈值不能可靠恢复正确选项集合。 `评测` · [PDF](https://arxiv.org/pdf/2610.29217v1)
- [Our Own Jev: Typed Decisions in One Forward Pass, from an In-House Judge to Open LoRA Models](https://arxiv.org/abs/2610.29052) — 报告内部类型化裁判与开放LoRA决策模型。公开难题结果来自单次种子，开发时已查看评测题；语料版本改变会显著影响小型基准准确率。 `评测` · [PDF](https://arxiv.org/pdf/2610.29052v1)

## 2026-10-20

- [Scan or Index? large Evidence Coverage, Answer Quality, and Cost in Long-Document RAG](https://arxiv.org/abs/2610.28957) — 固定段落、输出预算及回答生成器，比较11种长文档检索配置。全量扫描仍可能在压缩阶段丢失证据；证据覆盖、答案质量与复用成本偏好的配置不同。 `评测` · [PDF](https://arxiv.org/pdf/2610.28957v1)
- [Decision language models as affordable and rapid alternatives to LLM judges of clinical generative AI](https://arxiv.org/abs/2610.28826) — 在四种临床输出评估设置中，使用医师评分及模型参考比较Jev与LLM裁判。一致性及较低实测成本/延迟针对所测裁判配置，不代表临床部署安全。 `评测` · [PDF](https://arxiv.org/pdf/2610.28826v1)
- [DecisionPivot: A Diagnostic Benchmark for Decision Models in LLM Systems](https://arxiv.org/abs/2610.28522) — 将求解器核验的对比组与公开参考任务组合，覆盖七类决策角色。对40个决策模型和14个通用模型的评测区分联合正确性、概率排序与选择性覆盖，揭示公开汇总分数掩盖的差异。 `基准 · 评测` · [PDF](https://arxiv.org/pdf/2610.28522v1)
- [Multimodal Reranking Is a System One Decision](https://arxiv.org/abs/2610.28435) — 将多模态重排视为检索候选上的一次选择；选择读出优于逐候选是非评分，文本决策微调改善文档重排。跨模型比较受规模与代际差异混杂。 `评测` · [PDF](https://arxiv.org/pdf/2610.28435v1) · [代码](https://github.com/Ryenhails/rerank-as-decision)

## 2026-10-19

- [Teacher Supervision, Fixed Representations and Calibration: Exact Risk Calculations for Candidate-Scoring Decision Models](https://arxiv.org/abs/2610.26797) — 在高斯替代模型中推导教师目标、冻结表征与校准的精确风险；实验表明更好的校准和更多学生数据不能消除继承的教师偏差。 `评测` · [PDF](https://arxiv.org/pdf/2610.26797v1)
- [SOMA: Continuous Monitoring and Intervention for System Two Reasoning with System One Models](https://arxiv.org/abs/2610.26793) — 以共享决策模型持续监测推理并逐步干预；无需训练，报告推理token最多减少36%，且不可回答问题上的弃答率提高。 `评测` · [PDF](https://arxiv.org/pdf/2610.26793v1)
- [Typed Decision Models under Prevalence Shift: Decision Training, Calibration, and Implicit Priors](https://arxiv.org/abs/2610.26325) — 区分决策训练与骨干读出，在五个数据集上测试标签分布偏移；收益依任务而变，已有失准比特有的分布偏移脆弱性更突出。 `评测` · [PDF](https://arxiv.org/pdf/2610.26325v1)
- [TimesJev: Thinking Fast on Time Series with System 1 Sufficiency](https://arxiv.org/abs/2610.26002) — 依据充分性与可实现性目标学习门控时间序列压缩及嵌入对齐，实现单次前向决策；在13个数据集上报告性能提升与延迟降低。 `评测` · [PDF](https://arxiv.org/pdf/2610.26002v2)
- [Claim Laundering: When Agent Decision Models Trust Records Over Reality](https://arxiv.org/abs/2610.25947) — 发现托管Jev与开放决策模型在Agent决策中常优先相信成功记录，而非矛盾观察。中间状态证据门控改善开放模型的在线任务成功率，但离线门控校准迁移不佳。 `评测 · 方法` · [PDF](https://arxiv.org/pdf/2610.25947v1)
- [A Cue's Hidden Price: Auditing Seller Influence on AI Shoppers](https://arxiv.org/abs/2610.25843) — 以使选择概率持平的价格溢价衡量卖家线索影响；113,472次受控试验显示Jev抵抗多种线索，但仍受强社会认同声明影响。 `评测` · [PDF](https://arxiv.org/pdf/2610.25843v1)
- [UniJev: Separating Accuracy from Calibration in Trimodal System One Decision Models](https://arxiv.org/abs/2610.25784) — 在文本、图像和视频决策模型中区分监督学习的准确率收益与校准；置信—结果对齐无需强化学习，在2B和9B上降低视觉ECE并保持准确率。 `评测` · [PDF](https://arxiv.org/pdf/2610.25784v1)
- [Truncated Reasoning Under a Budget: Evaluating System-1 Models as Decision-makers](https://arxiv.org/abs/2610.25768) — 在35组推理器与基准组合上评估Jev读取截断推理；训练折选择的策略在离线重放中降低估算成本，留出折准确率小幅下降。 `评测` · [PDF](https://arxiv.org/pdf/2610.25768v1)

## 2026-10-18

- [Narrow Decision Models: A System-1 Architecture for Calibrated, Typed Decisions](https://arxiv.org/abs/2610.25553) — 利用前缀树块注意力及逻辑位置，使组织专用决策对选项顺序不变、问题之间独立；小规模验证测试这些性质与路由表现。 `评测` · [PDF](https://arxiv.org/pdf/2610.25553v1)
- [P(Yes): 15$\times$ Improvements via Test-Time Scaling of Decision Models](https://arxiv.org/abs/2610.25474) — 利用冻结模型的Yes概率搜索候选答案，无需训练即可提高逻辑谜题准确率；标题中的15倍指128题中完全正确数从2增至30。 `评测` · [PDF](https://arxiv.org/pdf/2610.25474v1)
- [System X: An LLM Decision Model That Replies from Its Own KV Cache](https://arxiv.org/abs/2610.25456) — 增加文本回复选项，并复用决策KV缓存进行生成；实测延迟下降，但客服任务收益与指令遵循存在取舍，回复偏好也依裁判而变。 `评测` · [PDF](https://arxiv.org/pdf/2610.25456v1)
- [What Can't Jev Decide? Probing the Limits of One-Pass Decision Models](https://arxiv.org/abs/2610.24929) — 探测单次前向决策模型的状态更新与过期摘要；强记录检索不保证多步更新推理，置信或转交选项无法识别继承的状态错误。 `评测` · [PDF](https://arxiv.org/pdf/2610.24929v1)

## 2026-10-17

- [Native Probability Outputs for Clinical Triage: An Evaluation of Calibration and Decision Accuracy](https://arxiv.org/abs/2610.24692) — 在公开分诊案例上比较原生概率与动作准确率；Jev的实测Brier较低，但动作F1较弱且漏掉澄清需求，体现校准与决策质量的区别。 `评测` · [PDF](https://arxiv.org/pdf/2610.24692v1)
- [Good Judgment, Bad Advice: Decision-Model Controllers Raise Agent Cost Without Improving Success](https://arxiv.org/abs/2610.24649) — 固定终端Agent流程比较五种控制器；Jev在相同实测通过率下增加19%成本，表明有信息量的完成信号未必转化为有效干预。 `评测` · [PDF](https://arxiv.org/pdf/2610.24649v1) · [代码](https://github.com/namanvats/decision-model-controllers)

## 2026-10-16

- [Jarvis: Coordination Deserves a Brain of Its Own in Agentic Interactive Models](https://arxiv.org/abs/2610.23804) — 以类型化决策和版本检查协调运行中任务，随请求变化复核计划与播报结果；固定前后端模型时，语音任务成功数从278项中的29增至192。 `评测` · [PDF](https://arxiv.org/pdf/2610.23804v1)
- [TUPLE-Bench: Evaluating and Mitigating Privacy-Utility Trade-offs in Typed Decision Models](https://arxiv.org/abs/2610.23668) — 在九个决策模型中审核类别、选项分数与置信字段的隐私泄漏；工作流约束量化降低秘密恢复率，同时保留指定下游动作及成本。 `评测` · [PDF](https://arxiv.org/pdf/2610.23668v1) · [代码](https://github.com/qiaoyuan667/tuple-bench)
- [Jev-as-a-Judge for Brazilian Portuguese Information Retrieval: Relevance Assessment and Reranking](https://arxiv.org/abs/2610.23346) — 在四个葡萄牙语检索集合上比较Jev判断与官方标签；条目层面中等一致性可与相近系统排名并存，所测BM25重排效果提升。 `评测` · [PDF](https://arxiv.org/pdf/2610.23346v1)
- [Chinese Decision: A Family of Language Models for Single-Pass Probabilistic Decision-Making](https://arxiv.org/abs/2610.23170) — 通过候选字母logit与分布目标训练中文单次前向决策模型；完整训练的0.8B模型报告1.07%校准误差，未完成训练的2B结果无法隔离规模效应。 `评测` · [PDF](https://arxiv.org/pdf/2610.23170v1) · [代码](https://github.com/yanqiangmiffy/chinese-decision)

## 2026-10-15

- [SAG2: Embedding-Free Multi-Hop Retrieval with BM25 and JEV](https://arxiv.org/abs/2610.22588) — 结合SQLite/BM25检索、托管Jev证据评分与两轮自适应词法扩展。在1000题MuSiQue子集上R@10为86.62%，近似匹配段落判断次数的单轮对照为69.82%；实验测量证据检索，令牌成本不同，未测答案质量或在线延迟。 `评测` · [PDF](https://arxiv.org/pdf/2610.22588v1) · [代码](https://github.com/Zleap-AI/SAG-Benchmark)
- [Literal Lock-In: How Test Language Shifts Literal Attraction in Typed Decision Models on Bengali Idioms](https://arxiv.org/abs/2610.22526) — 用孟加拉语习语题及配对英文释义比较Laya、Lod-lille与Jev。字面干扰项主导孟加拉语错误，校准变差，两个开放模型的置信度甚至反向指示正确性。 `评测` · [PDF](https://arxiv.org/pdf/2610.22526v1)
- [Intern-Decision: Efficient Multimodal Decision Making with Autoregressive Masked Language Modeling](https://arxiv.org/abs/2610.22131) — 在 JSON 骨架中使用掩码决策位实现单次前向多模态选择；报告小模型准确率、时延及小规模校准和委托试验。 `评测` · [PDF](https://arxiv.org/pdf/2610.22131v1)
- [Prism-1: Position- and Rival-Independent Scoring for System One Models](https://arxiv.org/abs/2610.22066) — 以共享位置的独立注意力块为选项评分，从结构上保证顺序与竞争选项独立；在测试的选项变化下保持选择稳定，准确率接近基线。 `评测` · [PDF](https://arxiv.org/pdf/2610.22066v1)
- [Qwen-Audio-Jev: A Unified Interface for Audio Decisions](https://arxiv.org/abs/2610.21614) — 为音频骨干加入 CHOICE、NOUL 和 SCORE 类型化读出；报告 18 个标注配置的结果及相对生成式骨干约 20 倍的推理加速。 `评测` · [PDF](https://arxiv.org/pdf/2610.21614v1)
- [JevAgentHarness: Benchmarking, Deploying and Training Decision Models That Share Control with LLMs](https://arxiv.org/abs/2610.21412) — 在 Agent 轨迹上拟合委托阈值，并用实际到达状态训练 4B 决策模型；发现孤立问题准确率不能代表闭环任务成功率。 `评测` · [PDF](https://arxiv.org/pdf/2610.21412v1)
- [Jev-LiteMAS: Separating Decisions from Generation in Multi-Agent Workflows](https://arxiv.org/abs/2610.21411) — 将专家路由和产物筛查与生成式执行、反馈分开；报告相对 LAS 减少 12.7–54.6% 生成令牌，准确率差距控制在 1.34 个百分点内。 `评测` · [PDF](https://arxiv.org/pdf/2610.21411v1)
- [System1-Arena: Which Decisions Can Be Left to System 1?](https://arxiv.org/abs/2610.21244) — 在 9.2 万问题和 138 个闭环环境中评测决策概率；较强的静态决策准确率并不一致转化为 Agent 成功率。 `评测` · [PDF](https://arxiv.org/pdf/2610.21244v1)

## 2026-10-14

- [Audio System One Model: Typed Probabilistic Perception of Emotion in Speech](https://arxiv.org/abs/2610.22401) — 提出ASOM：在冻结语音和文本编码器上训练620万参数读出器，以一次非生成前向计算回答类型化问题。模型按听众投票分布训练，评测新标签集合及跨语料迁移；详细全文审核待完成。 `评测` · [PDF](https://arxiv.org/pdf/2610.22401v1)
- [Prune the Summary, Not the History: Source-Judged Compaction for Long-Horizon Agents](https://arxiv.org/abs/2610.20927) — 用 Jev 删除缺少环境输出或前序摘要支持的压缩条目；报告在 AppWorld 和 OfficeBench 上提高跨运行可靠性。 `评测` · [PDF](https://arxiv.org/pdf/2610.20927v1)
- [From Detection to Decision: Calibration and Deferral for Prompt-Injection Detection](https://arxiv.org/abs/2610.20907) — 在 47,611 条留出样本上评测检测、校准和放行—阻断—转交策略；Jev 原生概率并非一致优于校准分类器，低漏报运行需要大量转交。 `评测` · [PDF](https://arxiv.org/pdf/2610.20907v1) · [代码](https://github.com/lanqianlong/calibrated-decision-models)
- [Verdict: Encode Once, Decide Many](https://arxiv.org/abs/2610.20778) — 以问题无关的共享状态编码回答多个类型化问题并保持选项不变性；提高与软标签的一致性，同时揭示取消问题感知状态编码的准确率—时延代价。 `评测` · [PDF](https://arxiv.org/pdf/2610.20778v1)
- [The World Won't Wait: Evaluating and Teaching Agents Under a Live Clock](https://arxiv.org/abs/2610.20665) — 在 180 个实时任务中评测，并由慢教师在尝试间教导快学生；报告两轮后 Jev 测试分数从 13.51 提高至 24.19。 `评测` · [PDF](https://arxiv.org/pdf/2610.20665v1)
- [Diagnose Before You Refine: Multi-Dimensional Judge Feedback for Query-Efficient Jailbreak Attacks](https://arxiv.org/abs/2610.19971) — 用多维概率裁判反馈引导查询预算受限的越狱优化，并评测目标查询效率与输出过滤。 `评测` · [PDF](https://arxiv.org/pdf/2610.19971v1)
- [Lost in the Fallback: How Reliably Do Typed Decision Models Use Fallback Options?](https://arxiv.org/abs/2610.19856) — 测试常规选项与回退选项切换及等价回退定义；正确识别类别并不可靠地转化为正确执行回退规则。 `评测` · [PDF](https://arxiv.org/pdf/2610.19856v1)
- [Calibration and Risk-Budgeted Decisions with System One Models](https://arxiv.org/abs/2610.19811) — 通过 Learn Then Test 在风险预算和保守回退条件下选择效用动作；六个数据集上违反目标风险的比例低于朴素阈值选择。 `评测` · [PDF](https://arxiv.org/pdf/2610.19811v1)
- [Selective Reasoning for Typed Decision Models: When to Start, Read, and Stop](https://arxiv.org/abs/2610.19644) — 结合候选读出器与推理启动、读取及停止策略；用匹配前缀对照测量准确率、生成工作量和流水线时间。 `评测` · [PDF](https://arxiv.org/pdf/2610.19644v1)
- [Are AI Decision Models Biased? A Case Study of Jev](https://arxiv.org/abs/2610.19619) — 测试认知与人口属性偏差并扩展合取任务；所选答案稳定仍可能掩盖概率漂移、数值锚定及选项顺序敏感性。 `评测` · [PDF](https://arxiv.org/pdf/2610.19619v1)
- [JevCoder: When Does Decision Delegation Pay Off in Code Repair?](https://arxiv.org/abs/2610.19596) — 研究哪些代码修复决策适合委托；在 400 道共同任务上，报告的 Jev 工作流减少修复模型令牌用量，并提高观察到的修复率。 `评测` · [PDF](https://arxiv.org/pdf/2610.19596v1)
- [Typed Decision Models on Tabular Data](https://arxiv.org/abs/2610.19536) — 通过 21 类保留内容的表格和问题改写比较决策模型与 LLM；成本较低的类型化决策仍对表格组织方式敏感。 `评测` · [PDF](https://arxiv.org/pdf/2610.19536v1)

## 2026-10-13

- [A Survey on Jev: Prior Research, Adaptation Costs, and Evidence of System One Models](https://evan-py-chen.github.io/jev-survey/) — 梳理类型化决策与路由、零样本分类、标签概率读出的关系。区分增加候选模型、定义新决策和满足部署约束的适配成本，并综合成本、准确率及校准的不同证据。 `综述 · 分析` · [PDF](https://evan-py-chen.github.io/jev-survey/jev-survey.pdf) · [代码](https://github.com/evan-py-chen/jev-survey)
- [DecisionRobust: Benchmarking Robustness for JEV Style Decision Models Across Text and Vision](https://arxiv.org/abs/2610.19118) — 以留出目标模型评测文本与视觉攻击；鲁棒性随任务和攻击类型变化，标签一致性复核会降低表观攻击成功率。 `评测` · [PDF](https://arxiv.org/pdf/2610.19118v1)
- [BLADE: Auditing Information Use for Failure Attribution in LLM Multi-Agent Systems](https://arxiv.org/abs/2610.18780) — 用 Jev 审计信息来源到决策的交接，区分错误引入、传播和修复；在五组多智能体基准子集上改善故障步骤定位。 `评测` · [PDF](https://arxiv.org/pdf/2610.18780v1)
- [Jeva: System One Models from First Principles](https://arxiv.org/abs/2610.18773) — 通过独立选项编码、对称聚合和单独覆盖估计，构建支持排列不变性、空答案与缓存复用的决策架构。 `评测` · [PDF](https://arxiv.org/pdf/2610.18773v1)
- [VideoJev: System One Model for Video Understanding and Interaction](https://arxiv.org/abs/2610.18615) — 通过共享决策头和视觉计算复用完成时序定位与视频问答；作者报告推理提速，任务得分相当或提高。 `评测` · [PDF](https://arxiv.org/pdf/2610.18615v1)
- [Nudge the Judge: Uncovering Program Decision Hijacking in Real-World Jev Applications](https://arxiv.org/abs/2610.18612) — 追踪攻击者上下文如何改变Jev应用实际消费的决策。发布基准在优先选取翻转记录的整理子集中有81.5%翻转；影响标签表示潜在后果，不代表已观察到的现实损害。 `评测` · [PDF](https://arxiv.org/pdf/2610.18612v1) · [代码](https://github.com/xiaoxiaohg8d/JevProbe-)
- [Jev-ToM: Evaluating Theory of Mind in Typed Decision Models](https://arxiv.org/abs/2610.18610) — 在 11,117 道心智理论题上评测类型化模型；Jev 在多个能力组领先，但置信筛选、附加理由与候选扩展效果依赖任务。 `评测` · [PDF](https://arxiv.org/pdf/2610.18610v1)
- [Reading Right, Acting Wrong: Diagnosing Decision Failures of System One Models in Agent Loops](https://arxiv.org/abs/2610.18579) — 在 Agent 状态上配对动作选择与事实探针；多数错误动作发生在正确读取信息之后，暴露组合推理与子目标选择缺陷。 `评测` · [PDF](https://arxiv.org/pdf/2610.18579v1)
- [How Reliable Are System-One Decisions in Medicine? A Comparative Study of Jev, Jev-like Models, and LLMs](https://arxiv.org/abs/2610.18529) — 在 15 个医学数据集上测试准确率、提示稳定性与弃答；Jev 的文本任务表现优于数值任务，但识别答案缺失仍困难。 `评测` · [PDF](https://arxiv.org/pdf/2610.18529v1)
- [Judges Follow the Reference: The Derivation Gap in Verifying Tool-Call Arguments](https://arxiv.org/abs/2610.18497) — 不看候选值的参考生成改善包括托管Jev在内的工具参数验证，覆盖三个基准。裁判也会跟随错误参考，因此收益依赖参考质量，并需要额外的推导模型。 `评测` · [PDF](https://arxiv.org/pdf/2610.18497v1) · [代码](https://github.com/SarielMa/DeRef_release)
- [Recalibrating Many Questions with Few Labels: Minimax Rates and Identification Limits](https://arxiv.org/abs/2610.18488) — 在单调校准映射假设下，推导相关问题少标签再校准的极小极大速率与识别限制，并给出合并保序拟合及留出修正方法。 `方法` · [PDF](https://arxiv.org/pdf/2610.18488v1)
- [PRISM: Calibrating Black-Box Judges with Counterfactual Probes](https://arxiv.org/abs/2610.18389) — 以反事实评分探针和人类标签回归修正黑箱裁判；在摘要与故事评测中提高报告的人类排序一致性。 `评测` · [PDF](https://arxiv.org/pdf/2610.18389v1)
- [Jev-Guard: Fast Routing and Auditing Agent Actions over Editable Policy Trees](https://arxiv.org/abs/2610.18326) — 在可编辑策略树中路由审计上下文，再按策略进行安全分类；同时评测独立路由与 Agent 权限门控。 `评测` · [PDF](https://arxiv.org/pdf/2610.18326v1)
- [Consider, Then Choose: Order-Invariant Decisions in System One Models](https://arxiv.org/abs/2610.18233) — 结合独立选项打分与位置均衡的决选比较消除选项顺序依赖，并与循环平均比较准确率及推理成本。 `评测` · [PDF](https://arxiv.org/pdf/2610.18233v1)
- [Cheap, Consistent, Calibrated, but Biased? Typed Decision Models as Judges](https://arxiv.org/abs/2610.18122) — 对八个类型化模型开展十二类 CALM 偏差测试；校准与一致性并不消除成对评审中的情绪语气、位置和来源归因偏差。 `评测` · [PDF](https://arxiv.org/pdf/2610.18122v1)
- [Same Attack, Different Judge: A First Controlled Adversarial Comparison of Jev, LLM Judges, and Purpose-Built Safety Classifiers](https://arxiv.org/abs/2610.17820) — 以相同对抗载荷比较 Jev、LLM 裁判与安全分类器；Jev 对规则式审核攻击的抵抗优于钓鱼任务，同时存在明显良性误报。 `评测` · [PDF](https://arxiv.org/pdf/2610.17820v1)

## 2026-10-12

- [StartLux-Decision: AutoThink Decision Models with Reinforcement Learning for Calibrated Deliberative Decisions](https://arxiv.org/abs/2610.17309) — 结合单次前向 Instant 模型与置信引导的 AutoThink 推理；校准式审慎决策强化学习缩短推理，同时保持报告的准确率。 `评测` · [PDF](https://arxiv.org/pdf/2610.17309v1)
- [Releasing the Inner Jev: A Simple Recipe for Open Decision Models](https://arxiv.org/abs/2610.17205) — 从指令模型读取选项字母 logits，并用 LoRA 决策头微调改善表现；在 OpenDecisions 与 JevBench 上评估准确率和校准。 `评测` · [PDF](https://arxiv.org/pdf/2610.17205v1)
- [FunDM: Cheap & Label-Free Decision Models from Frozen Language Models](https://arxiv.org/abs/2610.17175) — 无需正确答案标签，将冻结语言模型的概率蒸馏到小型决策头，以更少 Transformer 层保留大部分多选准确率。 `评测` · [PDF](https://arxiv.org/pdf/2610.17175v1)
- [ProbabilityBench: Model Evaluation and Calibration with Exact Ground-Truth Uncertainty](https://arxiv.org/abs/2610.17016) — 构造具备精确条件概率与贝叶斯误差的模拟文本任务，直接评测概率质量，并对校准指标本身进行元评估。 `评测` · [PDF](https://arxiv.org/pdf/2610.17016v1)
- [Proactive Physical AI through Continuous Observation and Timely Intervention](https://arxiv.org/abs/2610.16967) — 提出 Jev 风格时机模型，将干预决策与响应生成分离，并用视频生成监督支持连续物理环境观察。 `评测` · [PDF](https://arxiv.org/pdf/2610.16967v1)
- [Does a Hosted Decision Model Respect Irrelevant Alternatives? A Pre-Registered Test of Option-Set Dependence in Jev](https://arxiv.org/abs/2610.16655) — 299,463 次调用显示，即使加入低概率备选项也会改变 Jev 的相对赔率；独立二元打分消除集合依赖，但牺牲准确率。 `评测` · [PDF](https://arxiv.org/pdf/2610.16655v1)
- [Correct Choices, Failed Sequences: Choice2Seq Benchmarks Correctness Retention Across Output Interfaces](https://arxiv.org/abs/2610.16191) — 衡量正确整答选择在逐步构造中保留的比例；Jev 在算术与词汇任务上的高选择准确率可能在串行输出接口下大幅下降。 `评测` · [PDF](https://arxiv.org/pdf/2610.16191v1)

## 2026-10-11

- [Jev, OpenAI, AWS, Perplexity: Do Decision Models Know When They're Wrong?: A pre-registered test of the calibration and accuracy of seven decision models on the same 799 unpublished yes/no decisions](https://zenodo.org/records/23293732) — 复用同一套 799 题并重新调用 Jev，比较七个决策模型；仅报告中的 Perplexity 检查点 ECE 区间整体低于研究阈值。 `评测` · [PDF](https://zenodo.org/api/records/23293732/files/SILT-RP-010-v1.0.pdf/content)
- [RSAJEV: Training-Free Abstaining Prototype Memory for Eliminating Silent Hallucination in JEV-Based Remote Sensing Classification](https://arxiv.org/abs/2610.15742) — 以缓存原型检索替换字母令牌读出，改善 Jev 风格遥感模型的跨数据集分类与开放集弃答。 `评测` · [PDF](https://arxiv.org/pdf/2610.15742v1)
- [Suggested Is Not Superseded: A Pre-Registered Evaluation of a System-One Model as a Memory-Retirement Gate](https://arxiv.org/abs/2610.15710) — 区分已确立的记忆变更与暗示性变更；三分类 Jev 门控减少过早删除，但检出率损失超过预注册预算。 `评测` · [PDF](https://arxiv.org/pdf/2610.15710v1)
- [Poisoned into Action: Context Attacks on Typed Decision Workflows](https://arxiv.org/abs/2610.15537) — 追踪投毒上下文经检索、类型化决策进入持久状态的过程；两个合成工作流显示，防御阻止违规的同时也会扣留正确自动化操作。 `评测` · [PDF](https://arxiv.org/pdf/2610.15537v1) · [代码](https://github.com/WuXixiong/jev-poisoning-bench)

## 2026-10-10

- [Jev: Twenty Times Faster, Seven Points Behind: Does Jev know when it is wrong? A pre-registered test of a decision model's calibration and accuracy beside two general-purpose models](https://zenodo.org/records/23287930) — 在 799 道编程 Agent 与命令安全题上，Jev 配对准确率低于两个通用模型；其校准误差区间跨越研究设定的 ECE 阈值。 `评测` · [PDF](https://zenodo.org/api/records/23287930/files/SILT-RP-009-v1.0-Jev-Twenty-Times-Faster-Seven-Points-Behind.pdf/content)
- [Scoring Explanations Without Reading Them: Structural Shortcuts in Automated-Interpretability Evaluation Data](https://arxiv.org/abs/2610.37676) — 发现自动可解释性评测中的位置与标记捷径，无需读取解释也能得高分。在随机偏移的自然文本窗口中，Jev与开放模拟器会利用解释；研究要求在相同样本上同时报告不读解释的基线。 `评测` · [PDF](https://arxiv.org/pdf/2610.37676v1)
- [The Company a Question Keeps: Auditing Open Jev-Style Models for Retrieval](https://arxiv.org/abs/2610.14631) — 在TREC派生状态上，通过配对改变问题集合、证据及候选资格审计七个开放Jev类模型。模式字段解释Nimble的问题集合翻转；提高数值精度后，Laya-typed的概率变化在所报精度下消失。 `评测` · [PDF](https://arxiv.org/pdf/2610.14631v1)

## 2026-10-09

- [A Thermometer, Not an Analyst: Lawful Uses of a Text Judge in a Live Trading Lab](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7589261) — 研究固定版本Jev新闻标题裁判的六项检查，包括重复性、时间上下文与简单基线；报告微弱或消失的信号及失败后的基础设施修正，未检验交易收益提升。 `评测` · [PDF](https://papers.ssrn.com/sol3/Delivery.cfm/7589261.pdf?abstractid=7589261&mirid=1)
- [DICE: Tilting the Odds through Interface Attacks on System One Model](https://arxiv.org/abs/2610.14404) — 在Jev 1.13.0流水线中分别检验来源忠实性、问题与动作含义及响应相关性。有界替换使6/6个选定状态目标、11/12个问题案例和12/12个过期响应案例在局部回答正确时产生错误决策；对应检查阻止已测干预，但来源核验也拒绝了部分正常输入。 `评测` · [PDF](https://arxiv.org/pdf/2610.14404v2)
- [Does System One Transfer? Calibrated Typed-Decision Models, Label Budgets, and Translation for Indonesian Regional Languages](https://arxiv.org/abs/2610.14112) — 在印尼区域语言的情感与情绪任务上评估Jev和Laya-multilingual。翻译提高准确率，但稳定的ECE掩盖了错误排序能力下降；置信门控级联在本地标签、API成本与准确率之间取舍。 `评测` · [PDF](https://arxiv.org/pdf/2610.14112v1)
- [When Faster Decisions Do Not Make Better Agents: An Empirical Study of Jev in Agent Workflows](https://arxiv.org/abs/2610.13092) — 4,500 次 Agent 执行显示，Jev 降低单次决策成本与时延，但移动任务成功率下降及恢复开销会抵消成功交付层面的收益。 `评测` · [PDF](https://arxiv.org/pdf/2610.13092v1) · [代码](https://anonymous.4open.science/r/jev-emp-5BF4/)

## 2026-10-08

- [One Word Opens the Gate: The Option-Channel Attack on Typed Decision Models as Agent Guardrails](https://arxiv.org/abs/2610.12292) — 区分开放决策护栏的错误放行与错误拦截；选项名称进入模型输入时，误导名称可反转判断。 `评测` · [PDF](https://arxiv.org/pdf/2610.12292v1) · [代码](https://github.com/ArminAzizi98/option-channel-attack)
- [Specialized Decision Models vs. General-Purpose LLMs: Benchmarking Jev Across Knowledge, Reasoning, and Multilingual Tasks](https://arxiv.org/abs/2610.11978) — 在 13 项基准上比较 Jev 与 19 个 LLM；知识任务表现较强，数学文字题明显较弱。 `评测` · [PDF](https://arxiv.org/pdf/2610.11978v1)
- [Can Decision Models Understand Stance? Evaluating Jev Against General-Purpose LLMs](https://arxiv.org/abs/2610.11901) — Jev 在英文 VAST 立场判断上接近 GPT-5.6，在中文对话立场上落后于更强模型，尤其难区分支持与反对。 `评测` · [PDF](https://arxiv.org/pdf/2610.11901v1)
- [Can Jev be Your Q or Policy in Reinforcement Learning?](https://arxiv.org/abs/2610.11692) — 将冻结 Jev 用作策略参照、探索判断及回放评分器；收益取决于学习角色与提供的信息。 `评测` · [PDF](https://arxiv.org/pdf/2610.11692v1)
- [Adversarial Cues in Decision Models Used as Judges: The Role of Request Presentation](https://arxiv.org/abs/2610.11436) — 添加冒号使排序字段请求中的明确错误终值更易被接受，保留插入顺序时两种候选均被拒绝。 `评测` · [PDF](https://arxiv.org/pdf/2610.11436v1)
- [TypedBench: A Benchmark for Calibration, Framing Sensitivity, and Cost in System One Decision Models](https://arxiv.org/abs/2610.11392) — 以策略驱动生成器测试校准、措辞、拒答和成本；错误排序较好不保证概率校准或对证据缺失敏感。 `评测` · [PDF](https://arxiv.org/pdf/2610.11392v1)
- [FastJEV: Understanding Redundancy for Compact JEV Inference](https://arxiv.org/abs/2610.11379) — 为 OmniJev 结合上下文状态复用、候选前缀共享及层剪枝；计算结构更紧凑不保证实测时延下降。 `评测` · [PDF](https://arxiv.org/pdf/2610.11379v1)
- [MetaEncoder: Exploring the Limit of Bi-Encoders for Multimodal System One Decision Making with Natural Language Interface](https://arxiv.org/abs/2610.11316) — 以请求到候选的对比学习训练多模态双编码器；将选项加入请求改善闭集判断，同时保留候选嵌入缓存。 `评测` · [PDF](https://arxiv.org/pdf/2610.11316v1)
- [Can a System-One LLM Perform Knowledge Tracing When Few or No Learners Are Logged?](https://arxiv.org/abs/2610.11135) — 通过阅读器替换及匹配类型化输入测试冷启动知识追踪；Jev 主要受益于模型先验，学习者增加后监督方法追上。 `评测` · [PDF](https://arxiv.org/pdf/2610.11135v1)

## 2026-10-07

- [JevForest: Path Voting for Budgeted Feature Acquisition](https://arxiv.org/abs/2610.10615) — 通过树路径投票在特征预算内选择语义问题；试验中较少的顺序问题比批量提问更贵。 `评测` · [PDF](https://arxiv.org/pdf/2610.10615v1)
- [Where Can a Decision Model Diagnose HVAC Faults? Reasoning Demand, Physical Representation, and Robustness Under Shift](https://arxiv.org/abs/2610.09937) — 在故障诊断中区分物理表征与推理需求；工程特征改善一致性，但迁移稳定不意味着绝对准确率更高或检测有效。 `评测` · [PDF](https://arxiv.org/pdf/2610.09937v1)
- [System Switch: When Should a Fast Decision Model Stop and Think?](https://arxiv.org/abs/2610.09683) — 测试快速决策模型按置信度转交慢速视觉推理器；离线收益未转化为 Doom 关卡通关。 `评测` · [PDF](https://arxiv.org/pdf/2610.09683v1)
- [Visual Jev Rewards: Reference-Bound Verification for Multi-Subject Image Generation](https://arxiv.org/abs/2610.09328) — 训练本地 Qwen 验证器联合判断参考身份与图像条件，将二元概率平均值用作图像生成奖励。 `评测` · [PDF](https://arxiv.org/pdf/2610.09328v1)

## 2026-10-06

- [Calibrated Decisions Are Not Calibrated Probabilities: An Exact-Target Audit of Jev and Three Open Decision Models](https://zenodo.org/records/23179064) — 以精确概率目标和人类分歧审计决策概率：归一化 Noul 更贴近给定基率，逐任务校准则缩小人类投票分布上的接口差距。 `评测` · [PDF](https://zenodo.org/api/records/23179064/files/velu-jev-calibration-audit.pdf/content) · [代码](https://github.com/MohitSV/jev-calibration-audit)
- [From Probabilities to Decisions: Search and Multi-Teacher Distillation with Jev](https://arxiv.org/abs/2610.09188) — 将 Jev 与 Qwen 成对概率蒸馏到小型评估器；匹配预算的国际象棋收益可重复，检索收益仍不确定。 `评测` · [PDF](https://arxiv.org/pdf/2610.09188v1)
- [Agent in a Bottle: Can LLM Agents Turn Their Capabilities Into Cheap, Scalable Artifacts?](https://arxiv.org/abs/2610.08775) — 评测 Agent 为大规模任务构建可复用产物的能力；多数运行损失零样本质量，部分产物以较低预估 API 费用接近 Jev。 `评测` · [PDF](https://arxiv.org/pdf/2610.08775v1) · [代码](https://github.com/aktsonthalia/bottled)
- [Same-Number Citation Swaps: Stress-Testing Jev as a Financial Evidence Judge](https://arxiv.org/abs/2610.08675) — 固定算术与操作数后交换财务引文；Jev 既会漏检错误角色证据，也会拒绝等价证据，显式列标题改变两者权衡。 `评测` · [PDF](https://arxiv.org/pdf/2610.08675v1)
- [Token-Efficient Multi-Agent Collaboration via System One-Guided Computational Division of Labor](https://arxiv.org/abs/2610.08155) — 以 Laya 控制器、小型证据阅读器和有限任务菜单协调 LLM 工作单元；七个基准上报告更少 GPT token 与较低端到端时延。 `评测` · [PDF](https://arxiv.org/pdf/2610.08155v1)
- [When Plans Change Answers: Formalizing Cost-Accuracy Optimization for Semantic Queries](https://arxiv.org/abs/2610.08089) — 形式化按贡献加权的语义查询质量；v2 新增基于置信度的跳过规则，在保证预测输出目标后不再为剩余元组评分。 `评测` · [PDF](https://arxiv.org/pdf/2610.08089v2)
- [Benchmarking System One Models in Online Moderation](https://arxiv.org/abs/2610.07953) — 在五个基准上分离审核规则、检索先例和答案集合；匹配条件下 Jev 从先例获益，Laya 则常仅改变判定比例而未提升区分能力。 `评测` · [PDF](https://arxiv.org/pdf/2610.07953v1) · [代码](https://github.com/FedericoMz/som-moderation-benchmark)
- [SanSi: A Looped Typed Decision Model for System 1.5 Thinking](https://arxiv.org/abs/2610.07730) — 在重复骨干循环后训练类型化读出；八次循环提升同结构模型准确率，但计算更贵，校准不如三次循环。 `评测` · [PDF](https://arxiv.org/pdf/2610.07730v1)
- [Readout Stability in Prefill-Only Decision Models:Zero-Label Prediction and Inference-Time Compute Allocation](https://arxiv.org/abs/2610.07716) — 测试候选菜单变化后的首轮缓存排序，并比较重复询问与模型级联；排序稳定支持计算复用，本身不能识别无标签准确率。 `评测` · [PDF](https://arxiv.org/pdf/2610.07716v1) · [代码](https://github.com/rlisml/jev-cascade)

## 2026-10-05

- [CLM-as-a-Judge: Evaluating an Open Contrastive Decision Model on Public Judge Benchmarks](https://arxiv.org/abs/2610.07177) — 留出集温度缩放降低CLM裁判ECE，但不改善准确率。为保留强裁判至少97%的准确率仍需升级92.3–100%请求；低顺序翻转率不等于有效裁判或已证实的端到端节省。 `评测` · [PDF](https://arxiv.org/pdf/2610.07177v1)
- [ufakzeka-karar: An Open Turkish Typed-Decision Model with Order-Invariant Option Scoring](https://arxiv.org/abs/2610.06744) — 在共享位置独立评分土耳其语选项以消除顺序影响；监督训练优于所测 REINFORCE，温度校准在留出问题类型上反而变差。 `评测` · [PDF](https://arxiv.org/pdf/2610.06744v1)
- [JEV versus LLMs: Accuracy, Cost and Calibration on Seven Political Science Replications](https://arxiv.org/abs/2610.06625) — 复现七项标注与量表研究：Jev 响应更快，多项任务表现接近对照模型，按所报告批处理价格比较时没有费用优势。 `评测` · [PDF](https://arxiv.org/pdf/2610.06625v2)
- [SoK: Semantic Decision Engines in Network Control Loops](https://arxiv.org/abs/2610.06425) — 审计 139 个网络控制论文族，区分决策时延与服务完成验证；排队和候选覆盖检查会改变系统准入结论。 `综述` · [PDF](https://arxiv.org/pdf/2610.06425v1) · [代码](https://github.com/OniReimu/SoK-JEV)
- [GraphDecide: Benchmarking System One Models on Graph Tasks](https://arxiv.org/abs/2610.06354) — 在十四种模型接口配置上评测图结构、图文证据与序列优化；启发式提案改善 Jev 构造质量，相对固定规则的收益随任务变化。 `评测` · [PDF](https://arxiv.org/pdf/2610.06354v1) · [代码](https://github.com/VictorYXL/JevGraphBench)

## 2026-10-04

- [Hidden Risks of Jev: An Empirical Study of Security, Privacy, and Dual Use](https://arxiv.org/abs/2610.04985) — 研究输入操纵、受限输出中的隐私推断与防御检测；官方 Jev 接口实验和 NanoJev 可控训练实验揭示不同风险。 `评测` · [PDF](https://arxiv.org/pdf/2610.04985v1) · [代码](https://github.com/shihe98/Security_Privacy_Jev)

## 2026-10-03

- [System One Models for Wireless Decision-Making:Applications and Performance Evaluation](https://arxiv.org/abs/2610.04345) — 测量天线选择与 RAN 切片的质量／时延权衡：Jev 响应更快，效用收益取决于任务与后续执行成本。 `评测` · [PDF](https://arxiv.org/pdf/2610.04345v1)

## 2026-10-02

- [General Decision Models: Benchmarking and Insights Beyond Jev](https://arxiv.org/abs/2610.03935) — 提出双语JEVal基准及SII-Decision的推理到读出自蒸馏。局部决策效率不保证不确定性校准或多步可靠性；原始摘要报告长轨迹及群体汇总估计中的失效。 `评测` · [PDF](https://arxiv.org/pdf/2610.03935v2)
- [Benchmarking Candidate Coverage in Typed Decision Models](https://arxiv.org/abs/2610.03387) — 固定候选数量并配对保留／移除参考标签，发现 Jev 与 Laya 的缺失检测和错误拒答权衡随任务变化。 `评测` · [PDF](https://arxiv.org/pdf/2610.03387v1)
- [To Jev or Not? Evaluating the Accuracy and Efficiency of Structured Decision Models for Hate-Speech Moderation](https://arxiv.org/abs/2610.03324) — 比较六种决策模型配置的仇恨言论审核表现；补充定义与问题分解并未稳定提高与数据标签的一致性。 `评测` · [PDF](https://arxiv.org/pdf/2610.03324v1)
- [SecJev: Bringing Security Expertise to System One Decision Models](https://arxiv.org/abs/2610.03073) — 用安全 LoRA 适配共享候选评分器；域内提升明显，但相对单 token 生成的延迟收益有限，跨来源仍有误报。 `评测` · [PDF](https://arxiv.org/pdf/2610.03073v1) · [代码](https://github.com/UESTC1010/SecJev)

## 2026-10-01

- [Labels Override Definitions in Jev-Style Typed Decision Models](https://arxiv.org/abs/2610.02586) — 在11项任务及PolicyBench上检验开放决策模型遵循选项标签还是定义。双向修改提示渲染即可在不改权重时引入或消除标签偏差，把所测失效定位到接口渲染，而非必然归因于决策头。 `评测` · [PDF](https://arxiv.org/pdf/2610.02586v1)
- [Fast Models, Slow Evidence: A Paired and Self-Audited Evaluation of System-1 Decision Models for LLM Agent Harnesses](https://arxiv.org/abs/2610.02267) — 配对审计Jev与Laya的7283个Agent框架案例及6640个稳健性变体。Jev在11类决策中领先9类，但两者零样本模型路由均未超过随机；补计成本、留出阈值及内容对照显著收窄部署结论。 `评测` · [PDF](https://arxiv.org/pdf/2610.02267v1)
- [LLM2Jev: LLMs Are Already Jev-Style Decision Models -- When and How to Fine-Tune Them](https://arxiv.org/abs/2610.02076) — 保留架构直接读候选概率，比较无需训练与针对性微调。 `评测` · [PDF](https://arxiv.org/pdf/2610.02076v1)
- [HydroJEV: A one-second, training-free screen for cyber-attack and fault attribution in water distribution networks](https://arxiv.org/abs/2610.02048) — 水系统异常归因中，规则确认的良性分流可减少 LLM 复核负载。 `系统` · [PDF](https://arxiv.org/pdf/2610.02048v1)
- [Code Owns the Simulation, Jev Owns the Evaluation](https://arxiv.org/abs/2610.01834) — 能直接判断的选项与需要内部模拟的选项呈现能力分界。 `评测` · [PDF](https://arxiv.org/pdf/2610.01834v1)
- [Jev-IDS: System One Models for Network Intrusion Detection](https://arxiv.org/abs/2610.01079) — 低标签入侵检测有潜力，但证据来自 NSL-KDD 小规模试验。 `评测` · [PDF](https://arxiv.org/pdf/2610.01079v1) · [代码](https://github.com/jev-ids/jev-ids)
- [Beyond Answer Confidence: A Controlled Audit of Self-Knowledge in a Black-Box Decision Model](https://arxiv.org/abs/2610.01006) — 缺信息或越过知识边界时，高置信不能可靠代表知道答案。 `评测` · [PDF](https://arxiv.org/pdf/2610.01006v1) · [代码](https://github.com/Syntheme/beyond-answer-confidence.)

## 2026-09-30

- [Tron-1B: Fast, Calibrated Typed Decisions with a Set-Attention Option Head](https://zenodo.org/records/23066522) — 提出带集合注意力选项头的双向编码器；需区分使用基准训练集的结果与零样本托管服务的比较。 `模型` · [PDF](https://zenodo.org/api/records/23066522/files/tron-1b-paper.pdf/content)
- [AnyJev Technical Report](https://arxiv.org/abs/2610.00831) — 从预训练模型读出选项概率，以先验归一化和循环置换修正标签与位置偏差；多次前向带来额外成本。 `评测` · [PDF](https://arxiv.org/pdf/2610.00831v1)
- [JevSpawn: Adaptive Agentic Inference through Compositional Action Spaces](https://arxiv.org/abs/2610.00437) — 研究自然语言任务到有限动作空间的动态构造与恢复。 `系统` · [PDF](https://arxiv.org/pdf/2610.00437v1)
- [OmniMed-Jev: Calibrating LVLM Confidence for Trustworthy Medical Multimodal Decisions via System One](https://arxiv.org/abs/2610.00381) — 以匹配骨干和数据的生成式基线检验多模态候选决策接口，研究校准改善及准确率取舍；接口和训练效应未完全分离。 `评测` · [PDF](https://arxiv.org/pdf/2610.00381v1)
- [A First Glance at Jev for Network Traffic Classification: Accuracy, Processing Time, and Cost](https://arxiv.org/abs/2610.00376) — 网络应用流量分类中，少样本 Jev 明显落后于监督树模型。 `评测` · [PDF](https://arxiv.org/pdf/2610.00376v1)
- [When the Right Answer Is Missing: An Arithmetic-Dependent Rejection Bottleneck in Jev](https://arxiv.org/abs/2609.39496) — 正确候选缺失时，即使有拒答选项也可能接受错误数值。 `评测` · [PDF](https://arxiv.org/pdf/2609.39496v1)
- [Bongard: Training Machine Intuition](https://arxiv.org/abs/2609.39111) — 开放 System One 模型通过表征学习和结果反馈训练判断能力。 `方法` · [PDF](https://arxiv.org/pdf/2609.39111v1)
- [OpenJev-RLCD: A Working RLCD Implementation](https://arxiv.org/abs/2609.38850) — 公开 RLCD 风格训练实现，研究适当评分规则与选择性预测。 `方法` · [PDF](https://arxiv.org/pdf/2609.38850v1) · [代码](https://github.com/ZimmyGao/openjev-rlcd)
- [More Choices, Fewer Decisions: Ordinal-Scale Bias in JEV-like Direct-Decision Models](https://arxiv.org/abs/2609.38827) — 序数等级利用不足，增加选项并不保证更细致的实际决策。 `评测` · [PDF](https://arxiv.org/pdf/2609.38827v1) · [代码](https://github.com/Glax147/jev_ordinal_scale_bia)

## 2026-09-29

- [Confident Where People Disagree: A preregistered, bias-corrected test of whether TypeSafe AI’s Jev lowers its confidence when humans disagree, on ChaosNLI](https://zenodo.org/records/23032384) — 研究人类意见分歧与模型置信度，并校正小样本校准噪声。 `评测` · [PDF](https://zenodo.org/api/records/23032384/files/jevbench_paper_Khosla_2026_v1.1.pdf/content)
- [Benchmarking System One decision models against trained classifiers and language models for automated decision gates](https://arxiv.org/abs/2610.00346) — 匹配输入比较模型与监督分类器，排名随标签和读出条件变化。 `评测` · [PDF](https://arxiv.org/pdf/2610.00346v1)
- [Evaluating and Benchmarking the System One Model Jev](https://arxiv.org/abs/2609.37647) — 跨多类公开任务比较 Jev 的分类、校准和选择性预测，发现校准表现随接口与任务变化。 `评测 · 基准` · [PDF](https://arxiv.org/pdf/2609.37647v1)
- [Chinese-Jev: Bringing System One Model to Chinese-Language Tasks](https://arxiv.org/abs/2609.36965) — 研究中文任务的 System One 决策模型，提供多语言对照线索。 `方法` · [PDF](https://arxiv.org/pdf/2609.36965v1)

## 2026-09-28

- [A Noul Log Does Not Identify the Policy](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7525901) — 边际概率不能唯一确定联合事件，直接组合 Noul 可能改变策略。 `分析` · [PDF](https://papers.ssrn.com/sol3/Delivery.cfm/7525901.pdf?abstractid=7525901&mirid=1)
- [Calibrated to Whom? Persona and Language Effects on Cultural Values in JEV](https://arxiv.org/abs/2609.36399) — 文化价值回答受角色与语言影响；高重复性不等于无偏。 `评测` · [PDF](https://arxiv.org/pdf/2609.36399v1)
- [Dyad: Extending Large Language Models with Native Typed Decision-Making](https://arxiv.org/abs/2609.36116) — 为大语言模型加入候选动作编码器，对比冻结骨干与联合强化学习的类型化决策能力。 `评测` · [PDF](https://arxiv.org/pdf/2609.36116v1)
- [Koa-action: Fast and Consistent Structured Decision Making with Generative LLMs](https://arxiv.org/abs/2609.36115) — 单 token 动作输出提供低延迟决策的对照路线。 `方法` · [PDF](https://arxiv.org/pdf/2609.36115v1)
- [Mnemon: Raw Records, Fast Judgments, Slow Thoughts](https://arxiv.org/abs/2609.36059) — 用原始记录、快速判断和慢速推理分层组织代理记忆。 `系统` · [PDF](https://arxiv.org/pdf/2609.36059v1)
- [Jev thinks "I don't know'', but doesn't say it: Introducing Sys1Cal-v1 Dataset for Probability Calibration](https://arxiv.org/abs/2609.35342) — 已知真概率任务显示 Choice、Noul、Score 的数值含义不等价。 `评测 · 基准 · 数据集` · [PDF](https://arxiv.org/pdf/2609.35342v1)
- [The Argument and the Letterhead: Source-Position Coherence in AI Evaluation](https://arxiv.org/abs/2609.35286) — 检查内容评分是否受署名与立场一致性影响，Jev 补充结果较有限。 `评测` · [PDF](https://arxiv.org/pdf/2609.35286v1)
- [NavJev: Efficient Vision-Language Navigation via Action-Centric Visual Compression and Discriminative Action-Semantic Memory](https://arxiv.org/abs/2609.34969) — 通过动作中心表示与判别记忆研究高效视觉导航决策。 `系统` · [PDF](https://arxiv.org/pdf/2609.34969v1)
- [JevVibe: Efficient Classification-Guided Secure Code Generation](https://arxiv.org/abs/2609.34963) — CWE 分类引导代码修复，提高检测器测得的安全通过率。 `系统` · [PDF](https://arxiv.org/pdf/2609.34963v1)
- [JEV as a Judge for Agent Trace Security: An Empirical Comparison with Generative LLM Judges](https://arxiv.org/abs/2609.34862) — 在多个代理轨迹基准上比较安全裁判，联合考察检测质量、有效输出与调用成本。 `评测` · [PDF](https://arxiv.org/pdf/2609.34862v1)
- [When Does Selection Replace Extraction? A Pre-Registered Test of Agent Memory with a Typed Decision Model](https://arxiv.org/abs/2609.34227) — 预注册记忆研究发现小上下文下筛选有效，但可能降低正确拒答。 `评测` · [PDF](https://arxiv.org/pdf/2609.34227v1)
- [Decision Readouts for Text-Mediated Video Anomaly Detection: An Exploratory Evaluation of Jev and Qwen](https://arxiv.org/abs/2609.34180) — 固定视频文本证据比较读出方式，不同数据集结论相反。 `评测` · [PDF](https://arxiv.org/pdf/2609.34180v1)

## 2026-09-27

- [Probability Contracts: Accuracy, Coherence, and Decisions Across LLM Interfaces](https://arxiv.org/abs/2609.37470) — 同一事件换接口可改变动作，概率平均改善不保证决策损失改善。 `评测` · [PDF](https://arxiv.org/pdf/2609.37470v1)
- [Jev in Medicine: A Benchmark Evaluation](https://arxiv.org/abs/2609.34024) — 在四类医学基准上审计 Jev 1.13 的准确率、校准、选择性预测和无法回答问题的处理；结论依赖任务。 `评测` · [PDF](https://arxiv.org/pdf/2609.34024v2)
- [Do System One Decisions Add Up? A Study of Probabilistic Coherence](https://arxiv.org/abs/2609.33971) — 直接分类与分层重构的概率不一致，可改变准确率与校准。 `评测` · [PDF](https://arxiv.org/pdf/2609.33971v1)
- [JET: Justification Evaluation in Transformer](https://arxiv.org/abs/2609.33874) — 直接比较候选似然并复用计算，研究本地决策推理。 `方法` · [PDF](https://arxiv.org/pdf/2609.33874v2)
- [Laya as a Typed Probabilistic Assessor: An Independent Reproduction and a Preregistered Study of Calibration and Selective Escalation](https://arxiv.org/abs/2609.33843) — 复现 Laya 校准并发现门控目标在保留集上未必达成。 `评测` · [PDF](https://arxiv.org/pdf/2609.33843v1)
- [Type-Safe Decision Frameworks for Agentic 5G Control: A Theory-Driven Testbed Characterization of Where They Can Be Applied](https://arxiv.org/abs/2609.33689) — 在控制回路中检验时限、选项合法性和升级可行性。 `系统` · [PDF](https://arxiv.org/pdf/2609.33689v1)
- [COGNIT-Guard: Calibrated Standalone Direct-Decision Guardrails with Heterogeneous CPU-NPU Confidence Cascading under Explicit Latency and False-Positive Constraints](https://arxiv.org/abs/2609.33671) — 以校准后的 CPU 门控和 Laya CPU-NPU 级联筛查提示风险，同时评估误报、时延与域外迁移。 `评测` · [PDF](https://arxiv.org/pdf/2609.33671v1)
- [You Only Edit Once: Incentivizing In-Context Capability of LLMs via Local Demonstration Refinement](https://arxiv.org/abs/2609.33609) — 以决策模型辅助局部示例改写，提高上下文学习能力。 `系统` · [PDF](https://arxiv.org/pdf/2609.33609v1)
- [Evaluating System One Models for Agent Security Decisions: Reliability, Calibration, and Selective Automation](https://arxiv.org/abs/2609.33401) — 平均校准掩盖攻击族盲区，严格漏检约束下自动放行受限。 `评测` · [PDF](https://arxiv.org/pdf/2609.33401v2)
- [Beyond Calibration: Do a Typed-Decision Model's Probabilities Obey the Probability Axioms?](https://arxiv.org/abs/2609.33209) — 逐项检测否定与互斥关系，发现校准之外的概率不一致。 `评测` · [PDF](https://arxiv.org/pdf/2609.33209v1)

## 2026-09-26

- [Knows Its Slips, Reads the Page: A Pre-registered Study of Confidence and Abstention in Jev, a Calibrated Decision Model](https://zenodo.org/records/23288651) — 置信度在输入难度之外仍能预测错误，但随呈现方式漂移；合成任务中显式弃答方向合理，收益敏感度与标签不变性不足。 `评测` · [PDF](https://zenodo.org/api/records/23288651/files/Jev_J1J2.pdf/content) · [代码](https://github.com/QAv2/agi-semantic-core)
- [PACT: Pairwise-Anchored Calibrated Tuning for Single-Token Typed Decisions](https://arxiv.org/abs/2609.35865) — 对比样本、置换一致性与证据必要性约束改善读出稳定性。 `方法` · [PDF](https://arxiv.org/pdf/2609.35865v1) · [代码](https://github.com/BennyLinntu/PACT-Pairwise-Anchored-Calibrated-Tuning-for-Single-Token-Typed-Decisions.)
- [Typed Decision Models: An Early Evidence Audit and Evaluation Checklist](https://arxiv.org/abs/2609.32160) — 梳理早期 Jev 研究，讨论读出方式、训练适配和评测设计如何影响结论。 `综述` · [PDF](https://arxiv.org/pdf/2609.32160v1)

## 2026-09-25

- [Jev at the Agent Authorization Boundary: Evaluating TypeSafe’s Decision Model on Allow, Hold, and Deny](https://zenodo.org/records/22952571) — 以明确策略比较放行、暂缓和拒绝，避免仅用总准确率评价授权。 `评测` · [PDF](https://zenodo.org/api/records/22952571/files/arxiv-preprint.pdf/content)
- [JevAdvBench: A Benchmark and Black-Box Attacks for Reinforcement Learning for Calibrated Decisions Models](https://arxiv.org/abs/2609.31142) — 修订基准包含862个具有审核答案的问题及5,586个保持答案的变体，对初始正确决策进行评估并设重复请求噪声基线。摘要报告置信度过滤后仍有明显决策错误；有效输出格式和高置信度不能建立执行安全性。 `评测 · 基准` · [PDF](https://arxiv.org/pdf/2609.31142v2)
- [JevSoup: System-One Routing for Training-Free LoRA Composition](https://arxiv.org/abs/2609.30922) — 用 Jev 选择 LoRA 专家并进行无需训练的组合。 `系统` · [PDF](https://arxiv.org/pdf/2609.30922v1) · [代码](https://github.com/Leowang980/JevSoup.)
- [LAVOIR: Teaching a Single-Pass Decision Encoder When and What to Ask with Amortized Value of Information](https://arxiv.org/abs/2609.30706) — 训练模型判断何时值得追问信息，而不只在现有选项中猜测。 `方法` · [PDF](https://arxiv.org/pdf/2609.30706v1)

## 2026-09-24

- [How far can a commercial decision model’s probabilities be trusted? A calibration audit of Jev against open and general-purpose classifiers](https://escholarship.org/uc/item/4t4449jv) — 提问形式、标签定义与对照训练暴露均影响校准和模型排名。 `评测` · [PDF](https://escholarship.org/content/qt4t4449jv/qt4t4449jv.pdf)
- [Auditing System-1 Models on Biosecurity-Relevant Benchmarks: Calibration, Selective Prediction, and Permutation Instability in a Non-Generative Model](https://arxiv.org/abs/2609.30454) — 在6020道WMDP/LAB-Bench题目上审计校准、选择性预测与选项顺序稳定性。汇总ECE为0.034、错误识别AUROC为0.820，但任务间差异显著；循环轮换选项改变37.4%的WMDP-Cyber答案，多数不能由相同调用的波动解释。 `评测` · [PDF](https://arxiv.org/pdf/2609.30454v1)
- [JevOut: Natural Context Can Flip Decision Models](https://arxiv.org/abs/2609.30243) — 自然上下文增补经反馈搜索可诱导高置信目标错选。 `攻击 · 评测` · [PDF](https://arxiv.org/pdf/2609.30243v1)
- [Jev in the Wild: A Data-Driven Analysis of the Jev Model's Functionality, Applications and Ecosystem](https://arxiv.org/abs/2609.30216) — 分析公开项目中 Jev 的接口用途、集成方式与采用情况。 `综述` · [PDF](https://arxiv.org/pdf/2609.30216v1)
- [Jev-Mobile: Jev as an Executor for Mobile GUI Agents](https://arxiv.org/abs/2609.30186) — 低频规划与高频有限动作执行分离，降低代理调用成本。 `系统` · [PDF](https://arxiv.org/pdf/2609.30186v1)
- [JEV vs. LLMs as Rubric Judges: Cheaper, Faster, and Wrong in the Same Places](https://arxiv.org/abs/2609.29769) — Jev 与 LLM 裁判常犯相同错误，升级后备模型未必修复高置信错判。 `评测` · [PDF](https://arxiv.org/pdf/2609.29769v2)
- [Just Ask Jev: Reinforcement Learning for Calibrated Decisions as a Zero-Shot Detector of AI Alignment Failures](https://arxiv.org/abs/2609.29429) — 跨多类对齐失败评测 Jev 检测能力，概率排序与硬阈值表现应分开。 `评测 · 基准` · [PDF](https://arxiv.org/pdf/2609.29429v1) · [代码](https://github.com/sumleo/RLCDAlignBench.)
- [From Text Decisions to Pixels: An Study of Jev-Style Visual Choice Model](https://arxiv.org/abs/2609.29283) — 视觉候选概率读出与生成式对照，分析格式和准确率收益来源。 `方法` · [PDF](https://arxiv.org/pdf/2609.29283v1)
- [Calibrated Decision Models for Autonomous Penetration-Testing Harnesses: JEV and Laya as System One Decision Layers for LLM-Driven Pentest Agents](https://arxiv.org/abs/2609.28940) — 研究漏洞确认、严重性、代理裁剪和复核四个决策点。 `系统` · [PDF](https://arxiv.org/pdf/2609.28940v1)
- [Harness Tokenomics: A Router for the Enterprise Agentic Control Plane](https://arxiv.org/abs/2609.28919) — 研究代理路由与缓存的整体费用，而非只看单次 API 单价。 `分析` · [PDF](https://arxiv.org/pdf/2609.28919v2)

## 2026-09-23

- [Jev in Practice: A Composable Python Toolkit for TypeSafe’s System One Decision Model](https://zenodo.org/records/22921974) — 组合式工具包包含校准模块与批处理实验，可辅助复现。 `工具` · [PDF](https://zenodo.org/api/records/22921974/files/daf-jev_combined.pdf/content)
- [Decision Hijacking: Prompt Injection Attacks on Jev's Typed Probabilistic Decisions](https://arxiv.org/abs/2609.28613) — 注入能推移目标概率；独立验证的目标选中率远低于搜索期峰值。 `攻击 · 评测` · [PDF](https://arxiv.org/pdf/2609.28613v1)
- [NumericJev: Jev-like LLM Numerical Decoding with Multiway Decision Trees](https://arxiv.org/abs/2609.28587) — 以多叉决策树逐步缩小数值区间，扩展有限选项接口。 `方法` · [PDF](https://arxiv.org/pdf/2609.28587v1)
- [Same Scores, Different Decisions: Evaluating JEV and Language Models for Legal Document Understanding](https://arxiv.org/abs/2609.27678) — 合同推断中平均分数相近仍可出现逐项决策变化和稳定错误。 `评测` · [PDF](https://arxiv.org/pdf/2609.27678v1) · [代码](https://github.com/ZF-Utokyo/Jev-Benchmark)

## 2026-09-22

- [Typed Decisions at the Edge: A Privacy-Preserving Hybrid Architecture for Everyday Decision Support](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7500140) — 以封闭标签和分桶状态减少上传信息，保留为隐私架构研究。 `系统` · [PDF](https://papers.ssrn.com/sol3/Delivery.cfm/7500140.pdf?abstractid=7500140&mirid=1)
- [When a Judgment Layer's Self-Reported Fields Lie: Cost, Latency and the Failure Boundary of Three Judgment Layers on the Same Items](https://doi.org/10.5281/zenodo.22901853) — 审计裁判层成本、时延与自报字段，区分接入层缺陷和模型错误，并检验配对错误互补性。 `评测` · [PDF](https://zenodo.org/api/records/22901853/files/paper-en.pdf/content) · [代码](https://doi.org/10.5281/zenodo.22901248)
- [Type-Safe Is Not Error-Free: A Constrained Decision Head Follows the Option Name, Not the Rubric Bound to It](https://arxiv.org/abs/2609.26758) — 选项名称可能压过绑定规则，合法输出仍可能语义错误。 `评测` · [PDF](https://arxiv.org/pdf/2609.26758v2)
- [JEV-as-a-Judge: Accept When Confident, Escalate When Unsure](https://arxiv.org/abs/2609.26550) — 置信度门控在部分裁判任务节约费用，但复杂错误与阈值迁移仍是难点。 `评测` · [PDF](https://arxiv.org/pdf/2609.26550v3)
- [REFLEX with Jev for Efficient Selective Control in LLM Agents](https://arxiv.org/abs/2609.26532) — 低置信升级能减少强模型调用；授权边界和近似合法选项影响可靠性。 `系统` · [PDF](https://arxiv.org/pdf/2609.26532v1)
- [Visual Jev: Accurate and Efficient Decisions from Shared Visual Context](https://arxiv.org/abs/2609.25845) — 共享视觉前缀提高批量效率，专用决策头未显示稳定准确率优势。 `评测` · [PDF](https://arxiv.org/pdf/2609.25845v1)

## 2026-09-21

- [Universal Fractal Natural Language Decision Map: Real-Time Edge Triage Across Heterogeneous Domains](https://arxiv.org/abs/2609.25498) — 提出另类边缘决策实现与 JevBench 比较，作为外围对照。 `方法` · [PDF](https://arxiv.org/pdf/2609.25498v2)
- [Jev for Scientific Decisions: Evaluating Semantic Choices and Their Consequences](https://arxiv.org/abs/2609.24965) — 分别检查语义选择、中间计算与最终标签，揭示仅看最终答案可能漏掉的错误。 `评测` · [PDF](https://arxiv.org/pdf/2609.24965v2)
- [Evaluating Decision Models for Text Annotation in Computational Social Science](https://arxiv.org/abs/2609.24574) — 对比决策模型与大模型的文本标注、校准和分流；部分任务可用置信度分流，但高置信错误集中在特定任务。 `评测` · [PDF](https://arxiv.org/pdf/2609.24574v2) · [代码](https://github.com/hazemibrahim97/decision-models-css)
- [Calibrated Decisions at Scale: Converting Police Crash Narratives into Probabilistic Crash Variables with a System One Model (Jev)](https://arxiv.org/abs/2609.24052) — 以盲审人工标签核验 Jev 概率，检验后校准、离散概率分辨率及人工复核预算。 `评测` · [PDF](https://arxiv.org/pdf/2609.24052v1) · [代码](https://github.com/pozapas/jev-calibrated-narrative-coding)
- [Jev-Mem: System-One-Controlled Agentic Memory for Efficient AI Agents](https://arxiv.org/abs/2609.23986) — 用 System One 控制记忆操作，研究代理记忆效率。 `系统` · [PDF](https://arxiv.org/pdf/2609.23986v1)
- [Open-Jev Judgments on CallScreenBench: Calibrated One-Pass Scam Screening with a Small Language Model](https://arxiv.org/abs/2609.23959) — 小模型单次读出用于诈骗电话筛查，并报告校准和决策时机。 `评测 · 基准` · [PDF](https://arxiv.org/pdf/2609.23959v1)

## 2026-09-20

- [this-that-model-1.0: A typed decision model that decides in 30 ms, for a millionth of a cent](https://arxiv.org/abs/2609.23886) — 开放有限候选决策模型，适合作为可训练对照。 `方法` · [PDF](https://arxiv.org/pdf/2609.23886v1)

## 2026-09-19

- [Fast Intent-Driven Service Orchestration with Jev for 6G Edge Networks](https://arxiv.org/abs/2609.23136) — 将决策等待纳入端到端时限，研究有限字段服务编排。 `系统` · [PDF](https://arxiv.org/pdf/2609.23136v1)
- [Replacing Large Language Models with Jev Decision Models for Low-Latency Edge Service Orchestration](https://arxiv.org/abs/2609.22753) — 新请求的有界合同解释受益于低延迟，宽合同限制替代范围。 `系统` · [PDF](https://arxiv.org/pdf/2609.22753v2)

## 2026-09-17

- [Calibration Does Not Compose, Types Destroy Vagueness: The Hidden-Markov and Fuzzy Primitives Missing from System-One Decision Models](https://zenodo.org/records/23064668) — 在显式假设和合成实验下分析潜在状态漂移、重复阈值化如何破坏决策管线的组合可靠性；不是 Jev API 实测。 `分析` · [PDF](https://zenodo.org/api/records/23064668/files/paper.pdf/content)

