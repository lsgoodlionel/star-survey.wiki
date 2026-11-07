# 开发与 CI

## 2026-11-07 精确提交证据索引

- 主线仍为 `46766fd4326c370e0a5eeaa8de50235b5abb4a16`。未合并分支 `360ffd505b067102e65e27565568bdbe200c2f7d` 的 [run 42359012691](https://github.com/lsgoodlionel/star-survey/actions/runs/42359012691) 13 个返回 job 全成功。
- [MySQL 浏览器](https://github.com/lsgoodlionel/star-survey/actions/runs/42359012691/job/128363607167) / [PostgreSQL 浏览器](https://github.com/lsgoodlionel/star-survey/actions/runs/42359012691/job/128363607202)：各 25 主套件、1 套餐、1 人员状态通过；日志有独立读取 XLSX/SAV/DOCX/PDF/统计报告与跨版本复合筛选成功记录。
- [MySQL 附件专项](https://github.com/lsgoodlionel/star-survey/actions/runs/42359012691/job/128363199622) / [PostgreSQL 附件专项](https://github.com/lsgoodlionel/star-survey/actions/runs/42359012691/job/128363199546)：各 1 通过，上传、答卷回读、下载附件包、资源清理均有证据。专项成功不等于完整 CI、候选或生产准出。
- Wave 4 催答修复精确提交 `2095621c9268854086a7577b0f6e4eb3e0a21ae0` 的 [run 42354581222](https://github.com/lsgoodlionel/star-survey/actions/runs/42354581222) 13 个 job 成功；同样尚未合并。
- Wave 1 缓存修改只有本地双库专项，尚未提交推送及托管验证。不得用上述结果替代它。
- 状态同步顺序：验证精确提交和日志 → 在所属阶段 Issue 记录结果/限制 → 更新 Project 阶段 → 同步 Wiki 摘要。保留失败历史，不把自动收录、关闭或合并规则当作业务验收。当前阶段入口见 [[Wave 进度|Wave-Status]]。

## 原有说明与 2026-11-02 历史快照

开发约定以[仓库协作规则](https://github.com/lsgoodlionel/star-survey/blob/main/AGENTS.md)和[平台技术入口](https://github.com/lsgoodlionel/star-survey/blob/main/platform/README.md)为准。常规修改先核对工作树、蓝图与现行 plan，建立失败测试，再做范围匹配的验证；数据库端到端流程按现有约定分别核对 MySQL 与 PostgreSQL。保留他人未提交工作。

## 常用入口

| 范围 | 入口 |
| --- | --- |
| 管理端 | [`platform/apps/admin-web/package.json`](https://github.com/lsgoodlionel/star-survey/blob/main/platform/apps/admin-web/package.json)：lint、typecheck、Vitest、build、production bundle 检查 |
| 平台 Java | [`run-platform-tests.sh`](https://github.com/lsgoodlionel/star-survey/blob/main/platform/deploy/test/run-platform-tests.sh)：全套测试及报告对账 |
| 网关 Python | [`platform/tools/publish-gateway/tests/`](https://github.com/lsgoodlionel/star-survey/tree/main/platform/tools/publish-gateway/tests) |
| 双库真实浏览器 | [`run-admin-web-e2e.sh`](https://github.com/lsgoodlionel/star-survey/blob/main/platform/deploy/test/run-admin-web-e2e.sh) |
| 能力与需求追溯 | [产品化工具](https://github.com/lsgoodlionel/star-survey/tree/main/platform/tools/productization)、[追溯工具](https://github.com/lsgoodlionel/star-survey/tree/main/platform/tools/traceability) |

日常先跑受影响的定向测试和邻近回归；Wave 准出、共享契约变化及合并候选再使用完整质量门。测试结论要绑定精确提交、数据库和运行环境，不能把旧 HEAD 的结果当成新 HEAD 的证据。

## GitHub Actions

- [Survey CI 编排](https://github.com/lsgoodlionel/star-survey/blob/main/.github/workflows/ci.yml)负责 PR 与主线质量检查和镜像只读验证；`Survey CI required` 汇总必需结果。文档和候选基线策略仅在明确白名单内走较轻的检查，未知变更回退完整检查。
- [质量模块](https://github.com/lsgoodlionel/star-survey/blob/main/.github/workflows/platform-quality.yml)覆盖前端、Java、网关、真实浏览器、访问策略和双库流程。
- [Release 工作流](https://github.com/lsgoodlionel/star-survey/blob/main/.github/workflows/release.yml)仅在正式触发条件下执行发布供应链与原生验收。PR 上的只读构建成功不表示已发布镜像、GitHub Release 或生产部署。

运行和故障证据请从相应提交的 [Actions 页面](https://github.com/lsgoodlionel/star-survey/actions)核对；历史摘要见[当前进度](https://github.com/lsgoodlionel/star-survey/blob/main/docs/agent/PROGRESS.md)。
