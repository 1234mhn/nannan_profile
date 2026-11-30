---
created: 2026-11-30
tags:
  - 医学图文分类
  - 方法卡片
  - 自闭症
  - 多粒度
  - 生成文本
---

# UniAR · 方法卡片

## 论文标题
**UniAR: A Unified Framework for Autism Recognition Enhanced by Multi-View Prompt Learning**
（统一框架 + 多视角提示学习增强的自闭症识别）
简称 **UniAR**（Unified Autism Recognition）

## 会议期刊年份
- **ACM Multimedia (MM) '26 · 2026** · Rio de Janeiro, Brazil
- 作者：Lei Xin（武大）, Zeheng Wang（东北师大）, Jiayin Zhu（港科广）等，前三位共同一作
- 单位：武汉大学 / 东北师范大学 / 港科广 / 南京农业大学 / 帝国理工 / 香港科技大学 / 哈佛医学院
- 通讯：Zhenglun Kong（哈佛）

## DOI / 链接
- DOI: 10.1145/3767308.3835308
- 本地全文：`文献/07-肺结节多模态与可解释性/PDF/UniAR-自闭症多粒度提示-ACMMM2026.pdf`

## 一句话做了什么
没有真实诊断报告，就用 GPT-4o 从图里生成 word/phrase/sentence 三级描述，再用 MoE 按粒度对齐视觉原型，做自闭症识别。

## 质疑了什么

- **质疑单模态视觉分析**（对应 [[04-痛点清单]] 模态利用不全）：
  摘要原话——existing ASD recognition methods are often constrained by the **scarcity of diagnostic text data**, forcing them to rely mainly on visual analysis。缺文本 → 只能看图 → 丢掉语义推理。
- **质疑多模态学习在医疗落地的前提**：
  high-quality paired visual-text data is **scarce and expensive**；strict **privacy regulations** severely limit data sharing。即：不是不想做多模态，是拿不到配对数据。
- **质疑"直接拼接/直接融合"**：
  visual prototypes and semantic embeddings differ not only in modality, but also in **abstraction level**；naive concatenation or direct fusion may introduce severe cross-modal mismatch。即：局部视觉线索不该跟句级语义用同一种方式交互。

## 核心方法（分点）

### 三阶段流水线
1. **视觉表示构建**
   - 多层级编码器提多尺度特征
   - **可学习视觉码本**（size=128, dim=256）做最近邻量化，把连续特征映射到离散原型空间，压掉个体外观/背景/采集噪声；用 straight-through estimator 传梯度
2. **语义构建**
   - **GPT-4o 分层提示**生成三级描述：word（孤立属性）/ phrase（局部行为交互）/ sentence（整体诊断上下文）
   - 冻结的 BERT 编码，得到 S_word / S_phrase / S_sent
3. **尺度感知对齐（MSAM）**
   - **MoE 尺度自适应调制**：共享专家 E_s 抓跨尺度共性 + 尺度专属专家 E_d^(k) 抓各粒度特性，门控因子 λ 可学习；每条路由 4 个专家
   - **多尺度交叉注意力**：视觉作 Q，对应粒度的语义作 K/V，再 LayerNorm(x_v + x_s + Attn)
   - 各分支输出聚合后分类

### 损失函数
`L_total = L_cls + α·L_align + β·L_sep + γ·L_fusion + λ_v·L_vq`
（分类 + 跨模态一致性 + 层级互补保留 + 融合质量 + 原型学习稳定）

## 关键结果（带数字，注明数据集）

| 数据集 | 指标 | UniAR | 对比 | 提升 |
|:--|:--|:--|:--|:--|
| ABIDE I（MRI，1112 人，17 站点） | Acc | 78.5% | BrainNetMLP 76.8 / GPT-4o 77.5 | +1.7 / +1.0 |
| ABIDE II（1114 人，19 站点） | Acc | 73.3% | GPT-4o 71.7 | +1.6 |
| MRI 平均 | Acc | **75.9%** | GPT-4o 74.4 | +1.5 |
| HRM（动态面部，131758 帧 / 1535 视频） | Acc | 84.5% | EAC 81.2 / GPT-4o 82.6 | +3.3 / +1.9 |
| Kaggle（静态面部，12381 图） | Acc | 98.7% | EAC 96.3 | +2.4 |
| 面部平均 | Acc | **91.6%** | EAC 88.8 / GPT-4o 90.4 | +2.8 / +1.2 |

