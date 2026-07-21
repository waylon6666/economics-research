# do 文件审计约定

每个分析任务至少应明确以下内容：

```stata
version 17
clear all
set more off
set seed 20260721

* 项目根目录由用户或配置文件提供，不写个人机器路径。
global project_root "<confirmed-project-root>"

* 读取前确认主键和时间范围。
use "${project_root}/data/final/analysis_panel.dta", clear
isid entity_id time_id
assert inrange(year, <start>, <end>)

* 每次 merge 后保留并报告匹配状态。
merge 1:1 entity_id time_id using "${project_root}/data/final/controls.dta"
tab _merge
assert _merge == 3
drop _merge
```

审计表必须包含：输入文件、主键、合并类型、合并后观测数、筛选前后观测数、缺失处理、固定效应、聚类层级、依赖包、随机种子、输出文件与执行日期。

对 `D.`、`L.`、`F.` 或手工差分：先 `xtset entity_id time_id`，再确认首期和跨实体边界被正确处理。对多期变化：报告各相对期样本量，不把无支持期的估计写成动态结论。
