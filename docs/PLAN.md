# `ssh.plus` Epic 依赖与验收基线

当前计划、阶段目标与进度统一在 [GitHub Milestones](https://github.com/luodaoyi/ssh.plus/milestones) 和 [GitHub Issues](https://github.com/luodaoyi/ssh.plus/issues) 维护。下文保留 `PR-01` 至 `PR-18` 作为稳定的 Epic 编号，与实际 GitHub PR 号无关。一个 Epic 可拆成多个子 Issue 和多个 PR。清单用于生成验收条件，执行结果记录到对应 Issue 与 PR，仓库内不重复勾选进度。

任务拆分、接力和关闭条件见[AI 协作约定](AI_GOVERNANCE.md)，检查与放行规则见[验证规范](VALIDATION.md)。第 1、2 节保留立项时的估算，实际日期和范围以 Milestone 及其关联 Issue 为准。

---

## 1. 新方案工程与商业综合评估

1. **技术可行性与风险分布。** 五平台静态 Qt、RHI 渲染与输入法、会话恢复、背压、文件回传一致性和数据库迁移均需实测。本文清单与阈值是验收目标，完成状态以对应版本的测试记录为准。
2. **开发周期压缩杠杆。** 传统单人串行手写同规模跨平台 C++ 与云端系统约需 6 至 9 个月。依托 `sshplus-deps` 预编译静态包将增量编译压至 `3` 至 `5` 秒，配合多路并行编码与异构对抗审查，纯研发周期可压缩至 **8 周**达成 V1.0 商业闭环：第 1 至 2 周完成 M0 静态工具链，第 3 至 5 周完成 M1 单机全功能开源引流，第 6 至 8 周完成 M2 零知识云同步与付费上线。
3. **全面避开中国大陆发行渠道，砍掉全部备案阻塞项。** 所有商店渠道均不勾选中国大陆区：Windows 主力上架非中国大陆区 Microsoft Store，macOS 不上 Mac App Store 而走官网与 Homebrew Cask 公证分发，未来移动端仅上非国区 App Store 与 Google Play；国内用户通过跨区直购或数码荔枝等正版代理商购买 `¥66`/年激活码兑换。此举彻底砍掉了耗时 3 至 4 周的境内企业 ICP 备案、APP 备案、软著与境内微信支付宝商户开户流程，外部资质准备仅剩开通 Apple Developer ID、Microsoft Partner Center 账号与海外 Paddle 或 Creem 商户审核，1 至 2 周即可全部就绪。
4. **全年唯一刚性固定成本压降至 `$99`，`12` 名会员即盈利。** Windows 端依托非中国大陆区 Microsoft Store 提供微软官方免费重签名，免去 `$839`/年的商业云端 HSM 证书；服务端直接复用现有海外服务器一主一备运行，新增服务器与带宽成本为 `$0`。全项目全年硬性外部支出仅剩 `$99`/年 Apple Developer ID 年费，卖出 `11` 至 `12` 个年费会员即跨过盈亏平衡线。

---

## 2. 立项时的排期假设与后续演进

| 周次 | 阶段 | 并行研发主线 | 外部商务与资质并行线 | 阶段出口标志 |
| :--- | :--- | :--- | :--- | :--- |
| 第 1 至 2 周 | M0 静态底座与门禁 | `PR-01` 至 `PR-05`：五端静态库构建、前置熔断守卫、MSIX 与 `.app` 发版骨架 | 开通 Apple Developer ID、Microsoft Partner Center 账号与 Paddle 或 Creem 商户 | 五端自动产出 MSIX、公证 `.app` 与便携包 |
| 第 3 周 | M1 核心引擎波次 | `PR-06` 至 `PR-09`：领域模型、Qt RHI 终端画布、SSH 多路复用引擎、`Include` 桥接 | 跟进商店与海外支付商户审核 | 跑通真实跳板机 SSH 连接与中文终端输入 |
| 第 4 至 5 周 | M1 生产力与开源预览 | `PR-10` 至 `PR-12`：动态限速 SFTP、安全本地编辑、免 Agent 监控、主界面集成 | 提交非中国大陆区 Microsoft Store MSIX 首发审核，配置海外支付沙盒 | 发布 `v0.5.0` 免费开源版与微软商店版引流 |
| 第 6 至 7 周 | M2 零知识同步双线 | `PR-13` 至 `PR-16`：客户端 `AAD` 保险库、Go 同步后端、海外收银与渠道激活码、同步引擎 | 跑通海外生产支付联调，洽谈数码荔枝等软件渠道激活码合作 | 多设备断网冲突合并与密钥吊销轮换实测通过 |
| 第 8 周 | M2 商业发售 V1.0 | `PR-17` 至 `PR-18`：自更新器、同步与激活码界面、官网与会员中心上线 | 切换生产支付密钥，向合作渠道商交付首批激活码库存或发码 API | `ssh.plus` V1.0 正式发售 `$10` 订阅与渠道激活码 |
| 第 9 至 11 周 | M3 运维进阶 V1.x | 可视化本地、远程与 SOCKS5 端口转发及同步、`webauthn.dll` 免提权 FIDO2 直连、Zmodem | 持续运营开源社区与搜索引擎收录 | 发布 V1.2 运维增强版 |
| 第 12 至 16 周 | M4 团队与移动端 | Team Vault 团队共享密钥库与席位计费、移动端低内存兼容密钥同步客户端 | 评估苹果商店商业组件授权方案 | 开启 `$3` 至 `$5`/人/月团队版增收 |

---

## 3. Epic 依赖与人工审批范围

### 落地顺序列表

1. **M0 阶段**：`PR-01`、`PR-02`、`PR-03`、`PR-04`、`PR-05`
2. **M1 阶段**：`PR-06`、`PR-07`、`PR-08`、`PR-09`、`PR-10`、`PR-11`、`PR-12`
3. **M2 阶段**：`PR-13`、`PR-14`、`PR-15`、`PR-16`、`PR-17`、`PR-18`

### 依赖与可并行拓扑

* **可直接从各自仓库空主干独立启动的 PR**：`PR-01` 位于 `sshplus-deps` 仓，`PR-03` 位于 `ssh.plus` 仓，`PR-14` 位于 `sshplus-cloud` 仓。这三项在各自仓库内互不等待。
* **串行前置链**：`PR-02` 等待 `PR-01`；`PR-04` 等待 `PR-02` 与 `PR-03` 的门禁及预热子任务；`PR-05` 等待 `PR-04`；`PR-06` 等待 `PR-04`。
* **M1 并行开发**：`PR-06` 的领域接口验收后，`PR-07`、`PR-08`、`PR-09` 与 `PR-13` 可按子 Issue 分配独立工作树。`PR-08` 的会话接口验收后，`PR-10` 与 `PR-11` 可并行推进。共享构建文件和接口先协调写入顺序，`PR-12` 在 `PR-07` 至 `PR-11` 完成后验收工作台集成。
* **M2 收口波次**：`PR-15` 等待 `PR-14`；`PR-16` 等待 `PR-13` 与 `PR-14`；`PR-17` 等待 `PR-12`、`PR-16` 与 `PR-05`；`PR-18` 等待 `PR-15` 与 `PR-17`。
* **强制人工审批门禁集合**：`PR-03` 至 `PR-13`、`PR-15` 至 `PR-18`。`PR-06` 与 `PR-11` 都修改 `docs/subsystems/`。凡命中 [AGENTS.md](../AGENTS.md) 第 3 节受保护路径或改变用户界面交互的 PR 均须维护者审核签字后方可合入。

```mermaid
flowchart LR
    PR01["PR-01 原生加密与SSH静态库"] --> PR02["PR-02 精简静态 Qt6 QML"]
    PR03["T03-02 门禁与 T03-03 预热"] --> PR04["PR-04 主仓骨架与断网封锁"]
    PR02 --> PR04
    PR04 --> PR05["PR-05 隔离签名与双通道发版"]
    PR04 --> PR06["PR-06 核心领域模型与本地库"]

    PR06 --> PR07["PR-07 RHI终端渲染与IME"]
    PR06 --> PR08["PR-08 SSH多路复用与Agent"]
    PR06 --> PR09["PR-09 Config无冲突桥接与ACL"]
    PR06 --> PR13["PR-13 零知识加密保险库"]

    PR08 --> PR10["PR-10 动态限速SFTP与安全编辑"]
    PR08 --> PR11["PR-11 探测式免Agent资源监控"]

    PR07 --> PR12["PR-12 主工作台QML界面集成"]
    PR09 --> PR12
    PR10 --> PR12
    PR11 --> PR12

    PR14["PR-14 Go同步服务与墓碑存储"] --> PR15["PR-15 海外收银与渠道发码系统"]
    PR13 --> PR16["PR-16 客户端增量同步引擎"]
    PR14 --> PR16

    PR05 --> PR17["PR-17 自更新器与云同步界面"]
    PR12 --> PR17
    PR16 --> PR17
    PR15 --> PR18["PR-18 官网与设备管理门户"]
    PR17 --> PR18
```

---

## 4. Epic 交付与三维验收清单

### 本地客户端交付责任

以下各项与各 Epic 清单共同验收。场景与判定依据见[本地客户端运行契约](subsystems/local-client.md)，输入规则见[交互规范](UI_SPEC.md)。PR-06 先定义跨模块值类型和事件，后端任务提供可独立调用的接口，PR-12 负责绑定和联调。

| PR | 实现责任 | 必交验收证据 |
| --- | --- | --- |
| 01、02 | 依赖仓锁定工具链、库版本、构建参数与平台基线 | 发布清单、产物摘要、静态插件加载及目标机启动结果 |
| 04 | 应用生命周期、图形后端识别、诊断导出与符号关联 | 后端不可用时的错误、诊断包预览和排除项检查 |
| 06 | 领域及存储层负责工作区、代次、任务索引、偏好、迁移和本地加密备份包 | 跨版本升级、双进程竞争、WAL 备份、错误口令与中断恢复，核对原库及引用 |
| 07 | VT、输入、选择、历史、渲染快照和流控接口 | 兼容矩阵、混合宽度文本、隐藏标签恢复、跨屏 DPI、设备重建与解析积压曲线 |
| 08 | SSH 与本地 PTY 生命周期、取消、重连、通道能力及 `ssh-copy-id` 向导的后端结果 | 睡眠、网络切换、旧代次回调、跳板中断与向导取消或失败的结果 |
| 09 | 配置来源、导入、引用刷新、撤销托管与本地密钥生成后端 | 重名预览、外部并发修改、撤销差异和生成结果；保留用户原配置 |
| 10 | 共享与独立 SFTP、文件管理、目录跟随和可撤销 Shell 集成、截图、内外编辑器共用的编辑任务 | 大目录、续传校验、重复保存、断线重启、目标切换和临时文件清理 |
| 11 | 监控能力与连接代次绑定 | 拒绝额外通道后停采并显示原因；切换焦点和重连后无过期数据 |
| 12 | 工作区、历史搜索、文件面板、内置编辑视图、备份与导入、向导、快捷键和广播 | 多窗口移动、焦点输入、目标变更暂停、后台传输、错误展示及 24 小时资源趋势 |

### PR-01 构建五平台原生加密、SSH 与终端状态机静态库

* [ ] **依赖前置**：无，直接从 `sshplus-deps` 主干切出，由 Codex 执行。
* [ ] **触及文件**：`sshplus-deps` 仓内 `build.ps1`、`build.sh`、`patches/`、`.github/workflows/deps-native.yml`。
* [ ] **单一变更与可见结果**：使用 Zig `0.17.1+` 与各平台原生工具链静态编译 `zlib`、`zstd`、`OpenSSL 3 libcrypto`、`libsodium`、含提交 `ee5627aaf6` 的 `libssh` 与 `libghostty-vt`，产出五平台 `.tgz` 归档与 `SHA256SUMS`。
* [ ] **Unit 验证**：各平台运行最小 C++20 链接探针，调用 `ghostty_terminal_new`、`ssh_new` 与 `crypto_aead_xchacha20poly1305_ietf_encrypt` 编译链接退出码为 `0`。
* [ ] **Live 验证**：在 Windows `/MT`、macOS ARM64 与 Ubuntu 22.04 Runner 上执行探针二进制，确认 `dumpbin /dependents`、`otool -L` 与 `ldd` 输出中不存在任何外部第三方动态库依赖。
* [ ] **Perf 验证**：指标为 `libghostty-vt` 加 `libssh` 加 `libcrypto` 静态链接裁剪后的最小探针体积；探针命令记录文件字节数；基线为空 C++ `/MT` 程序体积 `~150 KiB`；失败红线为单探针超过 `10 MiB`。

### PR-02 构建五平台精简静态 Qt 6 QML 依赖包

* [ ] **依赖前置**：`PR-01`，由 Codex 执行。
* [ ] **触及文件**：`sshplus-deps` 仓内 `qt-build.ps1`、`qt-build.sh`、`.github/workflows/release.yml`。
* [ ] **单一变更与可见结果**：基于 `PR-01` 的 `zlib` 与 `libcrypto` 静态编译 `qtbase`、`qtshadertools`、仅保留 `Basic` 风格的 `qtdeclarative` 与 `qtsvg`，启用 `ccache` 缓存并发布完整 `sshplus-deps` Release 包。
* [ ] **Unit 验证**：运行 `qmake -query` 与 `cmake --find-package` 校验 `Qt6::Quick`、`Qt6::QuickControls2`、`Qt6::Svg` 与 `Qt6::Sql` 静态目标齐全，离线 `qsb` 着色器烘焙工具可执行。
* [ ] **Live 验证**：编译最小静态 `QtQuick.Controls.Basic` 窗口程序并在 `QT_QPA_PLATFORM=offscreen` 下渲染一张含 SVG 图标的 PNG 截图，校验像素非全黑且无缺插件告警。
* [ ] **Perf 验证**：指标为命中 `ccache` 后的依赖重编耗时与最小 QML 静态程序体积；探针记录 CI 步耗时与剥离符号后产物大小；首次冷编译基线约 `45 min`；失败红线为缓存命中重编超过 `12 min` 或最小 QML LTO 产物超过 `45 MiB`。

### PR-03 GitHub 协作、前置门禁与预热环境

按以下顺序建立子 Issue，分别交付及验收。原有门禁与环境预热对应第 2、3 项。PR-04 依赖这两项，后续治理自动化可在具备实际运行样本后独立推进。

| 子任务 | 验收条件 |
| --- | --- |
| T03-01 Issue 与 PR 模板 | 从 Milestone 到 Epic、子 Issue、PR 可双向追溯，重复事件不会重复认领。 |
| T03-02 前置门禁 | 命中保护范围的候选在放行前无编译测试执行，人工合入与执行审批分别可查。 |
| T03-03 工作区预热 | `setup`、`resume` 可复用同一依赖，独立构建目录与机器资源互斥可验证。 |
| T03-04 分级验证 | `verify` 与 Actions Checks 记录受测 SHA、分片及产物，取消或缺失分片无法判绿。 |
| T03-05 合并协调与主干健康 | 基准变化触发集成复核，失败可定位负责人，重复失败关联同一问题。 |
| T03-06 每日复盘与周报 | 按提交区间去重补跑，报告可追溯到原始事件，规则晋升产生待审 PR。 |

* [ ] **依赖前置**：无，直接从 `ssh.plus` 主干切出，由 Codex 执行，属 `hold:human-signoff` 人工审批门禁项。
* [ ] **触及文件**：按子任务划分 `.github/ISSUE_TEMPLATE/`、`.github/pull_request_template.md`、`.github/workflows/`、`.github/scripts/check-protected-paths.mjs`、`.agents/setup`、`.agents/resume` 与 `.agents/verify`。
* [ ] **单一变更与可见结果**：建立先于编译测试运行的受保护路径拦截守卫，落地幂等拉取 `sshplus-deps` 的 `.agents/setup` 脚本。
* [ ] **Unit 验证**：构造覆盖 [AGENTS.md](../AGENTS.md) 第 3 节全部受保护路径与常规路径的 20 组模拟 `git diff` 输入，断言受保护路径 100% 返回拦截状态码且常规路径放行。
* [ ] **Live 验证**：在预热后的开发环境中连续两次运行 `.agents/setup`，确认第二次幂等跳过已下载组件且退出码为 `0`。
* [ ] **Perf 验证**：指标为热缓存状态下 `.agents/setup` 幂等检查耗时；`date` 计时探针实测；首次冷下载基线记录在案；失败红线为二次幂等运行超过 `5 s`。

### PR-04 初始化客户端 CMake 骨架、MSIX 与 `.app` 封装及全局 QML 断网封锁

* [ ] **依赖前置**：`PR-02`、`T03-02`、`T03-03`，由 Codex 负责 C++/CMake，视觉模型负责初始 `Main.qml`，属人工审批门禁项。
* [ ] **触及文件**：`CMakeLists.txt`、`cmake/`、`src/main.cpp`、`src/app.manifest`、`msix/AppxManifest.xml.in`、`macos/Info.plist.in`、`src/ui/Main.qml`、`tests/test_qml_netblock.cpp`、`.github/workflows/test.yml`、`.github/workflows/ui-preview.yml`。
* [ ] **单一变更与可见结果**：打通五平台 `qt_add_executable` 与 LTO 链接，Windows 嵌入 `activeCodePage=UTF-8` Manifest 并支持生成声明 `runFullTrust` 的 MSIX 包及 `SSHPLUS_STORE_BUILD` 编译开关，macOS 生成 `.app` Bundle，`QQmlEngine` 注入拒绝一切请求的 `QQmlNetworkAccessManagerFactory`，CI 自动生成亮暗色离屏截图。
* [ ] **Unit 验证**：运行 `test_qml_netblock` 在 QML 内发起 `XMLHttpRequest` 与远程 `Image` 加载，断言 100% 被 C++ 封锁器同步拒绝且发出零字节外发流量。
* [ ] **Live 验证**：在中文目录路径下启动编译产出的可执行文件渲染主窗口，且 `ui-preview.yml` 成功输出 `100%`、`125%`、`150%` 缩放比下的亮暗色 PNG 图像。
* [ ] **Perf 验证**：指标为冷启动首帧渲染耗时与空载常驻内存 RSS；在主干首版记录基线；失败红线为冷启动首帧超过 `250 ms`、空载常驻内存超过 `65 MiB` 或单文件体积超过 `65 MiB`。

### PR-05 打通 `sshplus-releases` 隔离公证、MSIX 打包提交与双通道发布流水线

* [ ] **依赖前置**：`PR-04`，由 Codex 执行，属人工审批门禁项。
* [ ] **触及文件**：`ssh.plus` 仓内 `.github/workflows/release.yml`、`.github/workflows/channels.yml`；`sshplus-releases` 仓内完整公证、MSIX 构建提交与双语日志脚本。
* [ ] **单一变更与可见结果**：实现 Tag 触发跨仓 `repository_dispatch`、Windows `MakeAppx.exe` 构建非中国大陆区 Microsoft Store MSIX 提交包、macOS `xcrun notarytool` 公证与 `stapler staple` 装订、便携版 `Ed25519` 清单签名、脱敏变更日志生成及 `daily.json` 与 `stable.json` 更新。
* [ ] **Unit 验证**：使用测试密钥对跑通清单签名与验签测试，注入篡改哈希或越权 Issue 标题样本断言验签失败且日志生成器剥离不可信原始指令。
* [ ] **Live 验证**：在测试 Tag 上跑通完整跨仓分发闭环，macOS 产物经 `spctl -a -vvv -t install` 与 `xcrun stapler validate` 校验通过。
* [ ] **Perf 验证**：指标为跨仓 dispatch 到 Release 资产全部就绪的端到端流水线时长；记录首轮基线；失败红线为在 `sshplus-deps` 缓存就绪下总发版耗时超过 `20 min`。

### PR-06 定义核心领域强类型模型与本地 SQLite 存储层

* [ ] **依赖前置**：`PR-04`，由 Codex 执行，属人工审批门禁项。
* [ ] **触及文件**：`src/domain/`、`src/storage/`、`tests/test_storage.cpp`、`docs/subsystems/storage.md`。
* [ ] **单一变更与可见结果**：建立主机、密钥元数据、命令片段、分组与同步游标的不可变值类型及状态机，封装开启 WAL 与外键约束的本地 SQLite 仓储层，确保读取损坏文件时严格返回 `unknown` 错误而不覆盖原库。
* [ ] **Unit 验证**：覆盖正常增删改查、事务回滚以及向数据库文件注入随机损坏字节后的打开行为，断言损坏时原文件自动备份且零数据截断。
* [ ] **Live 验证**：写入 `1,000` 台模拟主机与 `50` 条片段后重启进程读取，数据与排序索引完全一致，支持快速搜索面板的模糊查询。
* [ ] **Perf 验证**：指标为 `1,000` 台主机下的内存模糊检索延迟；以 `std::chrono` 连续测量 `100` 次取 P99；失败红线为单次检索 P99 超过 `2 ms`。

### PR-07 实现 `libghostty-vt` 状态桥接与 Qt RHI 终端渲染控件

* [ ] **依赖前置**：`PR-06`，由 Codex 执行，属人工审批与交互审查门禁项。
* [ ] **触及文件**：`src/terminal/`、`src/shaders/`、`tests/test_terminal_vt.cpp`、`docs/subsystems/terminal.md`。
* [ ] **单一变更与可见结果**：封装 `libghostty-vt` 脏行迭代、回滚重排、真彩色与 Mode 2026 防闪同步渲染，实现 `TerminalQuickItem` RHI 字形图集绘制、`effectiveDevicePixelRatio()` 整数物理像素对齐、中文拼音内联预编辑与 `ImCursorRectangle` 跟随、`localhost:PORT` 与路径行号点击命中识别、图片剪贴板粘贴分流信号、零远端依赖的纯客户端轻量 `OSC 7501` 状态解析及纯文本清洗、`OSC 7` 主机名匹配过滤及 `OSC 52` 禁读只写控制。
* [ ] **Unit 验证**：向终端写入恶意 `OSC 52;c;?` 查询序列断言输出流零响应字节；写入异机主机名的 `OSC 7` 断言目录变更信号不触发；写入 `OSC 7501` `working`、`blocked`、`done` 与 `failed` 序列断言状态信号与纯文本清洗正确；缩放列宽验证折行重排正确。
* [ ] **Live 验证**：在 Windows `150%` 缩放与 macOS Retina 下启动真实交互窗口，运行 `vim`、`tmux`、`btop` 并用系统中文输入法连续输入中文词组，核验框线闭合无断裂且候选词框紧贴光标。
* [ ] **Perf 验证**：指标为持续灌入 `100 MiB` `seq` 彩色文本流时的吞吐率与帧时间；测量 `PR-04` 空窗口帧时间基线后运行基准探针；失败红线为吞吐低于 `80 MiB/s` 或渲染线程帧时间 P95 超过 `16.6 ms`。

### PR-08 实现单会话串行 SSH 多路复用引擎、跳板链与跨平台 Agent 桥接

* [ ] **依赖前置**：`PR-06`，由 Codex 执行，属 `hold:human-signoff` 人工审批门禁项。
* [ ] **触及文件**：`src/ssh/`、`src/pty/`、`tests/test_ssh_session.cpp`、`docs/subsystems/ssh-session.md`。
* [ ] **单一变更与可见结果**：实现每 `ssh_session` 独立工作线程事件循环、多级 `ProxyJump` 认证回调、逐跳异步挂起 `known_hosts` TOFU 与变更拦截、点击端口触发的临时 `direct-tcpip` 本地转发生命周期管理、Windows 命名管道 Agent 超时保护、Pageant `WM_COPYDATA` 桥接、`MaxSessions 1` 自动降级及本地 `ConPTY` 与 `forkpty` 会话。
* [ ] **Unit 验证**：针对本地容器化测试 `sshd` 跑通密钥认证、两级 `ProxyJump`、主机公钥变更强拦截及 `MaxSessions 1` 下拒绝第 2 通道而保持第 1 通道不断连测试。
* [ ] **Live 验证**：在 Windows 真机分别通过系统 `ssh-agent` 服务、Pageant 兼容客户端连接远端测试机，并打开本地 PowerShell `ConPTY` 标签页交互执行命令。
* [ ] **Perf 验证**：指标为局域网或本机回环 `sshd` 建连首提示符耗时及单会话空闲内存开销；以系统原生 `ssh` 命令耗时为对照基线；失败红线为建连附加开销超过原生 `ssh` `80 ms` 以上或每新增空闲会话内存增长超过 `4 MiB`。

### PR-09 实现 `~/.ssh/config` 无冲突互通桥接与原子私钥权限落盘

* [ ] **依赖前置**：`PR-06`，由 Codex 执行，属 `hold:human-signoff` 人工审批门禁项。
* [ ] **触及文件**：`src/config/`、`tests/test_ssh_config_interop.cpp`、`docs/subsystems/ssh-config-interop.md`。
* [ ] **单一变更与可见结果**：实现非破坏性 `~/.ssh/config` 解析器，支持 Windows 通配符展开、UTF-8 BOM 识别及双 `ssh.exe` `HOME` 分裂检测；生成跳过主文件显式同名 `Host` 的托管文件并注入带引号的 `Include "~/.ssh/ssh.plus/config"`；实现 Windows `CreateFileW` 受保护 DACL 与 Unix `0600` 原子私钥写入。
* [ ] **Unit 验证**：复现主文件含同名 `Host`、末尾 `Match` 块、前置 `Host *` 默认块、含空格中文路径与首字节 UTF-8 BOM 五大场景，调用系统真实 `ssh -F ... -G` 断言用户显式配置零被覆盖且新托管主机参数准确生效；调用 `ssh-keygen -y -f` 断言落盘私钥返回退出码 `0`、注入 `BUILTIN\Users:(R)` 对照组返回退出码 `255`。
* [ ] **Live 验证**：在客户端新增一台托管主机并导出密钥后，直接在外部 PowerShell 与 VS Code Remote-SSH 中按别名无密码连接成功。
* [ ] **Perf 验证**：指标为解析含 `500` 个 `Host` 块配置文件并生成托管文件的总耗时；计时探针连续跑 `50` 次；失败红线为单次解析生成耗时超过 `15 ms`。

### PR-10 实现抗阻塞动态限速 SFTP 引擎与安全本地编辑自动回传

* [ ] **依赖前置**：`PR-08`，由 Codex 执行，属 `hold:human-signoff` 人工审批门禁项。
* [ ] **触及文件**：`src/sftp/`、`tests/test_sftp_pacing_and_edit.cpp`、`docs/subsystems/sftp-sync-edit.md`。
* [ ] **单一变更与可见结果**：默认复用 `ssh_session`，支持显式选择独立 SFTP。共享模式在按键活跃 `300 ms` 内按 `32 KiB` 至 `64 KiB` 在途预算调度后续写入。截图确认目标后上传 PNG 并回填原会话。编辑器支持路径行号跳转、父目录监听、空文件确认、远端版本核对和断线恢复，保留符号链接与权限位。
* [ ] **Unit 验证**：模拟双击 `.js`、`.bat`、`.hta` 与含 `..\` 路径穿越的远端文件，断言零系统默认关联调用且路径穿越被拦截；模拟 Vim 原子重命名保存与记事本截断慢写竞态，断言连续 `5` 次保存均准确监听且 `0` 字节瞬态绝不触发上传。
* [ ] **Live 验证**：在限速 `10 Mbps` 上行链路上全速上传 `200 MB` 大文件的同时，在同一连接的终端 `vim` 中连续打字编辑，并在本地编辑器修改远端软链接指向的配置文件保存验证远端软链接与 `0600` 权限保持不变。
* [ ] **Perf 验证**：同链路无传输时测回显基线。`10 Mbps` 满载上传时分开记录空闲超过 `300 ms` 后首键、连续输入的回显增量 P95 与 P99，任一组 P99 超过 `80 ms` 或空闲局域网吞吐低于 `35 MiB/s` 记为失败。共享和独立模式分别报告，补测低带宽、高 RTT、丢包、双向与多文件并发，记录按键时已排队字节数。

### PR-11 实现探测式免 Agent 远程资源监控采集器

* [ ] **依赖前置**：`PR-08`，由 Codex 执行，属人工审批门禁项。
* [ ] **触及文件**：`src/monitor/`、`tests/test_monitor_parser.cpp`、`docs/subsystems/monitor.md`。
* [ ] **单一变更与可见结果**：实现连接后一次性远端系统能力探测，在兼容的 Linux、macOS 与 FreeBSD 主机上静默采集 CPU、内存、Swap、磁盘与实时网速，遇到网络交换机、Windows OpenSSH、无 `/proc` 容器或堡垒机菜单立即停用轮询。
* [ ] **Unit 验证**：喂入 Ubuntu、CentOS、macOS、FreeBSD、BusyBox、Cisco IOS 报错及华为 VRP 提示符样本，断言兼容系统解析误差小于 `0.1%` 且非兼容设备在首轮探测后发出 `0` 次后续轮询指令。
* [ ] **Live 验证**：真实连接一台 Linux 云主机持续观察 5 分钟 CPU、内存与网卡上下行速率跳动，同时在服务端审计日志确认无异常告警刷屏。
* [ ] **Perf 验证**：指标为单次采集指令在远端产生的 CPU 占用与网络往返字节数；实测单帧载荷大小；失败红线为单次采样传输超过 `4 KiB` 或占远端单核 CPU 超过 `0.5%`。

### PR-12 集成 M1 主工作台 QML 界面与多窗口广播交互

* [ ] **依赖前置**：`PR-07`、`PR-08`、`PR-09`、`PR-10`、`PR-11`，**严禁交由 Codex，全部由前端视觉模型实现**，属交互审查门禁项。
* [ ] **触及文件**：`src/ui/`、`tests/tst_workbench_ui.qml`。
* [ ] **单一变更与可见结果**：完成侧边会话分组树、快速跳转面板、多标签拖拽与任意行列分屏、`OSC 7501` 标签页与侧边栏任务状态灯、联动 SFTP 面板与传输进度抽屉、底部紧凑资源仪表栏、可视化密钥生成与 `ssh-copy-id` 向导、快捷命令片段栏及多终端同步广播输入开关。
* [ ] **Unit 验证**：运行 Qt `QuickTest` 驱动侧边栏、搜索过滤、分屏切分关闭与广播目标变更。按平台验证搜索和粘贴快捷键，确认终端焦点下 `Ctrl+K` 和 `Ctrl+V` 透传。
* [ ] **Live 验证**：通过 `ui-preview.yml` 产出亮色与暗色主题在 `100%`、`150%`、`200%` 缩放下的完整工作台截图，实机开启 4 分屏同步向 4 个终端广播执行命令并拖拽上传下载文件。
* [ ] **Perf 验证**：指标为开启 8 个活跃标签页加侧边 SFTP 树与底部监控栏时的 UI 帧率及总内存占用；对比 `PR-04` 空窗口基线；失败红线为面板动画低于 `55 fps` 或 8 会话总内存超过 `150 MiB`。

### PR-13 实现绑定 `AAD` 的客户端零知识加密保险库与生物识别门控

* [ ] **依赖前置**：`PR-06`，由 Codex 执行，属 `hold:human-signoff` 人工审批门禁项。
* [ ] **触及文件**：`src/crypto/`、`tests/test_crypto_vault.cpp`、`docs/subsystems/crypto-vault.md`。
* [ ] **单一变更与可见结果**：基于 `libsodium` 实现带最低安全下限校验的版本化 `Argon2id`，默认内存控制在 `32 MiB` 至 `48 MiB` 以适配未来移动端，支持离线恢复码生成、绑定 `{user_id, uuid, item_type, revision, key_epoch, deleted}` 至 `AAD` 的 `XChaCha20-Poly1305` 加解密、设备吊销触发的 `key_epoch` 密钥轮换、普通系统凭据库存储及高敏私钥按次 Windows Hello 与 Touch ID 门控。
* [ ] **Unit 验证**：注入跨 `uuid` 密文调包、旧 `revision` 密文回放、篡改 `deleted` 位及服务端弱化 `Argon2id` 参数四类攻击向量，断言 100% 抛出认证或参数拒绝异常；验证 `key_epoch` 轮换后旧 `VaultKey` 无法解密新密文。
* [ ] **Live 验证**：在 Windows 与 macOS 真机完成首次主密码初始化、恢复码恢复演练、普通免输重开解锁以及勾选高敏私钥连接时强制弹出系统生物识别验证。
* [ ] **Perf 验证**：指标为主密码 `Argon2id` 派生耗时与峰值内存增量，以及批量解密 `200` 条主机记录耗时；实测记录内存峰值；失败红线为派生内存增量超过 `48 MiB` 以守住未来 iOS `50 MB` 红线、单次主密码派生超过 `600 ms` 或解密 `200` 条记录超过 `10 ms`。

### PR-14 构建 `sshplus-cloud` Go 同步核心服务与永久墓碑存储

* [ ] **依赖前置**：无，直接从私有仓 `sshplus-cloud` 主干切出，由 Codex 执行。
* [ ] **触及文件**：`sshplus-cloud` 仓内 `cmd/server/`、`internal/auth/`、`internal/vault/`、`internal/ws/`、`migrations/`。
* [ ] **单一变更与可见结果**：实现邮箱验证码与 GitHub、Google OAuth 登录鉴权，基于 PostgreSQL 实现条目级 `revision` 乐观锁增删改查、30 天历史密文归档定时清理、永久保留 `32` 字节轻量删除墓碑、设备列表会话吊销及 WebSocket 多端增量变更推送。
* [ ] **Unit 验证**：跑通 `go test -race ./...`，覆盖并发 `PUT` 同一 `uuid` 触发 `409 Conflict`、30 天历史过期回收后删除墓碑依然保留、吊销设备令牌后 REST 与 WebSocket 立即断开测试。
* [ ] **Live 验证**：启动本地 Docker PostgreSQL 与 Go 服务实例，模拟 3 台客户端并发连接 WebSocket 推送变更并验证亚秒级收到通知。
* [ ] **Perf 验证**：指标为单机 `2C4G` 限制下维持 `10,000` 条空闲 WebSocket 连接的内存占用与单核 `PUT` 乐观锁吞吐；压测脚本实测；失败红线为万条连接服务进程 RSS 超过 `600 MiB` 或写入 P99 延迟超过 `25 ms`。

### PR-15 接入海外收银网关、欺诈自动秒退与渠道商激活码系统

* [ ] **依赖前置**：`PR-14`，由 Codex 执行，属人工审批门禁项。
* [ ] **触及文件**：`sshplus-cloud` 仓内 `internal/billing/`、`internal/redeem/`。
* [ ] **单一变更与可见结果**：实现可插拔海外支付网关，接入税前 `$10` Paddle、Creem 或 Stripe 结账与幂等 Webhook、早期欺诈告警自动全额秒退止损逻辑，以及支持批次管理、对账作废与外部渠道商 Webhook 自动发码的激活码系统，供数码荔枝等合作代理商销售人民币激活码；会员到期仅停止新增写入而保留全部只读拉取权限。
* [ ] **Unit 验证**：重放相同支付 Webhook 事件验证时长不会双倍累加；验证同批次激活码并发抢兑仅 1 次成功且支持渠道退单联动吊销未用或违规卡密；模拟收到高危欺诈预警事件验证自动触发退款接口；模拟会员过期验证读取接口返回 `200` 而新增同步写入返回会员到期状态码。
* [ ] **Live 验证**：在海外支付平台沙盒环境走通一笔美元加税订单，并调用渠道商发码 API 签发一枚 1 年期激活码在客户端兑换成功。
* [ ] **Perf 验证**：指标为支付 Webhook 验签入账接口 P99 响应时间；压测 `100` 并发回调；失败红线为 P99 超过 `100 ms`。

### PR-16 实现客户端增量同步引擎、冲突副本保护与墓碑对齐

* [ ] **依赖前置**：`PR-13`、`PR-14`，由 Codex 执行，属 `hold:human-signoff` 人工审批门禁项。
* [ ] **触及文件**：`src/sync/`、`tests/test_cloud_sync.cpp`、`docs/subsystems/cloud-sync.md`。
* [ ] **单一变更与可见结果**：实现客户端 SQLite 与 `sshplus-cloud` 的双向增量同步状态机、WebSocket 断线指数退避重连、全局签名清单计数校验、`409 Conflict` 自动保留冲突副本、超 30 天离线重连时的永久墓碑对齐清理以杜绝已删泄露私钥复活，以及触发 `key_epoch` 轮换的远程踢设备流程。
* [ ] **Unit 验证**：复现 A 机删除私钥 40 天后离线 B 机重连场景，断言 B 机本地对应私钥与 `~/.ssh/ssh.plus/keys/` 落盘文件被精准清除且绝不反向重传；复现双机离线改同一主机后联网产生冲突副本且零字段丢失。
* [ ] **Live 验证**：在两台真实机器上同时登录同一账号，A 机新增主机与密钥，验证 B 机在 `1` 秒内无感同步落盘并可直接由外部 `ssh` 命令连接。
* [ ] **Perf 验证**：指标为双端在线时单条配置修改的跨端同步到达延迟，以及首次拉取 `200` 条加密记录全量同步耗时；实测端到端时间戳差值；失败红线为局域网或同区云端增量推送延迟超过 `500 ms` 或 `200` 条全量同步解密入库超过 `1.5 s`。

### PR-17 实现双通道安全自更新器与云同步会员 QML 界面

* [ ] **依赖前置**：`PR-05`、`PR-12`、`PR-16`，`src/update/` 由 Codex 执行，`src/ui/sync/` **由前端视觉模型执行**，属 `hold:human-signoff` 人工审批门禁项。
* [ ] **触及文件**：`src/update/`、`src/ui/sync/`、`tests/test_updater.cpp`、`docs/subsystems/updater.md`。
* [ ] **单一变更与可见结果**：为非商店便携版与 macOS 版实现订阅 `Daily` 与 `Stable` 清单并严格校验内置 `Ed25519` 签名与 `SHA256` 的原子自更新器，Microsoft Store MSIX 编译版通过 `SSHPLUS_STORE_BUILD` 宏自动禁用自更新并交由系统商店升级；完成登录引导、主密码与离线恢复码打印卡片、同步状态指示器、30 天历史版本对比一键回滚抽屉、在线设备管理吊销与激活码兑换界面。
* [ ] **Unit 验证**：使用篡改了 1 字节的安装包、错误公钥签名的清单及降级版本号测试自更新器，断言 100% 拒绝替换并清理临时下载包。
* [ ] **Live 验证**：从旧版本客户端检测到测试 `Daily` 新版，完成后台下载、验签、重启原子更新；在界面中将误改的主机配置一键回滚至历史快照版本。
* [ ] **Perf 验证**：指标为启动后台静默检查更新对主界面首帧及 CPU 的影响；对比 `PR-12` 启动基线；失败红线为拉长首帧时间超过 `5 ms`。

### PR-18 上线 `ssh.plus` 官网、下载路由与账户管理门户

* [ ] **依赖前置**：`PR-15`、`PR-17`，后端接口由 Codex 执行，前端页面由视觉模型执行，属人工审批门禁项。
* [ ] **触及文件**：`sshplus-cloud` 仓内 `web/`、`internal/portal/`、部署编排配置。
* [ ] **单一变更与可见结果**：上线 `ssh.plus` 双语产品落地页、自动识别操作系统的安装包高速下载路由、Web 端账号订阅管理、账单发票下载、兑换码入口及紧急远程吊销会话页面。
* [ ] **Unit 验证**：校验各系统 User-Agent 下载跳转链接与 `SHA256` 展示值同 `sshplus-releases` 最新 `Stable` 资产一致，CSP 与安全响应头齐全。
* [ ] **Live 验证**：在真实生产域名下走通新用户访问官网、下载安装客户端、开启云同步、完成付费订阅、多端同步密钥与开具账单全链路。
* [ ] **Perf 验证**：指标为官网首页首屏加载 LCP 与全球节点静态响应延迟；浏览器实测；失败红线为首屏 LCP 超过 `1.2 s`。

---

## 5. 当前仍未实证的外部假设

以下事项无法在本地代码库内通过脚本提前证伪，必须在对应周次通过真实外部环境核销：

1. **Microsoft Store `runFullTrust` 桌面桥接首次审核反馈。** 非中国大陆区提交 `runFullTrust` 权限的 MSIX 包需通过微软人工认证审核，通常耗时 1 至 3 个工作日，需在 `PR-05` 首次提审时验证真实耗时并确认 `C:\Users\<user>\.ssh` 非虚拟化直写行为符合预期。
2. **海外 MoR 支付平台商户审核与软件分销渠道签约。** Paddle 或 Creem 对开发者工具类 SaaS 的商户 KYB 审核通常需 3 至 7 个工作日，与数码荔枝等代理商的选品测试及结算分润签约可在 M1 开源预览版发布后同步推进。
3. **便携版无商业证书单文件 `.exe` 的 Defender 表现。** 官网与 GitHub 提供的极客免安装单文件 `.exe` 在未额外购买商业 OV 证书期间，需明确引导普通 Windows 用户优先点击 Microsoft Store 获取微软官方签名版以避免 SmartScreen 拦截。
