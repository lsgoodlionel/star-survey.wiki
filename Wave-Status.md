# Wave 进度

## 2026-11-11 阶段快照

当前 `main` 为 [`4756b6dc59`](https://github.com/lsgoodlionel/star-survey/commit/4756b6dc59b3b8f8bc7ceb44ad07ea57bb49c215)，[Survey CI 42962958268](https://github.com/lsgoodlionel/star-survey/actions/runs/42962958268) 结论为 success。本节只汇总阶段，精确证据以各 Issue 开头的「当前状态」为准。

| 阶段 | 看板状态 | 要点 |
| --- | --- | --- |
| Wave 0 [#37](https://github.com/lsgoodlionel/star-survey/issues/37) | 验收中 | 02 需求矩阵已入库，第六道追溯闸门在 main 上对账通过（#117）；能力映射还没有六层 Accepted |
| Wave 1 [#39](https://github.com/lsgoodlionel/star-survey/issues/39) | 验收中 | 等待在新的不可变候选上用正式组织身份走完连续旅程 |
| Wave 2 [#36](https://github.com/lsgoodlionel/star-survey/issues/36) | 完成 | — |
| Wave 3 [#38](https://github.com/lsgoodlionel/star-survey/issues/38) | 验收中 | 转为 Accepted 的条件已写入 roadmap（#113）：在新候选上用正式身份完成数据和导出旅程 |
| Wave 4 [#40](https://github.com/lsgoodlionel/star-survey/issues/40) | 验收中 | 等待新候选上的正式运营身份验收；#35 的延期范围不变 |
| Wave 5 [#31](https://github.com/lsgoodlionel/star-survey/issues/31) | 完成 | VoiceOver 人工验收 #41 已由 Owner 记录并关闭 |
| Wave 6 [#32](https://github.com/lsgoodlionel/star-survey/issues/32) / [#33](https://github.com/lsgoodlionel/star-survey/issues/33) / [#34](https://github.com/lsgoodlionel/star-survey/issues/34) | 开发中 / 验收中 / 验收中 | 受控恢复执行端仍处于阻断状态（#108、#114 已合并，#118 是 Draft）；rc21 的准出范围见 [#119](https://github.com/lsgoodlionel/star-survey/issues/119)（Owner 已选方案 B：生命周期与恢复分开准出） |

- **Release**：首个预发布 [v0.3.19-rc.1](https://github.com/lsgoodlionel/star-survey/releases/tag/v0.3.19-rc.1) 已于 2026-11-10 发出，不是 stable，也不是生产验收。它的提交早于 #94–#100 等修复，不能代替新候选用于 Wave 1/3/4 的验收。`v0.3.20-rc.1` 被原生阻断挡住，记为不合格，不复用。
- **下一版本范围**：见 [#106](https://github.com/lsgoodlionel/star-survey/issues/106) 和 #107，还在等 Owner 决定。
- **仍未完成**：受控恢复执行端、rc21 原生验收、正式组织身份旅程、生产部署与公网 TLS、能力映射六层对账、正式版准出。

## 2026-11-07 开发与验证快照

当前 `main` 为 [`46766fd4326c370e0a5eeaa8de50235b5abb4a16`](https://github.com/lsgoodlionel/star-survey/commit/46766fd4326c370e0a5eeaa8de50235b5abb4a16)。以下明确区分主线交付、未合并分支验证、本地修改和生产准出；本次仅同步记录，没有合并代码或发布 Release。

- **主线已完成阶段**：Wave 2 [#36](https://github.com/lsgoodlionel/star-survey/issues/36)、Wave 5 [#31](https://github.com/lsgoodlionel/star-survey/issues/31) 的功能/自动化阶段已完成。Wave 5 不再是“待开发”。人工屏幕阅读及其他邮件/SMS 继续按既定延期跟踪，不标记通过。
- **候选已验证**：rc19 `v0.3.19-rc.1` 的 [run 41942118701](https://github.com/lsgoodlionel/star-survey/actions/runs/41942118701) 四平台原生安装、真实升级、备份恢复及卸载证据通过，详见 [#33](https://github.com/lsgoodlionel/star-survey/issues/33)。这不是正式 Release、完整作者旅程、公网 TLS 或产品全面 Accepted。
- **Wave 3 未合并分支**：`codex/wave3-attachment-journey` 的 `360ffd505b067102e65e27565568bdbe200c2f7d`，在 [run 42359012691](https://github.com/lsgoodlionel/star-survey/actions/runs/42359012691) 的 13 个 job 全成功。MySQL/PostgreSQL 主浏览器各 25 通过，另套餐及人员状态各 1；双库附件专项各 1。已补独立导出内容读取、PDF 答卷及生成身份、报告统计、跨版本复合筛选和摘要权限证据。完整范围及限制见 [#38](https://github.com/lsgoodlionel/star-survey/issues/38)。
- **Wave 4 未合并修复**：完成身份查询不可用时停止催答的 `2095621c9268854086a7577b0f6e4eb3e0a21ae0`，属于同一开发分支；[run 42354581222](https://github.com/lsgoodlionel/star-survey/actions/runs/42354581222) 13 个 job 成功。未新增真实邮件/SMS 送达验收，详见 [#40](https://github.com/lsgoodlionel/star-survey/issues/40)。
- **Wave 1 本地待发布修改**：缓存相关修复有本地 MySQL/PostgreSQL 专项结果，尚未提交推送及托管 CI，不借用其他分支的绿灯，详见 [#39](https://github.com/lsgoodlionel/star-survey/issues/39)。
- **仍未完成**：正式作者身份的完整候选旅程、受控恢复及升级失败路径、公开 TLS、最终需求追溯与生产准出分别跟踪；[PR #90](https://github.com/lsgoodlionel/star-survey/pull/90) 仍为草稿，未合并；[Release 准出 #34](https://github.com/lsgoodlionel/star-survey/issues/34) 保持开放。当前机器映射仍为 12 项中 accepted 0、partial 11、not_started 1，不因本轮 CI 自动改为 Accepted。

[Survey 开发与验收看板](https://github.com/users/lsgoodlionel/projects/1) 为私有项目，需使用有权限的 GitHub 账号查看。Issue 保存精确证据，Project 汇总阶段；分支手动运行和验收结果需主动回填，不会由 Codex 对话自动镜像。

## 原有说明与 2026-11-02 历史快照

**核对基线：** `main` [360d9c86ea](https://github.com/lsgoodlionel/star-survey/commit/360d9c86ea26c7c6244c85afc99c9c04801f9437)，2026-11-02。此表只作导航摘要；准入、准出和延期项以[发布路线图](https://github.com/lsgoodlionel/star-survey/blob/main/platform/docs/productization/release-roadmap.md)、各 Wave plan 及[机器能力映射](https://github.com/lsgoodlionel/star-survey/blob/main/platform/docs/productization/capability-map.md)为准。

| Wave | 已有证据 | 后续边界 |
| --- | --- | --- |
| 0 需求与生产骨架 | 需求基线、生产 Compose、生命周期和 Release 代码路径已有实现及自动化检查 | 真正的生产运行与发行证据仍需补齐 |
| 1 发布后闭环 | 隔离真实预览、审批发布、链接/二维码、正式作答、答卷与导出已有本地真实旅程 | 生产 Compose 与发行级证据尚未作为能力 `accepted` 闭合 |
| 2 模板与品牌 | 按确认的本地 Docker 双库口径，功能阶段已收口 | 正式 Release、公开 TLS 与原生生命周期归 Wave 6/发行轨道；能力仍为 `partial` |
| 3 数据产品化 | 数据工作区、跨版本筛选与七格式等已合主线，本地双库和质量 CI 有通过记录 | 正式生产、升级和六层证据仍待验收 |
| 4 通讯录与投放 | 一级投放工作区与问卷内旅程本地双库验收；网易 163 隔离账户验证 SMTP 服务端接受 | Gmail/Outlook 等真实联调与 SMS 按用户决定延期；回执及生产环境不得由 SMTP 接受推断 |
| 5 编辑器与高级题型 | 蓝图和准出要求已定义 | Phase C 布局、三种高级题型配置到作答及专项无障碍正在后续开发 |
| 6 管理与生产验收 | 运营及生产代码路径已有基础 | 管理工作区、四平台原生安装—升级—恢复—卸载、Release 证明和稳定版准出尚未完成 |

Wave 2–4 的**本地功能完成**不等于稳定生产版。旧候选 `v0.3.6-rc.1` 的四平台原生生命周期失败；后续启动修复和诊断通过也不能替代新候选的完整生命周期。[生产运行手册](https://github.com/lsgoodlionel/star-survey/blob/main/platform/deploy/production/README.md)记录准出要求。

相关实施计划：[Wave 3](https://github.com/lsgoodlionel/star-survey/blob/main/docs/superpowers/plans/2026-10-28-wave3-data-productization.md) · [Wave 4](https://github.com/lsgoodlionel/star-survey/blob/main/docs/superpowers/plans/2026-10-28-wave4-audience-delivery.md) · [总计划](https://github.com/lsgoodlionel/star-survey/blob/main/docs/superpowers/plans/2026-10-09-platform-productization-production-upgrade.md)。
