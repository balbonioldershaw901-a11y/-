---
title: 输出指标 TWSO / TAGP / LAI
stage: 1
branch: 3. 生长过程与输出指标
status: learning
one_liner: TWSO 是麦粒干重（产量），TAGP 是地上整株干重，LAI 是叶面积指数（连接卫星遥感的唯一桥梁）。
tags:
  - 名词卡片
  - 输出指标
---

# 输出指标（TWSO / TAGP / LAI）

## 一句话人话
- **`TWSO`**（Total Weight of Storage Organs）：最后打下来的**麦粒干重**（kg/ha，0% 含水），也就是模型算出来的“产量”。
- **`TAGP`**（Total Above-Ground Production）：地上部**整株干重**（秸秆 + 叶子 + 麦粒，kg/ha）。`TWSO / TAGP` 就是收获指数（HI）。
- **`LAI`**（Leaf Area Index，叶面积指数）：**1 平方米地面上顶着几平方米绿叶**。天上的卫星看不见麦粒有多重，但能看见绿叶有多密——所以 **`LAI` 是把机理模型和卫星遥感连起来的桥梁**。

## 在你项目里具体指什么
阶段 1 的 1,920 组基线（`03_outputs/full_current_baseline_maxdur300_summary.csv`）：
- `TWSO`：`0 ~ 5,775.8` kg/ha（其中 **66 组 `TWSO = 0`**）
- `TAGP`：`1,504.7 ~ 14,375.6` kg/ha
- 最大 `LAI`：**仅 `0.64`**（==🔴强烈异常信号==：正常高产冬小麦拔节—抽穗期 `LAI` 应该在 `3 ~ 6` 之间，`0.64` 意味着叶子几乎没长开，这是后续阶段排查的核心线索！）

## 踩过的坑 / 易混点
- **含水率口径差**：WOFOST 算出的 `TWSO` 是 **纯干重（0% 水分）**；而中国统计年鉴和粮站收购的小麦单产是带标准水分的（约 12.5%~13%，阶段 6 会专门核查这个换算）。

## 关联节点
- 发育进度：[[发育阶段_DVS与max_duration]]
- 所属阶段：[[01_起步与原论文_2026-05至06]]
