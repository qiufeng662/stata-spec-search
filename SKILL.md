---
name: stata-spec-search
description: 当用户需要对 STATA 面板回归做设定敏感性分析与稳健性检验（specification search / extreme bounds analysis, EBA）时使用。用户给出数据、因变量、核心解释变量与理论预期方向，agent 自动同步 GitHub 最新版 oneclickplus 命令，在控制变量集合、变量函数形式、缩尾、固定效应与标准误层级上系统遍历合理设定，输出全部规格的估计结果与敏感性诊断，并生成可复现代码与变量选取说明。
---

# STATA 设定敏感性分析与稳健性检验

用 oneclickplus 做设定敏感性分析（Extreme Bounds Analysis，Leamer 1983）：在样本固定不动的前提下，系统遍历一组合理的模型设定，检验核心解释变量的系数符号、量级与统计显著性是否对设定选择稳健。

**这个 skill 不自己实现搜索引擎**，统一调用 oneclickplus 命令。skill 负责：听懂研究问题、保持命令为最新版、准备数据与变量、汇总全部规格的诊断结果、撰写可复现代码与变量选取说明。

## 零、用户只需给三样

1. **数据**：`.dta` 文件路径，或直接上传
2. **目标**：因变量是什么、核心解释变量是什么
3. **理论预期**：系数方向（正/负，依据理论或文献）与显著性水平（默认 0.05），可选

候选控制变量、理论必控变量、面板 ID、固定效应都不用用户说，skill 自行识别（见第一节）。用户已有实证 do 文件的，直接给路径，从中读取变量与基准设定。

缺数据路径或因变量/核心变量名才问，一次只问一个。齐了就直接开跑，不反复确认。

## 一、变量与设定自动识别

跑之前把这些定下来，不用问用户：

1. **理论必控变量 `always()`**：
   - 从已有 do 文件的基准回归中读取必须控制的变量（如 size、lev），传给 `always()`
   - 用户明确说"必须控制 X"时，加入 `always()`
   - 必控变量固定在每组回归中，不参与遍历，保证设定符合理论要求
2. **可选控制变量**：
   - 有 do 文件 → 从回归式中读取原有控制变量，去掉必控后作为候选
   - 没有 → 取数据里除因变量、核心变量、个体 ID、时间 ID、必控变量外的全部数值变量
3. **面板 ID**：从变量名推断——个体用 `firm` / `code` / `id` / `cusip` / `stkcd` 这类，时间用 `year` / `t` / `date`。推断不出且需要固定效应时，才问是哪两列。
4. **是否面板**：有个体 ID + 时间 ID 就是面板，用 `fe(individual)`；否则不启用固定效应选项。

## 二、环境准备与 GitHub 自动追新

SSC 更新周期较长，GitHub 是最新版来源。**每次执行任务前先同步命令到最新版**，不依赖用户手动更新。

仓库：`https://github.com/qiufeng662/StataOneClickPlus`

步骤：

1. 定位本机 STATA，遍历所有常见盘符：
   - Windows：对每个盘符 `C:\ D:\ E:\ ...` 递归搜 `Stata*-64.exe`；再查注册表 `HKLM:\SOFTWARE\Stata` 与 `WOW6432Node`。不要只搜 C 盘，STATA 常装在 D 盘。
   - macOS：`/Applications/Stata*/Stata*.app/Contents/MacOS/`。
   - Linux：`/usr/local/stata*/` 或 `which stata-mp stata-se stata`。
2. 获取个人 ado 目录：在 Stata 里跑 `personal`，输出形如 `your personal ado-directory is C:\Users\<用户名>\ado\personal\`，解析出路径。目录不存在就创建。
3. 查 GitHub 最新版：
   - 读取 `https://raw.githubusercontent.com/qiufeng662/StataOneClickPlus/main/oneclickplus.ado` 第一行版本号
   - 读取本地个人目录（或 `which oneclickplus` 指向的位置）的 ado 第一行版本号
   - 只要两边内容不同（版本号或文件内容有差异），就下载 `oneclickplus.ado` 和 `oneclickplus.sthlp` 覆盖到个人 ado 目录；版本相同或 GitHub 不可达则用本地版继续，不中断任务
   - 联动仓库固定只有 `StataOneClickPlus` 这一个，更新的固定是 `oneclickplus.ado` 与 `oneclickplus.sthlp` 两个文件，不需要按文件名推断版本
   - 个人目录优先级高于 SSC 的 plus 目录，覆盖后 `which oneclickplus` 自动指向新版
