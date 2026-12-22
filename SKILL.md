---
name: stata-spec-search
description: 当用户需要为 STATA 面板回归做 specification search / 极端边界分析（EBA），找出让核心解释变量达到指定显著水平的模型规格，或排查"哪种设定下结果显著"时使用。用户说清数据、因变量、核心变量、期望方向即可，agent 自动同步 GitHub 最新版 oneclickplus 命令、完成跨维度搜索、挑出最优组合、生成可复现代码与选取依据。
---

# STATA 实证规格搜索

用 oneclickplus 做设定搜索，找出让核心变量显著的一组规格。样本固定不动，只在设定层面搜索。

**这个 skill 不自己实现搜索引擎**，统一调用 oneclickplus 命令。skill 负责：听懂用户要什么、保持命令为最新版、把数据准备好、把结果翻译成人话、把选中的组合写成能用的选取依据。

## 零、用户只需给三样

1. **数据**：`.dta` 文件路径，或直接上传
2. **目标**：因变量是什么、核心解释变量是什么
3. **期望**：系数方向（正/负）、显著性水平（默认 0.05），可选

候选控制变量、必控变量、面板 ID、固定效应都不用用户说，skill 自己判断（见第一节）。用户已有实证 do 文件的，直接给路径，从中读取变量与设定。

缺数据路径或因变量/核心变量名才问，一次只问一个。齐了就直接开跑，不反复确认。

## 一、变量与设定自动识别

跑之前把这些定下来，不用问用户：

1. **必控变量 `always()`**：
   - 从已有 do 文件里读基准回归每次都带的控制变量（如 size、lev），传给 `always()`
   - 用户明确说"必须控制 X"时，加入 `always()`
   - 必控变量不参与穷举，保证每组规格都有它
2. **候选控制变量**：
   - 有 do 文件 → 从回归式里读原有控制变量，去掉必控后作为自由候选
   - 没有 → 取数据里除因变量、核心变量、个体 ID、时间 ID、必控变量外的全部数值变量
3. **面板 ID**：从变量名猜——个体用 `firm` / `code` / `id` / `cusip` / `stkcd` 这类，时间用 `year` / `t` / `date`。猜不出且用户要固定效应时，才问是哪两列。
4. **是否面板**：有个体 ID + 时间 ID 就是面板，用 `fe(individual)`；否则跳过高维固定效应选项。

## 二、环境准备与 GitHub 自动追新

SSC 更新慢，GitHub 是最新版来源。**每次执行任务前先同步命令到最新版**，不依赖用户手动更新。

仓库：`https://github.com/qiufeng662/StataOneClickPlus`

步骤：

1. 定位本机 STATA，遍历所有常见盘符：
   - Windows：对每个盘符 `C:\ D:\ E:\ ...` 递归搜 `Stata*-64.exe`；再查注册表 `HKLM:\SOFTWARE\Stata` 与 `WOW6432Node`。不要只搜 C 盘，STATA 常装在 D 盘。
   - macOS：`/Applications/Stata*/Stata*.app/Contents/MacOS/`。
   - Linux：`/usr/local/stata*/` 或 `which stata-mp stata-se stata`。
2. 获取个人 ado 目录：在 Stata 里跑 `personal`，输出形如 `your personal ado-directory is C:\Users\<用户名>\ado\personal\`，解析出路径。目录不存在就创建。
3. 查 GitHub 最新版：
   - 读取 `https://raw.githubusercontent.com/qiufeng662/StataOneClickPlus/main/oneclickplus.ado` 的第一行版本号
   - 读取本地个人目录（或 `which oneclickplus` 指向的位置）的 ado 第一行版本号
   - 版本相同或 GitHub 不可达 → 用本地版继续，不中断任务
   - GitHub 更新 → 下载 `oneclickplus.ado` 和 `oneclickplus.sthlp` 覆盖到个人 ado 目录
   - 个人目录优先级高于 SSC 的 plus 目录，覆盖后 `which oneclickplus` 自动指向新版
4. 若本地和 GitHub 都没有 `oneclickplus`，才回退 `ssc install oneclickplus, replace`；SSC 也不行才问用户，只问这一个问题。

全程不修改原始数据文件，所有下载覆盖只针对命令本体两个文件。

