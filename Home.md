# Survey 项目 Wiki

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
