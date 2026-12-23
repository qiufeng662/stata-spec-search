# stata-spec-search

一个 Agent Skill（兼容 Claude Code / Codex CLI / opencode / Gemini CLI / DSH 等）。你说清数据、因变量、核心变量与理论预期方向，它自动把 oneclickplus 同步到 GitHub 最新版，在多维合理设定下做设定敏感性分析（EBA），输出全部规格的估计结果、稳健性诊断与可复现代码。

底层引擎是 [oneclickplus](https://github.com/qiufeng662/StataOneClickPlus)，已上 SSC。每次执行前 skill 会核对 GitHub 与本地版本，GitHub 更新就自动下载覆盖到 Stata 个人目录，不受 SSC 审核周期限制。skill 负责听懂需求、准备数据、翻译结果、写选取依据，不自己实现搜索引擎。

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

## 更新日志

- **2026-12-23（v2.1）**：每次执行前自动核对 GitHub 最新版 oneclickplus 并覆盖安装到 Stata 个人目录，不受 SSC 审核周期限制；新增必控变量 `always()` 识别与 `direction()` 方向筛选。
- **2026-12-21（v2.0）**：底层引擎改为调用 oneclickplus（已上 SSC），不再自建 reghdfe 循环。新增：候选控制变量/面板 ID 自动识别、两轮搜索（先 raw 再开变换）、按系数方向筛选、选取依据生成。已发布到小红书 SkillHub（展示名「STATA实证规格搜索」）。
- **v1.0**：自建 reghdfe 规格搜索引擎，遍历设定组合输出显著规格表。

## 解决什么问题

实证回归的结论对设定高度敏感：换个因变量口径、加减控制变量、换固定效应或标准误层级，p 值就可能变。结果不显著时，手工试几十上百个组合很痛苦。这个 skill 把这件事交给 agent 自动完成。

## 工作流程

1. 用户给数据路径、因变量、核心变量、期望方向
2. agent 探测本机 STATA，核对 GitHub 最新版 oneclickplus，比本地新就自动下载覆盖安装
3. 读数据、识别必控变量（`always()`）、自由候选、面板 ID、生成需要的候选列
4. 组装命令调用 oneclickplus，先 raw 再按需开变量变换，按方向筛结果
5. 汇总全部规格的诊断结果，报告核心结论的稳健性分布
6. 交付：组合配方 + 复现代码 + 选取依据

样本固定不动，只在设定层面搜索。

## 快速开始

对 agent 说：

> 请安装 Skill：https://github.com/qiufeng662/stata-spec-search

或直接把仓库放到对应 skills 目录，见 [INSTALL.md](INSTALL.md)。

触发语：

> 数据在 mydata.dta，因变量 roa，核心变量 dig，做一下设定敏感性分析，理论预期正向。

或："设定敏感性分析" / "specification search" / "极端边界分析 / EBA" / "稳健性检验"。

## 你会拿到什么

1. 基准规格与敏感性诊断：系数方向、显著性在全部设定下的稳健性分布
2. `best_spec.do`：基准规格的可复现代码
3. 选取依据：一段能写进论文的"为什么选这组"的说明

## 规格空间

由 oneclickplus 提供，六个维度联合搜索：

| 维度 | 覆盖 |
|---|---|
| 控制变量 | 全部真子集穷举 |
| 固定效应 | 个体 / 时间 / 双向 |
| 变量变换 | raw / ln / asinh / sqrt / inv |
| 缩尾 | 1% / 5% |
| 加权 / 聚类 | WLS / 聚类稳健标准误 |
| 推断 | 单尾 / 双尾 |

## 依赖

- 本机 STATA（SE / MP / BE 均可）
- oneclickplus 命令：skill 检测到缺失时自动从 SSC 安装
- 数据为 `.dta`

## 目录结构

```
stata-spec-search/
├── README.md
├── LICENSE
├── INSTALL.md          # 各 agent 安装说明
├── SKILL.md            # 核心 skill
├── do/
│   └── demo_data.do    # 生成演示合成面板
└── examples/
    └── README.md
```

## 用词规范

全程使用"设定敏感性分析 / 稳健性检验 / 极端边界分析（EBA） / 模型选择"等计量经济学规范术语。

## License

[MIT](LICENSE)
