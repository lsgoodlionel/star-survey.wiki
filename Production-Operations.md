# 部署、升级与备份恢复

## 2026-11-07 候选与生产边界更新

此前“完整四平台生命周期尚无通过证据”的描述已经过期。rc19 `v0.3.19-rc.1` 绑定主线 `46766fd4326c370e0a5eeaa8de50235b5abb4a16`；[run 41942118701](https://github.com/lsgoodlionel/star-survey/actions/runs/41942118701) 已成功，Ubuntu 22.04/24.04 × amd64/arm64 四个平台的候选安装、真实升级、恢复与卸载，以及聚合门禁和候选签名/独立验证通过。详见 [#33](https://github.com/lsgoodlionel/star-survey/issues/33)。

`promotable=true` 只表示技术候选门禁，发布 job 为 skipped，不是正式 Release 或生产授权。正式作者全业务旅程、公开 TLS、最终追溯与生产准出仍分别核验，[#34](https://github.com/lsgoodlionel/star-survey/issues/34) 保持开放。[PR #90](https://github.com/lsgoodlionel/star-survey/pull/90) 的预览/中继与受控恢复仍在未合并开发轨道，不能沿用 rc19 生命周期成功宣称新代码已经候选验收。11 月 7 日 Wave 3/4 分支测试也不能替代这些门禁。

下方保留早期操作导航与基线快照，不据此改写历史失败。

## 原有说明与 2026-11-02 历史快照

**权威操作手册：** [Survey 单机生产部署](https://github.com/lsgoodlionel/star-survey/blob/main/platform/deploy/production/README.md)。本页只提供入口与验收边界；不要从 Wiki 摘要直接执行生产变更。

生产目标为 Ubuntu 22.04/24.04 × AMD64/ARM64 的单机 Docker Compose 部署。安装使用同一 Release 的 manifest、校验过的 bundle 和固定 digest 镜像；公开入口仅由 Caddy 提供 80/443。凭据由安装过程写入受限文件，不写进仓库、Wiki、CI 日志或 Release 资产。

| 阶段 | 手册入口 | 必要判断 |
| --- | --- | --- |
| 前置检查与安装 | [前提、生命周期](https://github.com/lsgoodlionel/star-survey/blob/main/platform/deploy/production/README.md#生命周期) | DNS/TLS、架构、磁盘、时间、镜像与 manifest 身份一致；服务健康 |
| 最小业务探针与诊断 | [Doctor](https://github.com/lsgoodlionel/star-survey/blob/main/platform/deploy/production/README.md#doctor) | `setup-probe` 后核对端口、容器、迁移、卷、备份与真实业务旅程 |
| 备份与恢复 | [备份与恢复](https://github.com/lsgoodlionel/star-survey/blob/main/platform/deploy/production/README.md#备份与恢复) | 升级前备份；校验加密载荷、兼容性和隔离恢复；备份密钥异地保管 |
| 升级、回滚与卸载 | [生命周期](https://github.com/lsgoodlionel/star-survey/blob/main/platform/deploy/production/README.md#生命周期) | 依 release manifest 的兼容范围处理；卸载默认保留数据 |
| 候选与稳定版发布 | [GitHub Release 发布](https://github.com/lsgoodlionel/star-survey/blob/main/platform/deploy/production/README.md#github-release-发布) | 四平台原生安装、升级、恢复、卸载及签名、SBOM、证明全部通过后才可判定准出 |

截至 `main` [360d9c86ea](https://github.com/lsgoodlionel/star-survey/commit/360d9c86ea26c7c6244c85afc99c9c04801f9437)，完整四平台原生生命周期和正式稳定版准出**尚无通过证据**。本地 Docker、PR CI、镜像只读构建及单项原生诊断均不能单独证明生产可用。当前发布事实请查[Release 页面](https://github.com/lsgoodlionel/star-survey/releases)及对应 [Actions](https://github.com/lsgoodlionel/star-survey/actions)，不要根据 Wiki 固定快照推断最新发行状态。