### 消融（MRI，逐级加粒度）
| 配置 | Acc | AUC |
|:--|:--|:--|
| 基线（无所有） | 72.7 | 76.2 |
| + word | 73.5 | 76.9 |
| + word + phrase | 74.3 | 77.8 |
| + word + phrase + sentence | 75.0 | 78.5 |
| + 全部（含 fusion） | **75.9** | **79.6** |

### 自建数据集 ASD-MM
- B站 / YouTube / TikTok 的自闭症视频，四分类（正常 / 轻 / 中 / 重）
- 三位临床医生标注，配专家诊断描述（社会能力 / 语言表达 / 行为 三维度）
- 生成描述与专家报告的一致性 ROUGE：B站 R-1 72.3 / YouTube 78.6 / TikTok 77.8

## 可借鉴的点

- **缺文本时的兜底套路**：大模型生成 → 冻结编码器编码 → 当语义锚点。这是最省事的一条路，但要配一致性验证。
- **多粒度不平均用力**：不是简单把三级描述拼一起，而是让 word 对像素、phrase 对区域、sentence 对全局，**按抽象层级匹配**。这个思路比「多尺度特征拼接」更说得通。
- **码本量化当降噪器**：把连续视觉特征映射到有限原型，压掉个体差异，让小样本场景更稳。这个技巧在样本少时值得一试。
- **承认不确定性的写法**：明写「Grad-CAM 不提供每个语义层级的直接因果证据」，同时用 ROUGE 定量验证生成文本的忠实度。**这种自我设限在汇报时很好引用**。

## 局限

### 作者自己承认的
- **Grad-CAM 不是因果证据**：Although Grad-CAM does not provide direct causal evidence for each semantic level，只是定位更集中、更连贯
- 公开基准多是二分（ASD vs 对照），反映不了症状严重度和真实分布偏移 → 才自建 ASD-MM

### 我读出来的
- **生成文本的幻觉风险没被真正解决**：ROUGE 只测 n-gram 重合，测不出"说得通但是错的"。72–78 的 ROUGE 也谈不上高。
- **GPT-4o 生成 → 冻结 BERT 编码 → 对齐**：整条链路的语义上限由 GPT-4o 决定，模型本身没有纠错能力
- **提升幅度小**：MRI 平均只比 GPT-4o 基线高 1.5 个点，Kaggle 静态面部本来基线就 96–98%，2.4 个点意义有限
- **ABIDE 是站点间异质性极强的小样本数据**，78.5% 这个量级在文献里不算突出
- **可解释性仍停留在热图 + 分级描述**，没有做到 MIND 那种概念级归因
- **四分类的 ASD-MM 是自建的**，没有第三方复现，可信度待验证

## 与我的关系
- 相关想法：[[06-创新点池]] —— 「缺文本时用生成文本兜底 + 一致性验证」这条可迁移
- **与 [[05-方法卡片库/MIND]] 的关系**：两篇都面对「没有真实临床文本」，但解法更激进——MIND 用模板拼属性，UniAR 直接让大模型自由生成。
- **与 [[05-方法卡片库/PathPT]] 的关系**：PathPT 用文本生成伪标签当监督，UniAR 用文本当输入锚点。同一资源（冻结的视觉语言模型），两种用法。

## 阅读状态
泛读（用户 2026-11-30 提供 PDF，已读全文）

## 标签
`#medical-vlp` `#ASD` `#多粒度对齐` `#MoE` `#生成文本` `#码本量化` `#可解释性`

---

## 素材来源
用户 2026-11-30 发来 PDF 全文（ACM MM 2026, DOI 10.1145/3767308.3835308），本卡片基于原文摘要 + 方法 + 实验 + 消融 + 定性分析部分整理。
数字均来自原文 Table 1–6 与 Fig. 6，未转引。

---

> 联动：[[09-联动与索引]]