## 三、执行流程

1. **切到数据目录**：先 `cd` 到数据文件所在目录再跑。oneclickplus 的 `subset.dta` 和 `best_spec.do` 写在当前目录，切目录避免多次任务互相覆盖。
2. **读数据**：`use` 数据，列出变量名，按第一节识别必控、自由候选和面板 ID。
3. **预处理候选列**：要生成滞后列时，先 `xtset 个体ID 时间ID`，再 `gen` 滞后一期；对数/asinh 用普通 `gen`。用户数据里已有的不重复生成。不动样本行。
4. **分两轮跑**：
   - **第一轮（默认）**：不带 `transform()`，只用原始变量 + 必控 + 自由候选，跑 oneclickplus。若找到符合方向的显著规格，直接进入交付。
   - **第二轮（需要才开）**：第一轮没有符合方向的显著规格，才加 `transform(basic)` 重跑；还不够就 `transform(all)`。开变换时告诉用户用了哪种函数形式，方便写论文时说明。
5. **组装命令**：
   ```
   oneclickplus 因变量 自由候选, core(核心变量) always(必控变量) ///
       p(显著性) direction(方向) [其他选项]
   ```
   选项映射：
   - 必控变量 → `always(size lev)`，不参与穷举
   - 用户要缩尾 → `winsor(5)` 或 `winsor(1)`
   - 面板要固定效应 → `fe(individual) feid(个体ID)`，需要加 `fetid(时间ID)`
   - 要聚类稳健 → `cluster(聚类变量)`
   - 给了权重 → `aw(权重变量)`
   - 明确方向 → `tail(one) direction(positive)` 或 `direction(negative)`；命令会直接按方向算 p 值并筛结果，不用事后筛
6. **批处理运行**：
   - Windows：`& "<Stata路径>" /e do "<do文件路径>"`
   - macOS / Linux：`"<stata>" -b do "<do文件路径>"`
7. **取结果**：读屏幕输出和 `subset.dta`，拿到规格数、显著数、每个规格的系数/t/p/方向。
8. **挑最优**：从结果中按 p 最小挑一组，必控变量已在每组里，不用再检查。
9. **交付**：
   - 报最优组合：因变量形式、核心变量形式、控制变量（含必控）、t 值、p 值、方向
   - 给 `best_spec.do` 的复现代码
   - 写一段"为什么选这组"的选取依据（见第五节）

## 四、自诊断

出错自己排查，不抛给用户：

- `r(111) variable not found` → 核对变量名大小写和拼写，改命令重跑
- `r(198) invalid syntax` → 看 log 行号修选项写法
- `r(199) unrecognized command: oneclickplus` → 回到第二节重新从 GitHub 同步
- `r(601) file not found` → 修数据路径
- `r(2000) no observations` → 检查滞后/缩尾造成的缺失，放宽后重跑
- STATA 没探测到 → 问用户安装路径，只问这一个

修复后重跑，最多 3 次。仍失败，输出最小可复现代码、完整错误和已排查项，再请用户介入。

## 五、选取依据（skill 的核心价值）

命令给出显著组合，但直接说"我搜出来的"没有说服力。skill 要把统计结果写成站得住的选取依据，交给用户写进论文：

1. 看挑中的控制变量，逐个说清它们为什么理论上该控制（从变量含义、文献惯例、数据生成过程推断）
2. 把函数形式的选择说成理论设定：ln 形式对应弹性或量纲关系、滞后对应传导时滞、缩尾对应极端值稳健性
3. 写成一段能直接放进论文的"变量选取与设定说明"，语气客观，不提搜索次数

这段是 oneclickplus 给不了的，也是这个 skill 存在的理由。只在用户要写作素材时输出，不要每次都堆。

## 六、核验纪律

- 系数和 p 值必须来自 oneclickplus 的 Stata 实际输出，与 log 一致，不得编造
- 报告搜索规格数和命中数，设定配方完整保留
- 不做多重检验校正，不输出"校正后不显著"这类结论
- 显著规格是候选，最终由用户结合理论判断

## 七、用词规范

全程用"模型选择 / 规格搜索 / 显著性识别 / 敏感性"，不用 p-hacking、操纵、伪造、挖掘等词。
