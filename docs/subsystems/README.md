# Subsystem design references

本目录记录 `ssh.plus` 各核心子系统的职责边界、状态机契约、源码真相源与验证命令。修改任一模块前必须先阅读对应子系统文档。

## 子系统清单

跨模块行为见[本地客户端运行契约与验收场景](local-client.md)，包括工作区与连接生命周期、线程归属、背压、终端兼容、编辑恢复、存储迁移与诊断。下表列出各模块的局部职责。

| 子系统 | 规划路径 | 核心职责与安全契约 |
| :--- | :--- | :--- |
| SSH 会话与多路复用池 | `src/ssh/` | 基于链接 `libcrypto` 的 `libssh` 管理连接、多级 `ProxyJump` 认证回调、逐跳异步 `known_hosts` 指纹校验、Windows 命名管道 Agent 与 Pageant `WM_COPYDATA` 桥接、单会话专属工作线程调度、点击端口动态拉起临时 `direct-tcpip` 本地转发、`MaxSessions 1` 降级及本地 `ConPTY` 与 `forkpty` 抽象。 |
| 终端仿真与 GPU 渲染 | `src/terminal/` | 封装 Zig `0.17.1+` 静态编译的 `libghostty-vt` C ABI；基于 Qt 6 RHI `QQuickItem` 实现整数物理像素对齐渲染、中文输入法内联预编辑与光标跟随；支持本地回环端口与文件路径行号点击识别、图片剪贴板粘贴分流至 SFTP 及零远端服务端依赖的纯客户端轻量 `OSC 7501` 状态解析与纯文本消息清洗；强制校验 `OSC 7` 主机名一致，限制 `OSC 52` 为只写并硬性禁用剪贴板读取。 |
| 联动 SFTP 与受控编辑回传 | `src/sftp/` | 远程文件浏览、感知终端按键的动态限速传输队列，在活跃打字期限制在途 `32 KiB` 至 `64 KiB`；支持将本机图片剪贴板上传至远端 `/tmp/sshplus-paste-*.png` 且设 `0600` 权限并返回路径；双击或终端点击路径行号仅拉起用户显式指定的文本编辑器并跳转行号而严禁调系统默认关联，监听隔离父目录处理原子重命名保存，拦截 `0` 字节截断竞态、校验远端 `mtime` 冲突并保留远端符号链接与权限位。 |
| 免 Agent 远程资源监控 | `src/monitor/` | 开启前先探测远端内核与工具链能力，仅在兼容的 Linux、macOS 与 BSD 主机采集 CPU、内存、磁盘与网速；遇到网络交换机、Windows SSH 服务端、受限容器或堡垒机菜单时自动停用轮询，防止刷爆审计告警。 |
| `~/.ssh/config` 无冲突桥接 | `src/config/` | 非破坏性解析用户主 `~/.ssh/config`，含 Windows 通配符展开与 UTF-8 BOM 处理，跳过与主文件显式 `Host` 重名的同步项并在首行注入带引号的 `Include "~/.ssh/ssh.plus/config"`；检测 Windows `HOME` 与 `FOLDERID_Profile` 分裂；使用 `CreateFileW` 受保护 DACL 或 Unix `0600` 原子落盘私钥。 |
| 零知识加密保险库 | `src/crypto/` | 基于 `libsodium` 实现版本化参数 `Argon2id`，兼顾移动端 `50 MB` 内存上限与防降级下限；实现绑定完整上下文 `AAD` 的 `XChaCha20-Poly1305` 加解密、支持设备吊销轮换的 `key_epoch` 机制，以及高敏密钥按次生物识别或口令门控解锁。 |
| 增量云同步与永久墓碑 | `src/sync/` | 本地 SQLite 存储、条目级 `revision` 乐观锁增量同步、全局签名清单摘要校验、永久保留 `32` 字节删除墓碑防超期离线设备复活泄露密钥、`409 Conflict` 自动另存冲突副本，以及 `QQmlNetworkAccessManagerFactory` 全局 QML 断网封锁。 |
| 双通道签名自更新 | `src/update/` | 订阅每日定时汇总云 HSM 签名的 `Daily` 通道与 `Stable` 通道清单，严格校验内置 `Ed25519` 公钥签名与 `SHA256` 摘要后执行原子更新，macOS 端校验完整 `.app` Bundle 签名。 |

## 文档同步维护契约

1. 当 PR 改变了职责边界、跨模块函数签名、状态机转移、加密与同步包格式或异常降级行为时，必须在同一 PR 同步更新对应子系统文档，触及 `docs/**` 的 PR 将由前置守卫自动转为维护者人工确认。
2. 不改变外部可观测契约的纯内部重构无需修改文档，但须在 PR 正文中指明契约未变及回归验证命令。
3. 每个涉及行为变更的 PR 描述必须按子系统写清触发条件、修改前行为、修改后行为与实测验证输出。
