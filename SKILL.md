---
name: stata-spec-search
description: 当用户需要对 STATA 面板回归做设定敏感性分析与稳健性检验（specification search / extreme bounds analysis, EBA）时使用。用户给出数据、因变量、核心解释变量与理论预期方向，agent 自动同步 GitHub 最新版 oneclickplus 命令，在控制变量集合、变量函数形式、缩尾、固定效应与标准误层级上系统遍历合理设定，输出全部规格的估计结果与敏感性诊断，并生成可复现代码与变量选取说明。
---

# STATA 设定敏感性分析

这个 skill 帮你做一件事：把回归设定系统换一遍，看核心变量的系数和显著性稳不稳。样本不动，只换设定。底层调用 [oneclickplus](https://github.com/qiufeng662/StataOneClickPlus) 命令，skill 负责读你的数据、配参数、跑命令、整理结果。

用户只需给三样：

1. 数据：`.dta` 路径，或直接上传
2. 因变量、核心解释变量
3. 理论预期的系数方向（正/负）和显著性水平（默认 0.05），可选

有实证 do 文件就直接给路径，从中读变量和基准设定。缺数据路径或因变量/核心变量名才问，一次只问一个。控制变量、必控变量、面板 ID、固定效应都不用你说。

## 变量怎么定

- 必控变量：从已有 do 文件的基准回归里读（如 size、lev），或你说"必须控制 X"，传给 `always()`，固定在每组回归里
- 可选控制变量：有 do 文件就从回归式里读，去掉必控；没有就取数据里除因变量、核心变量、ID 外的全部数值变量
- 面板 ID：按变量名猜，个体用 `firm` / `code` / `id` / `cusip` / `stkcd`，时间用 `year` / `t` / `date`；猜不出且要固定效应时才问
- 有个体 ID + 时间 ID 就按面板处理，加 `fe(individual)`

## 自动更新命令

GitHub 是最新版来源，SSC 更新慢。每次执行前先同步 `oneclickplus`：

1. 定位本机 STATA：Windows 遍历各盘符搜 `Stata*-64.exe`（别只搜 C 盘）并查注册表；macOS 查 `/Applications/Stata*/`；Linux 查 `/usr/local/stata*/` 或 `which stata-mp stata-se stata`。
2. 在 Stata 里跑 `personal` 拿个人 ado 目录（不存在就创建）。
3. 读 `https://raw.githubusercontent.com/qiufeng662/StataOneClickPlus/main/oneclickplus.ado` 第一行，和本地（或 `which oneclickplus` 指向位置）对比；内容不同就下载 `oneclickplus.ado` 和 `oneclickplus.sthlp` 覆盖到个人目录。个人目录优先级高于 SSC 的 plus 目录。GitHub 不可达就用本地版继续。
4. 本地和 GitHub 都没有才回退 `ssc install oneclickplus, replace`；还不行才问用户，只问这一个问题。

只覆盖命令本体两个文件，不动用户数据。

## 怎么跑

先 `cd` 到数据目录（`subset.dta` 和 `best_spec.do` 写在当前目录），`use` 数据，按上面识别变量。要滞后列就先 `xtset 个体ID 时间ID` 再 `gen`，已有就不重复生成。

分两层跑：

- 基准层：不带 `transform()`，原始变量 + 必控 + 可选控制变量，跑一次 oneclickplus
- 函数形式层：需要看变量形式的影响时加 `transform(basic)`，必要时 `transform(all)`

命令形式：

```
oneclickplus 因变量 可选控制变量, core(核心变量) always(必控变量) ///
    p(显著性) direction(方向) [其他选项]
```

选项对应：必控 → `always(size lev)`；缩尾 → `winsor(5)`；固定效应 → `fe(individual) feid(个体ID)`；聚类 → `cluster(聚类变量)`；加权 → `aw(权重变量)`；理论方向 → `tail(one) direction(positive)` 或 `direction(negative)`。

Windows 用 `& "<Stata路径>" /e do "<do文件路径>"`，macOS / Linux 用 `"<stata>" -b do "<do文件路径>"`。

跑完读屏幕输出和 `subset.dta`，交付三样：

- 基准规格与敏感性汇总：系数方向是否一致、显著性对哪类设定最敏感
- `best_spec.do`：基准规格的可复现代码
- 一段"变量选取与稳健性说明"：说清必控变量的理论依据、可选变量和函数形式的经济含义、遍历的设定类别与规格总数

## 出错排查

- `r(111)` 变量名对不上 → 核对大小写和拼写
- `r(198)` 语法错 → 按 log 行号改选项
- `r(199)` 找不到命令 → 重新从 GitHub 同步
- `r(601)` 找不到文件 → 修数据路径
- `r(2000)` 无观测 → 检查滞后/缩尾造成的缺失，放宽后重跑
- 找不到 STATA → 问安装路径，只问这一个

自己修完重跑，最多 3 次。仍失败就输出最小可复现代码、完整错误、已排查项，再请用户介入。

系数和 p 值一律来自 Stata 实际输出，与 log 一致。报告遍历的规格总数和全部结果分布，稳健与不稳健的都呈现，由研究者结合理论判断。全程使用"设定敏感性分析 / 稳健性检验 / 极端边界分析（EBA） / 模型选择"等规范术语。
