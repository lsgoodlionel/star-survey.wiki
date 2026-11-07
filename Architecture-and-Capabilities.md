# 架构与能力概览

## 2026-11-07 状态说明

已重新读取主线 `46766fd4326c370e0a5eeaa8de50235b5abb4a16` 的能力映射，统计仍是 **accepted 0、partial 11、not_started 1**。该机器记录与开发进度是不同层次：Wave 5 功能/自动化阶段已完成（[#31](https://github.com/lsgoodlionel/star-survey/issues/31)），rc19 四平台候选生命周期已通过（[#33](https://github.com/lsgoodlionel/star-survey/issues/33)），但不扩大为整体生产 Accepted。最新已合并、未合并分支和本地结果请看 [[Wave 进度|Wave-Status]]。以下保留初始架构说明及 11 月 2 日历史快照。

## 原有说明与 2026-11-02 历史快照

Survey 的业务事实来源是 Platform Service。Admin Web 通过同源 `/v1` 访问平台；平台经 Publish Gateway 与 LimeSurvey 引擎及自有插件交互。作答者访问引擎，正式答卷再进入平台投影。业务用户不通过 LimeSurvey `/admin` 完成日常工作。

| 组件 | 职责 | 仓库入口 |
| --- | --- | --- |
| Admin Web（React / TypeScript） | 工作台、问卷编辑、模板、投放、数据与管理界面 | [`platform/apps/admin-web/`](https://github.com/lsgoodlionel/star-survey/tree/main/platform/apps/admin-web) |
| Platform Service（Java / Spring Boot） | 租户、权限、问卷定义、审批、版本、答卷和任务状态 | [`platform/services/business/`](https://github.com/lsgoodlionel/star-survey/tree/main/platform/services/business) |
| Publish Gateway（Python） | 平台到引擎的受控适配与凭据边界 | [`platform/tools/publish-gateway/`](https://github.com/lsgoodlionel/star-survey/tree/main/platform/tools/publish-gateway) |
| LimeSurvey 与自有插件 | 真实预览、正式作答及引擎侧扩展 | [`plugins/`](https://github.com/lsgoodlionel/star-survey/tree/main/plugins) |

目标工作区为工作台、问卷、投放、数据、管理。当前可见入口与待交付目标应按[产品蓝图](https://github.com/lsgoodlionel/star-survey/blob/main/platform/docs/productization/product-blueprint.md)和实际路由核对，不能仅凭目标表推断页面已上线。

## 能力状态如何判定

[机器能力映射](https://github.com/lsgoodlionel/star-survey/blob/main/platform/docs/productization/capability-map.md)由 [`capabilities.json`](https://github.com/lsgoodlionel/star-survey/blob/main/platform/docs/productization/capabilities.json)生成，是产品完成状态的真源。`accepted` 需要**需求、后端、前端、真实流程、生产、追溯**六层证据；Controller、页面或单项测试存在，不等于整项能力验收。

截至 `main` 的 [360d9c86ea](https://github.com/lsgoodlionel/star-survey/commit/360d9c86ea26c7c6244c85afc99c9c04801f9437)，12 项能力为 **accepted 0、partial 11、not_started 1**。Wave 2–4 的本地功能验收与这一生产级统计属于不同口径。最新结果以仓库映射和[发布路线图](https://github.com/lsgoodlionel/star-survey/blob/main/platform/docs/productization/release-roadmap.md)为准。

详细接口、信任边界和 ADR 入口见[平台技术文档](https://github.com/lsgoodlionel/star-survey/blob/main/platform/README.md)及[ADR 目录](https://github.com/lsgoodlionel/star-survey/tree/main/platform/docs/adr)。
