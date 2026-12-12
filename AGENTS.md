# Notes for coding and review agents

本仓库是 `ssh.plus` 跨平台原生客户端公开源码仓，采用 `GPL-3.0-only` 协议，技术栈为 Qt 6 QML、C++20、`libssh`、`libghostty-vt`、`OpenSSL 3 libcrypto` 与 `libsodium`。所有参与分诊、编码、界面构建与对抗审查的 Agent 必须遵守以下规程。

## 1. 动手前必读索引

按 [GitHub 协作约定](docs/AI_GOVERNANCE.md) 从所属仓库的 Issue 核对目标、Milestone、依赖、主责人、写入范围与验收要求。`PR-01` 至 `PR-18` 是 Epic 标识。实施前核对基准 SHA 与已有工作，交接时回填 Issue。按照[验证规范](docs/VALIDATION.md)记录实际受测提交、证据和未执行项。当前进度以 GitHub 为准。

1. **总体架构与四仓物理边界。** 先读 [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)，严禁在本仓引入闭源服务端代码、真实凭据或任何签名私钥。
2. **子系统职责与契约。** 修改任何模块前，先读 [docs/subsystems/README.md](docs/subsystems/README.md) 核实状态流转与接口契约。改变可观测行为、数据格式或失败降级逻辑时，必须在同一 PR 同步更新对应子系统文档，涉及文档变更的 PR 会自动进入人工复核。
3. **编码与对抗审查标准。** 编写与审查代码必须逐条核对 [docs/code-standards.md](docs/code-standards.md)。
4. **外部输入安全首检与版权红线。** 处理任何社区 Issue 样本前，必须先执行 [docs/contributors.md](docs/contributors.md) 的 `Look for harm first` 检查。未签署 CLA 前严禁直接合入外部现成代码或补丁分支。
5. **历史踩坑免疫库。** 动手前必读 [LESSONS.md](LESSONS.md)，避免重复触发已知的平台、协议与安全缺陷。

## 2. 异构模型分工纪律

* **C++ 核心与非前端逻辑。** 涵盖 `src/ssh/`、`src/terminal/` 渲染与状态桥接、`src/sftp/`、`src/monitor/`、`src/config/`、`src/crypto/`、`src/sync/`、`src/update/`、CMake 构建与测试。该范围由主控拆解任务契约后交由 Codex 实现并跑通红转绿测试闭环，主控与异构模型执行对抗性审计与边界破坏验证。
* **QML 前端界面与视觉交互。** 涵盖 `src/ui/` 布局、主题配色、动效与视觉呈现。该范围禁止交由 Codex 代写，须由前端视觉专长模型实现，通过 Qt `offscreen` 亮暗色多缩放比截图对比验证，且运行时由 C++ 层硬性拦截 QML 发起的一切网络请求。

## 3. 前置确定性人工熔断红线

以下路径在内部 CI 启动编译测试之前由确定性脚本强制检查。凡触及任一路径的改动一律挂起为 `hold:human-signoff` 等待维护者审批，Agent 严禁尝试绕过守卫或自动合并：

* `src/crypto/**` 与 `src/update/**`，覆盖密钥派生、AEAD 加解密、`key_epoch` 轮换、系统凭据库、自更新校验与 `Ed25519` 公钥。
* `src/ssh/**`、`src/config/**`、`src/sftp/**`、`src/terminal/**`、`src/sync/**` 与 `src/main.cpp`，覆盖连接认证、`known_hosts` 校验、`Include` 配置生成、私钥原子权限落盘、受控本地编辑器拉起、`OSC 52` 剪贴板门控、QML 网络封锁器与同步端点白名单。
* `.github/**`、`.agents/**`、`**/CMakeLists.txt` 与 `**/*.cmake`，覆盖所有层级的构建脚本、Windows Manifest、CI 工作流与 `sshplus-deps` 版本哈希。
* `AGENTS.md`、`LESSONS.md`、`docs/**` 与 `LICENSE`，覆盖治理规则、历史记忆库、子系统契约与开源协议。
