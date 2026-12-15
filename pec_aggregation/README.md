# PEC aggregation tiers

固定 50 个 BGP PEC，每个 PEC 的前缀数按 1、5、10、50、100、200 扩展。因此 BGP 前缀总数依次为 50、250、500、2,500、5,000、10,000。每个规模独立初始化，更新第一个目标 PEC 的 LocalPref，并在更新后恢复初始状态。50 个 PEC 由每个 PEC 独有的 BGP Community 区分，导入策略只保留一条显式 LocalPref 规则。

| 前缀/PEC | BGP 前缀总数 | BGP PEC 数 | OSPF 前缀数 |
|---:|---:|---:|---:|
| 1:1 | 50 | 50 | 445 |
| 1:5 | 250 | 50 | 445 |
| 1:10 | 500 | 50 | 445 |
| 1:50 | 2,500 | 50 | 445 |
| 1:100 | 5,000 | 50 | 445 |
| 1:200 | 10,000 | 50 | 445 |

各规模数据位于对应的 `ratio_1_N` 子目录，`sequence.json` 记录规模与目标 PEC。
生成器为 `generate_pec_aggregation_scaled.py`。