4. 若本地和 GitHub 都没有 `oneclickplus`，才回退 `ssc install oneclickplus, replace`；SSC 也不行才问用户，只问这一个问题。

全程不修改原始数据文件，所有下载覆盖只针对命令本体两个文件。

## 三、执行流程

1. **切到数据目录**：先 `cd` 到数据文件所在目录再跑。oneclickplus 的 `subset.dta` 和 `best_spec.do` 写在当前目录，切目录避免多次任务互相覆盖。
2. **读数据**：`use` 数据，列出变量名，按第一节识别必控、可选控制变量和面板 ID。
3. **预处理候选列**：要生成滞后列时，先 `xtset 个体ID 时间ID`，再 `gen` 滞后一期；对数/asinh 用普通 `gen`。用户数据里已有的不重复生成。不动样本行。
4. **分层遍历设定**：
   - **第一层（基准设定）**：不带 `transform()`，用原始变量 + 必控 + 可选控制变量，跑 oneclickplus，记录基准结果
   - **第二层（函数形式敏感性）**：若需考察变量函数形式对结论的影响，加 `transform(basic)` 重跑；必要时 `transform(all)`。使用变换时明确报告所用的函数形式及其经济含义
5. **组装命令**：
   ```
   oneclickplus 因变量 可选控制变量, core(核心变量) always(必控变量) ///
       p(显著性) direction(方向) [其他选项]
   ```
   选项映射：
   - 必控变量 → `always(size lev)`，固定在每组回归
   - 缩尾稳健性 → `winsor(5)` 或 `winsor(1)`
   - 面板固定效应 → `fe(individual) feid(个体ID)`，需要加 `fetid(时间ID)`
   - 聚类稳健 → `cluster(聚类变量)`
   - 加权 → `aw(权重变量)`
   - 理论方向 → `tail(one) direction(positive)` 或 `direction(negative)`，按理论假设计算单尾 p 值
6. **批处理运行**：
   - Windows：`& "<Stata路径>" /e do "<do文件路径>"`
   - macOS / Linux：`"<stata>" -b do "<do文件路径>"`
7. **汇总诊断**：读取屏幕输出和 `subset.dta`，报告搜索的规格总数、各规格的系数符号/量级/t 值/p 值，以及核心变量结论在不同设定下的稳定性分布（正向显著占比、负向显著占比、不显著占比）。
8. **交付**：
   - 基准规格与敏感性汇总表：系数方向是否一致、显著性对哪类设定最敏感
   - `best_spec.do`：基准规格的可复现代码
   - 变量选取与设定说明（见第五节）

## 四、自诊断

出错自己排查，不抛给用户：

- `r(111) variable not found` → 核对变量名大小写和拼写，改命令重跑
- `r(198) invalid syntax` → 看 log 行号修选项写法
- `r(199) unrecognized command: oneclickplus` → 回到第二节重新从 GitHub 同步
- `r(601) file not found` → 修数据路径
- `r(2000) no observations` → 检查滞后/缩尾造成的缺失，放宽后重跑
- STATA 没探测到 → 问用户安装路径，只问这一个

修复后重跑，最多 3 次。仍失败，输出最小可复现代码、完整错误和已排查项，再请用户介入。

## 五、变量选取与设定说明（学术规范）

EBA 的价值在于如实报告结论对设定的敏感性。skill 帮助用户把设定写清楚，便于论文写作与复现：

1. 说明理论必控变量的选取依据（来自理论模型或文献惯例）
2. 说明可选控制变量与函数形式（ln 对应弹性或量纲关系、滞后对应传导时滞、缩尾对应极端值稳健性）的经济含义
3. 如实报告遍历的设定类别与规格总数，以及核心结论在全部规格中的稳健性分布
4. 写成一段规范的"变量选取与稳健性说明"，语气客观，与实证结果一致

## 六、核验纪律

- 系数与 p 值必须来自 oneclickplus 的 Stata 实际输出，与 log 一致，不得编造
- 报告搜索空间规模 M 与全部规格的结果分布，设定配方完整保留
- 不作选择性报告：同时呈现稳健与不稳健的规格，由研究者结合理论与经济含义判断
- 遵循 EBA 规范（Leamer, 1983）：结论的可信度取决于其在多大范围的合理设定下保持不变

## 七、用词规范

全程使用"设定敏感性分析 / 稳健性检验 / 极端边界分析（EBA） / 模型选择"等计量经济学规范术语。
