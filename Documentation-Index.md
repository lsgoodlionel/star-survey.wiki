# 文档索引

本 Wiki 是导航层。更新需求、状态或运行流程时，应先修改仓库中的权威文件并通过相应校验，再更新 Wiki 摘要。

## 产品与验收

- [产品蓝图](https://github.com/lsgoodlionel/star-survey/blob/main/platform/docs/productization/product-blueprint.md)：目标信息架构、用户流与系统边界。
- [前后端需求与验收断言](https://github.com/lsgoodlionel/star-survey/blob/main/platform/docs/productization/frontend-backend-requirements.md)：角色、正常/失败流及需求编号。
- [Wave 0–6 发布路线图](https://github.com/lsgoodlionel/star-survey/blob/main/platform/docs/productization/release-roadmap.md)：依赖、准入、准出和延期项。
- [机器能力映射](https://github.com/lsgoodlionel/star-survey/blob/main/platform/docs/productization/capability-map.md)：由 [`capabilities.json`](https://github.com/lsgoodlionel/star-survey/blob/main/platform/docs/productization/capabilities.json)生成的当前状态和证据。
- [需求追溯](https://github.com/lsgoodlionel/star-survey/tree/main/platform/docs/traceability)：需求、实现与测试的定位。

## 开发与架构

- [仓库 README](https://github.com/lsgoodlionel/star-survey/blob/main/README.md)：项目入口与本地演示。
- [平台技术入口](https://github.com/lsgoodlionel/star-survey/blob/main/platform/README.md)：组件、测试入口和技术边界。
- [ADR](https://github.com/lsgoodlionel/star-survey/tree/main/platform/docs/adr)：跨组件契约与设计决定。
- [实施计划目录](https://github.com/lsgoodlionel/star-survey/tree/main/docs/superpowers/plans)：已批准任务顺序与各 Wave 切片。
- [当前进度](https://github.com/lsgoodlionel/star-survey/blob/main/docs/agent/PROGRESS.md)：按提交记录的验收、阻断与历史断点。

## 交付与运维

- [单机生产运行手册](https://github.com/lsgoodlionel/star-survey/blob/main/platform/deploy/production/README.md)：安装、探针、备份恢复、升级和发行校验。
- [CI 编排](https://github.com/lsgoodlionel/star-survey/blob/main/.github/workflows/ci.yml)与 [Release 流水线](https://github.com/lsgoodlionel/star-survey/blob/main/.github/workflows/release.yml)：当前自动验证和发布入口。
- [GitHub Actions](https://github.com/lsgoodlionel/star-survey/actions)与 [Releases](https://github.com/lsgoodlionel/star-survey/releases)：按精确提交或版本核对实际结果。

如某页与能力映射或真实 CI 冲突，以可追溯的仓库状态和相应运行证据为准。
