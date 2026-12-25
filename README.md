# DNF90 · 宇尤的黄金成长胶囊

**[下载黄金胶囊修复源码.zip](https://github.com/915130555-gif/DNF90/raw/refs/heads/main/%E9%BB%84%E9%87%91%E8%83%B6%E5%9B%8A%E4%BF%AE%E5%A4%8D%E6%BA%90%E7%A0%81.zip)**（100 KiB） · 来自提交 [6c495ac](https://github.com/915130555-gif/DNF90/commit/6c495ace99dc05c0feb5cdf4f5281d4200222d5a)，含 9 个实现文件、8 个测试文件、源码索引和原许可证。

物品 `490702738`，客户端请求 `class1/op515/action190`。本服将该胶囊的默认目标等级设为 **90 级**。若 PVF 明确指定 `[private level target]`，按脚本定义校验执行。

[使用入口](go-server/internal/services/dnfbridge/golden_growth_capsule.go) 校验使用条件和职业分支，[角色结算](go-server/internal/modules/dnf/inventory/golden_growth_capsule.go) 在同一事务内处理升级、转职觉醒、技能重建、任务归档和扣除胶囊。[历史补齐](go-server/internal/modules/dnf/inventory/golden_growth_quest_repair.go) 只处理有相应使用授权记录的角色。

这里按 2026 年 12 月 10 日的本服备份保留修复源码、共享接入文件与回归测试。文件按原目录排列，依赖配套的完整 `go-server` 模块。合入已有服务端时，先比较共享文件，保留其他本地改动。

## 源码和测试索引

| 文件 | 用途 |
| --- | --- |
| [services/dnfbridge/golden_growth_capsule.go](go-server/internal/services/dnfbridge/golden_growth_capsule.go) | op515/action190 请求、PVF 解析、90 级目标策略、成功投影和登录历史修复入口 |
| [modules/dnf/inventory/golden_growth_capsule.go](go-server/internal/modules/dnf/inventory/golden_growth_capsule.go) | 胶囊领域规则、角色结算事务、升级转职觉醒、技能与任务和消耗原子提交 |
| [modules/dnf/inventory/golden_growth_quest_repair.go](go-server/internal/modules/dnf/inventory/golden_growth_quest_repair.go) | 只针对已记录胶囊授权的历史角色补职业、觉醒与任务；包含 84/89 截止边界 |
| [modules/dnf/quest/family_auto_clear.go](go-server/internal/modules/dnf/quest/family_auto_clear.go) | 剧情、深渊、装备槽与卢克/安徒恩准入任务族规划 |
| [services/dnfbridge/game_aligned.go](go-server/internal/services/dnfbridge/game_aligned.go) | 胶囊专用动作与 PVF 兜底路由 |
| [services/dnfbridge/scene_quest_list.go](go-server/internal/services/dnfbridge/scene_quest_list.go) | 任务列表生成期间的授权历史修复挂接 |
| [modules/dnf/inventory/level_up_ticket.go](go-server/internal/modules/dnf/inventory/level_up_ticket.go) | 共享的满级胶囊和等级券结算路径 |
| [services/dnfbridge/level_up_ticket.go](go-server/internal/services/dnfbridge/level_up_ticket.go) | 普通等级券/满级胶囊协议、资源与角色投影 |
| [modules/dnf/inventory/golden_growth_capsule_test.go](go-server/internal/modules/dnf/inventory/golden_growth_capsule_test.go) | 规则、授权、幂等、错误截止等级和外账号拒绝回归 |
| [services/dnfbridge/golden_growth_capsule_test.go](go-server/internal/services/dnfbridge/golden_growth_capsule_test.go) | 请求、真实定义、90 级策略、失败/成功回包与兜底回归 |
| [services/dnfbridge/awakening_repair_test.go](go-server/internal/services/dnfbridge/awakening_repair_test.go) | 已用胶囊角色的二觉与耳环任务真实 PVF 回归 |
| [services/dnfbridge/max_level_capsule_bridge_test.go](go-server/internal/services/dnfbridge/max_level_capsule_bridge_test.go) | 满级胶囊任务和装备槽补齐回归 |
| [modules/dnf/quest/family_auto_clear_test.go](go-server/internal/modules/dnf/quest/family_auto_clear_test.go) | 任务族纯逻辑回归 |
| [modules/dnf/quest/family_auto_clear_real_pvf_test.go](go-server/internal/modules/dnf/quest/family_auto_clear_real_pvf_test.go) | 真实 PVF 的任务等级窗、觉醒匹配和任务族覆盖 |
| [modules/dnf/inventory/private_capsule012_candidate_inventory_test.go](go-server/internal/modules/dnf/inventory/private_capsule012_candidate_inventory_test.go) | 共享满级胶囊的事务回滚与并发隔离回归 |
| [services/dnfbridge/private_capsule012_candidate_bridge_test.go](go-server/internal/services/dnfbridge/private_capsule012_candidate_bridge_test.go) | 满级胶囊的真实资源、任务与职业测试夹具 |
| [services/dnfbridge/use_stackable_rejection.go](go-server/internal/services/dnfbridge/use_stackable_rejection.go) | 未支持的 op515 动作被拒绝时，向客户端回送失败结果 |
