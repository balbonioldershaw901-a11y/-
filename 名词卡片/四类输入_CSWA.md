---
title: 四类输入（Crop / Soil / Weather / Agro）
stage: 1
branch: 2. 四类输入与本土化数据
status: learning
one_liner: 驱动 WOFOST 必喂的 4 样东西：种什么品种(Crop) + 什么土(Soil) + 什么天气(Weather) + 什么时候种收(Agro)。
tags:
  - 名词卡片
  - 模型输入
---

# 四类输入（Crop / Soil / Weather / Agro）

## 一句话人话
想让小麦在电脑里长出来，必须喂齐 4 份档案：**种什么品种（Crop）+ 长在什么土里（Soil）+ 每天啥天气（Weather）+ 哪天种哪天收（Agro）**，再配一点场地初始状态（Site，比如开局土里有多少水 `WAV`）。

## 在你项目里具体指什么
1. **Crop（作物参数）**：`02_data/crop/winter_wheat.py`（官方 WOFOST72 完整参数基底）+ `02_data/crop/scenarios.py`（**2 种生态型** `winter/semi_winter` × **4 档 `SLATB1`** × **4 档 `AMAXTB3`** = **32 个作物参数情景**）。
2. **Soil（土壤参数）**：阶段 1 先用了 `02_data/soils/station_*.soil`（20 站 HWSD 提取）；后纠偏为论文的独立 3 类土壤情景（见 [[土壤情景维度与Table2]]）。
3. **Weather（气象数据）**：`02_data/weather/weather_utils.py` 里的 `BoundedNASAPowerWeatherDataProvider`，用短用户名 `pcseww` 拉取 NASA POWER 逐日气象。
4. **Agro（农事管理）**：3 个播期（如 9 月下旬 / 10 月上旬 / 10 月中旬）+ 结束条件与最大持续天数 `max_duration`。

## 踩过的坑 / 易混点
- **参数串门必报错**：`WAV`（初始有效水）和 `RDMSOL`（土壤最大根深）属于 **Site / Soil**，阶段 1 最初误写进 `winter_wheat.py`（Crop），PCSE 的 `ParameterProvider` 检测到同名参数重复直接罢工。

## 关联节点
- 引擎：[[PCSE与WOFOST]]
- 土壤纠偏：[[土壤情景维度与Table2]]
- 天数截断：[[发育阶段_DVS与max_duration]]
