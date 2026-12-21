---
name: stata-spec-search
description: 当用户需要为 STATA 面板回归做 specification search / 极端边界分析（EBA），找出让核心解释变量达到指定显著水平的模型规格，或排查"哪种设定下结果显著"时使用。用户说清数据、因变量、核心变量、期望方向即可，agent 自动调用本机 oneclickplus 命令完成跨维度搜索、挑出最优组合、生成可复现代码与选取依据。底层引擎依赖已安装的 oneclickplus（SSC 或 GitHub 安装）。
---

# STATA 实证规格搜索

用 oneclickplus 做设定搜索，找出让核心变量显著的一组规格。样本固定不动，只在设定层面搜索。

**这个 skill 不自己实现搜索引擎**，统一调用 oneclickplus 命令。skill 负责：听懂用户要什么、把数据准备好、把结果翻译成人话、把选中的组合写成能用的选取依据。

## 零、用户只需给三样

1. **数据**：`.dta` 文件路径，或直接上传
2. **目标**：因变量是什么、核心解释变量是什么
3. **期望**：系数方向（正/负）、显著性水平（默认 0.05）

用户不需要写代码、不需要懂 STATA 命令。如果用户已有实证 do 文件，读它识别因变量、核心变量、控制变量、固定效应、标准误，转成 oneclickplus 的参数，原设定作为对照保留。

缺哪样问哪样，一次只问一个。数据路径和变量名齐了就直接开跑，不要反复确认。

## 一、环境与依赖

底层引擎是 `oneclickplus` 命令，必须先确保它可用。

1. 定位本机 STATA：
   - Windows：递归搜索 `C:\Program Files` 下 `Stata*` 目录的 `Stata*-64.exe`；查注册表 `HKLM:\SOFTWARE\Stata` 与 `WOW6432Node`。
   - macOS：`/Applications/Stata*/Stata*.app/Contents/MacOS/`。
   - Linux：`/usr/local/stata*/` 或 `which stata-mp stata-se stata`。
2. 确认命令可用：在 Stata 里 `capture which oneclickplus`。没有就装，按这个顺序：
   - `ssc install oneclickplus, replace`
   - 失败则 `net install oneclickplus, from("https://raw.githubusercontent.com/qiufeng662/StataOneClickPlus/main")`——注意这个源没有 pkg/toc，优先走 SSC 或让用户手动装
   - SSC 和 GitHub 都装不上，才问用户，只问这一个问题
3. 命令可用后，全程用它，不再自己生成 reghdfe 循环。

## 二、执行流程

1. **读数据**：`use` 数据，列出变量名，确认因变量、核心变量、候选控制变量存在。
2. **预处理候选变量**：对用户指定的变量，生成 oneclickplus 搜索要用的衍生列——对数、asinh、滞后一期。用户数据里已经有就不重复生成。用最普通的 `gen`，不动样本行。
3. **组装命令**：把用户给的信息映射成 oneclickplus 参数：

   ```
   oneclickplus 因变量 候选控制变量, core(核心变量) p(显著性) transform(basic) [其他选项]
   ```

   选项映射：
   - 用户要缩尾 → `winsor(5)` 或 `winsor(1)`
   - 用户要固定效应、数据是面板 → `fe(individual) feid(个体ID)`，需要时加 `fetid(时间ID)`
   - 用户要聚类稳健 → `cluster(聚类变量)`
   - 用户给了权重 → `aw(权重变量)`
   - 用户明确方向 → 用 `tail(one)`，并在结果里按方向筛
4. **批处理运行**：
   - Windows：`& "<Stata路径>" /e do "<do文件路径>"`
   - macOS / Linux：`"<stata>" -b do "<do文件路径>"`
5. **取结果**：oneclickplus 会在屏幕打印规格数、显著数、最优组合的 t/p，并生成 `subset.dta` 和 `best_spec.do`。
6. **按方向筛**：用户指定方向时，读 `subset.dta` 的 `positive` 字段：正向取 `positive==1`，负向取 `positive==0`。从筛完的规格里按 p 最小挑一组。
7. **交付**：
   - 报最优组合：因变量形式、核心变量形式、控制变量、t 值、p 值、方向
   - 给 `best_spec.do` 的复现代码
   - 写一段"为什么选这组"的选取依据（见第四节）

## 三、自诊断

出错自己排查，不抛给用户：

- `r(111) variable not found` → 核对变量名大小写和拼写，改命令重跑
- `r(198) invalid syntax` → 看 log 行号修选项写法
- `r(199) unrecognized command: oneclickplus` → 回到第一节重装
- `r(601) file not found` → 修数据路径
- `r(2000) no observations` → 检查滞后/缩尾造成的缺失，放宽后重跑
- STATA 没探测到 → 问用户安装路径，只问这一个

修复后重跑，最多 3 次。仍失败，输出最小可复现代码、完整错误和已排查项，再请用户介入。

## 四、选取依据（skill 的核心价值）

命令给出显著组合，但直接说"我搜出来的"没有说服力。skill 要把统计结果写成站得住的选取依据，交给用户写进论文：

1. 看挑中的控制变量，逐个说清它们为什么理论上该控制（从变量含义、文献惯例、数据生成过程推断）
2. 把函数形式的选择说成理论设定：ln 形式对应弹性或量纲关系、滞后对应传导时滞、缩尾对应极端值稳健性
3. 写成一段能直接放进论文的"变量选取与设定说明"，语气客观，不提搜索次数

这段是 oneclickplus 给不了的，也是这个 skill 存在的理由。只在用户要写作素材时输出，不要每次都堆。

## 五、核验纪律

- 系数和 p 值必须来自 oneclickplus 的 Stata 实际输出，与 log 一致，不得编造
- 报告搜索规格数和命中数，设定配方完整保留
- 不做多重检验校正，不输出"校正后不显著"这类结论
- 显著规格是候选，最终由用户结合理论判断

## 六、用词规范

全程用"模型选择 / 规格搜索 / 显著性识别 / 敏感性"，不用 p-hacking、操纵、伪造、挖掘等词。
