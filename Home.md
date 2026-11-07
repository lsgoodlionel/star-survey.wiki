# Survey 项目 Wiki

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

Survey 是基于 LimeSurvey 7.1.2 引擎构建的中文问卷管理与交付平台。自有平台代码主要位于仓库的 `platform/` 与 `plugins/`。本 Wiki 提供导航和操作入口；需求、实现和验收状态以主仓库文档及机器能力映射为准。

> 状态基线：`main` 提交 [360d9c86ea](https://github.com/lsgoodlionel/star-survey/commit/360d9c86ea26c7c6244c85afc99c9c04801f9437)，核对于 2026-11-02。Wave 2 模板与品牌、Wave 3 数据、Wave 4 投放的**本地功能**已有验收；Wave 5 正在推进。机器能力映射仍为 12 项中 accepted 0、partial 11、not_started 1。正式 Release、公网 TLS 与四平台原生安装、升级、恢复、卸载尚无完整准出证据，不能将当前代码称为稳定生产版。

## 从这里开始

- [[架构与能力概览|Architecture-and-Capabilities]]：系统边界、主要工作区与能力状态。
- [[开发与 CI|Development-and-CI]]：开发入口、按范围验证与 GitHub Actions。
- [[Wave 进度|Wave-Status]]：各阶段本地功能与生产验收边界。
- [[部署、升级与备份恢复|Production-Operations]]：生产手册和发行验收入口。
- [[文档索引|Documentation-Index]]：权威设计、需求、计划、追溯及运行手册。

## 权威来源

[仓库 README](https://github.com/lsgoodlionel/star-survey/blob/main/README.md) · [产品蓝图](https://github.com/lsgoodlionel/star-survey/blob/main/platform/docs/productization/product-blueprint.md) · [发布路线图](https://github.com/lsgoodlionel/star-survey/blob/main/platform/docs/productization/release-roadmap.md) · [机器能力映射](https://github.com/lsgoodlionel/star-survey/blob/main/platform/docs/productization/capability-map.md) · [当前进度](https://github.com/lsgoodlionel/star-survey/blob/main/docs/agent/PROGRESS.md)

Wiki 页面是索引，不取代仓库中的测试、CI 和发布证据；状态变化时先更新仓库真源，再同步 Wiki。
