# HFSS 优化:指标不达标,去调

1. 用 Skill 工具加载 `hfss-design`(它的 `SKILL.md`) —— 其中「卡住了怎么办」定义了什么时候必须停手、"一轮"怎么数、未达标项怎么列。
2. 读 skill 目录下的 `flow/tuning.md` —— 调参流程卡,严格按它执行。

⚠️ **新拓扑第一次求解先看场再开扫**。尖峰不随变量动、宽频全反射时先查切面场图。收敛且无异常时信默认网格。多谐振结构首次不达标先看电流。疑似耦合或一阶预测不可达时查 `flow/interaction-analysis.md`。

调不动、或不知道为什么不工作 → 按退出条件转 `flow/diagnose-current.md` 看机理。

---

用户的要求:

$ARGUMENTS
