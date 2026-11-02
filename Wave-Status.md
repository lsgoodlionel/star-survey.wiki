# Wave 进度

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
