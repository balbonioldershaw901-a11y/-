---
title: PCSE 与 WOFOST
stage: 1
branch: 1. 机理模型引擎
status: learning
one_liner: WOFOST 是“算小麦每天怎么长”的生理公式集合；PCSE 是把这些公式跑起来的 Python 软件壳，两者都不是数据库。
tags:
  - 名词卡片
  - 模型引擎
---

# PCSE 与 WOFOST

## 一句话人话
**WOFOST** 是“算小麦每天怎么光合、分叶、灌浆”的生理公式集合；**PCSE** 是把这些公式跑起来的 Python 框架壳子。**两者都不自带你的研究区数据，数据必须自己喂。**

## 在你项目里具体指什么
- 运行版本：**PCSE 6.0.12**，内部调用 **WOFOST 7.2**（代码里看到的 `Wofost72_WLP_FD` 和 `Wofost72_PP`）。
- 对照的官方开源库：`ajwdewit/pcse`（引擎源码）与 `ajwdewit/pcse_notebooks`（官方示例）。

## 踩过的坑 / 易混点
- **不是数据库**：装好 `pcse` 包后里面没有中国气象站、中国土壤或本地小麦品种，只带了几个欧洲测试文件（如 `ec1.soil`~`ec3.soil`）。
- **旧接口已废弃**：网上老教程常见的 `pcse.db` 和 `WOFOST71SiteDataProvider` 在 PCSE 6.0.12 里已经不能用。
- **Windows 日志权限坑**：直接 `import pcse` 默认会往 `C:\Users\qingy\.pcse\logs` 写日志，受限时需把环境变量指到项目内可写目录。

## 关联节点
- 上游输入：[[四类输入_CSWA]]
- 运行模式：[[水分模式_PP与WLP]]
- 所属阶段：[[01_起步与原论文_2026-05至06]]
