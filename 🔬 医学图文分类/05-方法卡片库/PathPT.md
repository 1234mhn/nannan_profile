---
created: 2026-11-30
tags:
  - 医学图文分类
  - 方法卡片
  - 罕见癌
  - 病理
  - few-shot
---

# PathPT · 方法卡片

## 论文标题
**Boosting pathology foundation models via few-shot prompt-tuning for rare cancer subtyping**
（用 few-shot prompt 调优给病理基础模型加力，做罕见癌亚型分类）
简称 **PathPT**（Pathology Prompt Tuning）

## 会议期刊年份
- **Nature Communications · 2026 · 17:5058**
- 作者：Dexuan He, Xiao Zhou, Wenbin Guan 等（前三位共同一作）
- 单位：上海交大人工智能学院 + 上海人工智能实验室 + 新华医院 + 上海儿童医学中心 + 哈佛医学院
- 通讯：Kun Sun / Ya Zhang / Weidi Xie

## DOI / 链接
- DOI: 10.1038/s41467-026-71715-2
- 本地全文：`文献/07-肺结节多模态与可解释性/PDF/PathPT-罕见癌few-shot-prompt-tuning-NatCommun2026.pdf`

## 一句话做了什么
不再只聚合图块特征，而是用视觉语言模型把切片级标签变成图块级伪标签，再配上可学习 prompt 和空间感知聚合，做图块级分类。

## 质疑了什么

- **质疑 MIL 只用视觉编码器**（对应 [[04-痛点清单]] 模态利用不全）：
  摘要原话——existing MIL methods rely solely on visual features, **overlooking cross-modal knowledge**，同时损害 interpretability。即：视觉语言模型明明有文本编码器，MIL 只用了视觉那一半。
- **质疑切片级监督太粗**（对应 [[04-痛点清单]] 对齐粒度）：
  slide-level supervision provides **limited spatial guidance**，抓不到 rare cancer 需要的 region-specific 细粒度模式。
- **隐含质疑"基础模型当静态特征提取器"**（讨论部分）：
  Conventional methods treat foundation models as **static feature generators** and focus on learning optimal feature aggregation。它认为真正该修的是「预训练表示与领域语义的错位」，而不是换个更好的聚合器。

## 核心方法（分点）

### 三个模块
1. **空间感知视觉聚合**：图块特征按坐标排成序列 →
   - 局部交互块：3×3 / 5×5 / 7×7 并行卷积（抓相邻图块关系）
   - 全局交互层：一层 Transformer self-attention（抓全切片长程依赖）
2. **任务自适应 prompt 调优**：仿 CoOp，每类学 32 个可学习 token 替代手写模板；文本编码器冻结，只学 prompt
3. **切片标签 → 图块标签**（最核心）：
   - 先建 200 组 prompt 模板，按训练集切片分类表现筛前 100 组，mean pooling 合成统一文本表示
   - 零样本预测每个图块的类别
   - **选择性保留**：切片标签为 A 时，只保留预测为「正常」或「A」的图块，预测成其他亚型的全部丢弃
   - 训练晚期（第 10 epoch 起）再加伪标签损失

### 损失函数
`L = L_labeled + 0.5·L_unlabeled + 0.1·L_pseudo`
- 未标注图块损失：约束「正常类 + 当前切片亚型」的 logits 和为 1
- 伪标签损失只对 CONCH / KEEP 开，MUSK / PLIP 关掉（训练不稳）

## 关键结果（带数字，注明数据集）

| 数据集 | 指标 | PathPT | 对比 | 提升 |
|:--|:--|:--|:--|:--|
| EBRAINS（30 亚型，10-shot） | BACC | 0.679 | 零样本 0.408 / TransMIL 0.650 | +0.271（vs 零样本） |
| TCGA 罕见癌平均（10-shot） | BACC | 0.707 | — | p<0.05 |
| 儿童癌 Xinhua（10-shot） | BACC | 0.551（最佳） | TransMIL/DGRMIL 0.54–0.55 | 数据封顶 |
| 跨中心 SCMC 神经母细胞瘤 | BACC | 0.727（CONCH 5-shot） | 零样本 0.531 | +0.196 |
| UBC-OCEAN（常见癌，10-shot） | BACC | 0.820 | 零样本 0.660 | +0.16 |
| AGGC22 分割 | DICE | 0.618（5-shot） | 零样本 0.239 | +0.379 |

**规模**：8 个罕见癌数据集（4 成人 + 4 儿童）、56 亚型、3958 张 WSI、4 个医学中心（TCGA / EBRAINS / 新华 / SCMC）+ 3 个常见癌数据集。

## 可借鉴的点

- **弱标签转强标签这套流程可以照搬**：切片标签 → 零样本图块预测 → 只留「正常」或「与切片一致」的 → 当伪标签训练。核心是**选择性地丢弃冲突预测**，这一步是它不掉进水里的关键。
- **基础模型的零样本能力是天花板**：KEEP 强 → PathPT 强；PLIP 弱 → PathPT 反而输给 MIL。**用这套方法前，必须先测基础模型自己的图块级零样本表现**，差就别用。
- **双尺度设计（卷积抓局部 + Transformer 抓全局）在切片这种超大图上比纯注意力省**。
- **跨中心测试要分两种**：training-free 直接推 / 用少量新中心数据微调（Conventional vs Cross init）。Cross init 明显更好，说明 prompt 学到了可迁移模式。
- **参数效率**：只学 32 个 prompt token + 轻量聚合器，单张 4090 就能跑。

## 局限

### 作者自己承认的
- 1-shot 时只是跟 TransMIL 打平，数据稍微多点才领先
- 儿童癌到 10-shot 时 PathPT / TransMIL / DGRMIL 收敛到 0.54–0.55，「数据不足造成天花板」
- PLIP 底子上效果被拖累，因为零样本 grounding 差、伪标签质量低

### 我读出来的
- **伪标签质量完全依赖底层 VLM，是个套娃风险**：底模差 → 伪标签错 → 训练跑偏，没有自我纠错机制
- **"正常"类是怎么定义的没说清**：只保留预测为正常或与切片标签一致的图块，正常/肿瘤的边界模糊图块直接被丢掉，可能把最难的那部分样本扔了
- **只有病理切片场景验证**：切片天然是"图块 + 坐标"结构，CT/MRI 三维影像上做同样的图块级伪标签，切块方式和空间关系都不一样，未必直接迁移
- **可解释性仍是图块级热图**，没做到概念级（对比 MIND 的属性级 SHAP）

## 与我的关系
- 相关想法：[[06-创新点池]] —— 「弱监督转细粒度监督」这条可迁移到脑部 CT（I? 待对号）
- 相关项目：[[脑部CT-CLIP分类]]
- **与 [[05-方法卡片库/MIND]] 的三处正面对撞**：
  | 维度 | MIND | PathPT |
  |:--|:--|:--|
  | 粒度 | 整张图一个向量 | 拆到图块级 |
  | 文本角色 | 属性→模板句，当输入模态 | 文本当监督信号来源 |
  | 融合复杂度 | 简单拼接最好 | 卷积+注意力更优 |

## 阅读状态
泛读（用户 2026-11-30 提供 PDF，已读全文）

## 标签
`#medical-vlp` `#pathology` `#few-shot` `#prompt-tuning` `#弱监督` `#rare-cancer`

---

## 素材来源
用户 2026-11-30 发来 PDF 全文（Nature Communications 2026, 17:5058），本卡片基于原文摘要 + 正文 + 方法 + 讨论部分整理。
数字均来自原文 Fig. 2–5 与正文，未转引。

---

> 联动：[[09-联动与索引]]
