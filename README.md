# ssh.plus

`ssh.plus` 是一款基于 Qt 6 QML、C++20、`libssh`、`libghostty-vt` 与 `libsodium` 静态构建的跨平台原生 SSH 终端客户端，支持 Windows、macOS 与 Linux。

## 研发入口

当前处于工程规划阶段。下列特性是设计目标，实际交付以 [Releases](https://github.com/luodaoyi/ssh.plus/releases) 为准。

| 阶段 | 交付范围 |
| --- | --- |
| [M0 · 工具链与治理](https://github.com/luodaoyi/ssh.plus/milestone/1) | [原生依赖](https://github.com/luodaoyi/ssh.plus/issues/1)、[协作与门禁](https://github.com/luodaoyi/ssh.plus/issues/3)、客户端骨架与发布 |
| [M1 · 本地客户端](https://github.com/luodaoyi/ssh.plus/milestone/2) | 存储、终端、SSH、配置、SFTP、监控和工作台 |
| [M2 · 同步与正式发布](https://github.com/luodaoyi/ssh.plus/milestone/3) | 同步、账户、更新与官网 |
| [M3 · 运维进阶](https://github.com/luodaoyi/ssh.plus/milestone/4) / [M4 · 团队与移动端](https://github.com/luodaoyi/ssh.plus/milestone/5) | 后续规划，具体任务由各阶段 Issue 定义 |

[全部 Epic](https://github.com/luodaoyi/ssh.plus/issues?q=is%3Aissue+label%3Aepic) · [执行任务](https://github.com/luodaoyi/ssh.plus/issues?q=is%3Aissue+label%3Atask) · [Projects](https://github.com/luodaoyi/ssh.plus/projects) · [Wiki](https://github.com/luodaoyi/ssh.plus/wiki)

## 核心特性

* **原生轻量与 GPU 渲染。** 基于 `libghostty-vt` 状态机与 Qt 6 RHI 字形图集渲染，支持真彩色、分屏重排、中文输入法内联预编辑与高分屏整数物理像素对齐。
* **单连接多路复用生产力。** 一次认证同时驱动交互式终端、抗队头阻塞动态限速 SFTP 面板、受控本地编辑自动回传与探测式免 Agent 远程资源监控。
* **`~/.ssh/config` 全系统无冲突互通。** 通过隔离 `Include` 托管同步主机与原子受限权限私钥，本机外部 `ssh`、`git` 与 VS Code Remote-SSH 即刻互通且不覆盖手写配置。
* **零知识端到端加密云同步。** 客户端本地全部功能永久免登录免费；可选云同步在本地经 `Argon2id` 与绑定完整上下文 `AAD` 的 `XChaCha20-Poly1305` 加密后上传，支持 30 天历史快照回滚与设备吊销密钥轮换。

## 文档索引

* 产品与技术架构蓝图：[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)
* 本地客户端运行契约与验收场景：[docs/subsystems/local-client.md](docs/subsystems/local-client.md)
* 研发计划与进度：[GitHub Milestones](https://github.com/luodaoyi/ssh.plus/milestones) · [GitHub Issues](https://github.com/luodaoyi/ssh.plus/issues)
* Epic 依赖与验收基线：[docs/PLAN.md](docs/PLAN.md)
* AI 任务拆分、接力与复盘：[docs/AI_GOVERNANCE.md](docs/AI_GOVERNANCE.md)
* 分级验证、审查与发布证据：[docs/VALIDATION.md](docs/VALIDATION.md)
* 零知识同步协议与二进制规范：[docs/SYNC_PROTOCOL.md](docs/SYNC_PROTOCOL.md)
* 前端视觉与交互基线规范：[docs/UI_SPEC.md](docs/UI_SPEC.md)
* 子系统设计契约：[docs/subsystems/README.md](docs/subsystems/README.md)
* 编码与对抗审查标准：[docs/code-standards.md](docs/code-standards.md)
* 社区反馈与安全规范：[docs/contributors.md](docs/contributors.md)
* 漏洞私密披露策略：[SECURITY.md](SECURITY.md)
* 第三方开源组件声明：[THIRD_PARTY_NOTICES](THIRD_PARTY_NOTICES)
* 历史踩坑与免疫账本：[LESSONS.md](LESSONS.md)

## 社区反馈

本仓库仅限维护者与内部流水线创建 Pull Request。提交缺陷报告或功能建议请直接新建 GitHub Issue，详情参阅 [docs/contributors.md](docs/contributors.md)。

## 开源协议

本仓库客户端源码采用 [GPL-3.0-only](LICENSE) 协议开源。
