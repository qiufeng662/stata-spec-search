# 示例

用户不需要写代码、不需要做预处理。在 agent 里说：

> 数据在 mydata.dta，因变量是 roa，核心变量是 dig，想要正向显著。

agent 会自动：

1. 读数据、识别变量
2. 探测 oneclickplus，缺失就从 SSC 装
3. 生成需要的候选列（对数 / asinh / 滞后）
4. 组装命令调用 oneclickplus 跨维度搜索
5. 按方向筛结果，挑出最优组合
6. 输出组合配方、可复现代码、选取依据

## 如果你已有实证 do 文件

把它发给 agent（或给路径），agent 会读它识别因变量、核心变量、控制变量、固定效应、标准误，转成 oneclickplus 的参数，你原来的回归设定作为对照保留。

## 演示数据

仓库里 `do/demo_data.do` 生成一份合成面板，可以用来试跑：

```stata
do do/demo_data.do
```

之后按正常流程让 agent 搜索即可。
