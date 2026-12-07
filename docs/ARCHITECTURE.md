# `ssh.plus` 产品与技术架构蓝图

> [!IMPORTANT]
> `ssh.plus` 是基于 Qt 6 QML、C++20 与 Qt RHI 静态构建的跨平台原生 SSH 终端。客户端以 `GPL-3.0-only` 协议完全开源且本地功能永久免费，提供联动 SFTP、受控本地编辑自动回传与免 Agent 资源监控。闭源服务端提供零知识端到端加密云同步，官方全球统一定价为税前 `$10`/年，国内用户可通过跨区直购或数码荔枝等合作渠道以约 `¥66`/年购买激活码。

---

## 1. 市场定位与单位经济模型

| 维度 | Termius | MobaXterm | FinalShell | WindTerm | `ssh.plus` |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 技术底座 | Electron | Delphi 与 Cygwin | Java | Qt Widgets C++ | Qt 6 QML、C++20 RHI 与静态编译 |
| 目标桌面端 | Win、macOS、Linux | 仅 Windows | Win、macOS、Linux | Win、macOS、Linux | Win、macOS、Linux，预留移动端 |
| 客户端开源 | 闭源 | 闭源 | 闭源 | 闭源 | 100% 开源，`GPL-3.0-only` |
| `~/.ssh/config` 互通 | 封闭私有库 | 不支持同步互通 | 封闭私有库 | 封闭配置 | `Include` 无冲突托管，CLI 与 VS Code 即刻互通 |
| 云同步定价 | `$120`/年 | 无原生云同步，买断 `$69` | 闭源云同步 | 无云同步 | 税前 `$10`/年或 `¥66`/年，零知识 E2EE |

### 成本、税务与风控测算

* **单用户云端资源消耗。** 200 台主机配置、20 把密钥、命令片段、永久删除墓碑与 30 天历史密文快照压缩后体积低于 `500 KB`，月均增量同步流量低于 `5 MB`。
* **服务器成本归零。** 直接复用现有海外不限流量服务器，一台跑同步服务，另一台做备份，服务器与带宽新增成本为 `$0`。
* **真实支付净得率。** 官方收银仅对接海外单一合规网关，彻底避开中国大陆境内 ICP 备案、APP 备案与境内商户准入。海外采用税前 `$10`/年结账自动加收地区增值税模式；若错误采用含税一口价，扣除 `20%` 欧盟 VAT 与平台提现费后实得会跌至 `$7.33`。税前 `$10` 模式下，Paddle 扣除 `5% + $0.50`、Creem 扣除 `3.9% + $0.40` 与提现费、Stripe 扣除国际卡与换汇费后，单笔净得约 `$8.59` 至 `$9.04`。中国大陆用户可直接跨区结账，或通过数码荔枝等正版软件代理商购买 `¥66`/年的官方激活码，按渠道分润结算。Lemon Squeezy 已于 2026 年 11 月停止新商户注册并将于 2027 年 3 月底关停，严禁接入。
* **拒付止损与 `12` 人极低回本线。** Stripe、Creem 与 Paddle 单笔争议拒付罚金高达 `$21.00` 至 `$30.59`，每发生 1 笔败诉拒付会吞掉 `2.3` 至 `3.3` 个年费会员净收入，服务端必须配置高危风险订单自动秒退止损。分发与基础设施层面，Windows 主力走非中国大陆区 Microsoft Store 免费自动签名，服务器与带宽直接复用自有存量双节点，全项目全年唯一硬性外部固定支出仅为 Apple Developer ID 年费 `$99`/年，仅需 **`11` 至 `12` 名付费会员**即可实现全盘现金流回本盈利。

---

## 2. 四仓库物理隔离工程布局

> [!CAUTION]
> 为同时满足客户端开源、服务端闭源以及自治编码 Agent 零签名密钥接触三大安全底线，项目采用四仓库物理隔离架构。

1. **`sshplus-deps` 公开静态依赖构建仓。** 构建脚本采用 MIT 协议，通过 GitHub Actions 与 `ccache` 预编译 `win64`、`win64-arm64`、`osx-arm64`、`linux-x64` 与 `linux-arm64` 五个目标平台的纯静态依赖包：
   * `zlib` 与 `zstd`。
   * `OpenSSL 3` 与 `libsodium`。`libssh` 在所有平台均依赖 `libcrypto` 执行 SSH 握手与密钥解密，因此五个平台全部静态编译 `libcrypto`；`libssl` 仅在 Linux 编译，Windows 与 macOS 的 `QtNetwork` 启用原生 Schannel 与 SecureTransport 以直接信任系统根证书。`libsodium` 提供客户端 `Argon2id` 与 `XChaCha20-Poly1305` 原语。
   * `libssh`。锁定包含提交 `ee5627aaf6` 及之后的源码版本以原生支持 Windows `\\.\pipe\openssh-ssh-agent` 命名管道与 1Password Agent，开启 SFTP、`ProxyJump`、ECDSA 与 Ed25519 支持。
   * `libghostty-vt`。强制使用 Zig `0.17.1` 及以上版本从源码执行 `-Demit-lib-vt -Doptimize=ReleaseFast -Dstrip=true` 构建。Windows 目标必须指定 `x86_64-windows-msvc` 与 `aarch64-windows-msvc`，且 ARM64 Runner 须预装 VS ARM64 工具链与 ARM64 UCRT，严禁使用官方 MinGW `-windows-gnu` 预编译包。
   * 精简静态版 Qt 6。包含开启 Network 与 SQLite 的 `qtbase`、按平台传入 `NOHLSL` 或 `NOMSL` 离线烘焙 `.qsb` 的 `qtshadertools`、关闭 `Material`、`Universal`、`Imagine` 与 `Fusion` 冗余风格的 `qtdeclarative`，以及显式静态导入 `QSvgPlugin` 与 `QSvgIconPlugin` 的 `qtsvg`。
2. **`ssh.plus` 当前公开客户端主仓。** 采用 `GPL-3.0-only` 协议，开启 `collaborators_only` 限制，仅接收外部 Issue 而不开放外部直接创建 PR，仓库内不存放任何代码签名凭据或部署密钥。CI 拉取 `sshplus-deps` 静态包后在 1 至 2 分钟内完成构建，开启 LTO 裁剪后的真实可执行程序体积约为 `35 MiB` 至 `65 MiB`。所有应用商店发行渠道一律排除中国大陆区：
   * Windows 端嵌入开启 `activeCodePage=UTF-8` 的应用程序 Manifest，主力通过非中国大陆区 Microsoft Store 发布声明 `runFullTrust` 桌面桥接能力的 MSIX 包，享受微软官方免费数字签名并彻底免除 SmartScreen 拦截，商店构建开启 `SSHPLUS_STORE_BUILD` 宏关闭内置自更新器交由微软商店托管升级；同时在 GitHub 与官网保留免安装便携单文件 `.exe` 供极客用户使用。
   * macOS 端不上架 Mac App Store，既避开苹果商店 App Sandbox 对读写 `~/.ssh` 与启动本地 Shell 的限制，也免除商店分成；直接通过官网与 Homebrew Cask 分发由 Apple Developer ID 签名、公证并执行 `xcrun stapler staple` 装订票据的 `.app` 应用包，适配 macOS 15 Sequoia Gatekeeper。
   * Linux 端分发便携单文件二进制与包管理器源。
   * 外部代码补丁未签署赋予重授权权利的 CLA 前一律不直接合并，由内部 Agent 根据 Issue 根因独立编写实现，确保创始团队完整持有客户端代码著作权；未来拓展 iOS App Store 非中国大陆区与 Google Play 时，无需办理国内 APP 备案，仅需针对 iOS 评估商业 Qt 许可或原生 SwiftUI 壳层以规避苹果商店 DRM 条款冲突。
3. **`sshplus-releases` 独立受控签名发版仓。** 隔离保管 Apple Developer ID 公证凭据、Microsoft Partner Center MSIX 提交凭据与客户端便携版自更新 `Ed25519` 私钥，后期若增配独立 Windows 云端 HSM 签名亦在此仓隔离调用。该仓接收 `ssh.plus` 的 `repository_dispatch` 触发后拉取指定 Commit 构建：`Daily` 通道每日定时汇总生成便携包与 macOS 公证包，`Stable` 通道同步推送 Microsoft Store MSIX 审核更新；发版流水线仅使用脱敏后的内部变更摘要调用大模型生成中英双语更新日志并同步回主仓。
4. **`sshplus-cloud` 私有闭源服务端仓。** 包含 Go 单二进制同步服务、REST 与 WebSocket 接口、海外支付回调、风险订单秒退、渠道商批量激活码系统及官网账户中心。服务直接部署在现有海外服务器上，另一台现有服务器负责备份，严禁将任何内部服务器别名或地址写入公开仓库。

---

## 3. 客户端核心技术架构

```mermaid
flowchart TD
    subgraph UI["Qt 6 QML 界面层, 禁用全部 QML 网络访问"]
        Sidebar["会话树 / Ctrl+K 搜索 / 标签分组"]
        SplitTabs["多标签与分屏容器"]
        SFTPView["联动 SFTP 文件树与传输队列"]
        MonitorBar["底部实时资源监控栏"]
        KeyVaultUI["密钥管理 / ssh-copy-id / 同步设置"]
    end

    subgraph CoreCPP["C++20 核心业务与渲染桥接层"]
        TermItem["TerminalQuickItem, Qt RHI 物理像素对齐渲染与 IME"]
        SessionMgr["SshSessionManager, 单会话线程串行调度与动态限速"]
        FileSyncEdit["TempFileWatcher, 隔离父目录监听与指定编辑器启动"]
        ConfigSync["SshConfigInterop, 无冲突 Include 生成与原子 ACL"]
        CryptoVault["ZeroKnowledgeVault, AEAD+AAD 与 key_epoch 凭据库"]
        SyncClient["CloudSyncEngine, SQLite 本地库与永久墓碑增量同步"]
    end

    subgraph NativeDeps["sshplus-deps 预编译静态底座"]
        GhosttyVT["libghostty-vt, Zig 0.17+ MSVC 静态库与 OSC 校验"]
        LibSSH["libssh + libcrypto, 多通道复用与命名管道及 Pageant"]
        LocalPTY["本地伪终端, Windows ConPTY 与 Unix forkpty"]
    end

    SplitTabs --> TermItem
    TermItem <--> GhosttyVT
    GhosttyVT <--> SessionMgr
    SFTPView <--> SessionMgr
    MonitorBar <--> SessionMgr
    FileSyncEdit <--> SessionMgr
    SessionMgr <--> LibSSH
    SessionMgr <--> LocalPTY
    KeyVaultUI <--> CryptoVault
    CryptoVault <--> ConfigSync
    CryptoVault <--> SyncClient
```

### 3.1 单条 SSH 连接多路复用、动态流量整形与异构降级

连接远程主机时，`libssh` 注册 `SSH_OPTIONS_PROXYJUMP_CB_LIST_APPEND` 处理多级跳板认证，并对每一跳及目标机执行异步挂起的 `known_hosts` 指纹校验且兼容 `HashKnownHosts`。认证通过后，单个 `ssh_session` 绑定唯一工作线程按优先级调度逻辑通道：

* **Channel 1 交互式终端 PTY，拥有最高调度优先级。** 字节流送入 `libghostty-vt`，由 `TerminalQuickItem` 基于 Qt RHI 字形图集渲染。控件启用 `ItemAcceptsInputMethod` 实现中文输入法双宽预编辑串内联绘制与 `Qt::ImCursorRectangle` 候选框跟随，并按 `effectiveDevicePixelRatio()` 将字符单元对齐至整数物理像素，消除 Windows `125%` 与 `150%` 缩放下的文字发虚与框线断裂。`OSC 52` 默认仅允许远端写入剪贴板并彻底禁用读取查询 `?`，防止恶意服务器日志窃取本机剪贴板口令。同时支持截图 `Ctrl+V` 直贴、终端高亮点击与轻量任务状态感知：粘贴检测到本机剪贴板为图片时自动编码为 PNG 并经既有 SFTP 通道写入远端 `/tmp/sshplus-paste-<随机串>.png` 且设 `0600` 权限后将路径以括号粘贴输入终端；按住 `Ctrl/Cmd` 点击终端输出的 `localhost:PORT` 地址时，直接在当前已认证 `ssh_session` 上动态建立临时 `direct-tcpip` 本地端口转发并唤起本机浏览器，标签关闭自动回收端口；按住 `Ctrl/Cmd` 点击终端输出的远端文件路径或行号时，直接定位左侧 SFTP 或通过用户显式绑定的文本编辑器打开并跳转行号，严禁调用系统默认文件关联；纯客户端轻量解析 `OSC 7501` 程序状态协议，零远端服务端依赖，将远端工具或 Claude Code、Codex、Pi 等 Agent 上报的 `working`、`blocked`、`done` 与 `failed` 状态映射为标签页与侧边栏状态灯及可选桌面提醒，所有状态文本均做纯文本清洗防富文本或控制符注入。
* **Channel 2 联动 SFTP 与受控本地编辑。**
  * **抗队头阻塞动态限速。** 当检测到 Channel 1 在最近 `300 ms` 内有键盘输入时，发送调度器将 SFTP 在途未确认字节上限压低至 `32 KiB` 至 `64 KiB`，消除单 TCP 缓冲区排队造成的秒级打字卡顿；终端空闲后自动放开至 `2 MiB` 窗口跑满带宽，并对密钥认证主机提供可选独立 SFTP 连接开关。
  * **安全目录跟随。** 捕获 `OSC 7` 时强制比对上报主机名与当前会话目标主机一致，忽略在终端内再次执行 `ssh` 或 `docker exec` 进入内层容器后发出的异机路径，防止误改外层宿主机同名文件；针对默认不发 `OSC 7` 的原生 Ubuntu、Debian 与 RHEL 主机，提供一键注入 Shell 提示符钩子或按需 SFTP 工作目录同步。
  * **双击本地编辑防代码执行与防毁盘机制。** 严禁调用 `QDesktopServices::openUrl` 或系统默认文件关联打开远端文件，防止 `.js`、`.bat`、`.hta` 与 `.lnk` 在本机直接执行代码，仅允许调用用户显式绑定的代码编辑器程序或内置编辑器。文件下载至权限收紧的随机隔离目录并校验无路径穿越；通过监听父目录兼容 Vim 与 JetBrains 的原子重命名保存，经 `150 ms` 防抖、文件句柄释放确认、非零长度校验及远端 `mtime` 冲突比对后，以保留远端符号链接目标与原始权限位的模式安全写回，空文件写回必须经用户二次确认。若用户在终端内执行了 `sudo` 而 SFTP 通道无写权限，界面明确提示权限受限而不静默丢弃修改。
* **Channel 3 免 Agent 资源监控与安全降级。** 始终优先保障 Channel 1 建立；若目标机设置 `MaxSessions 1` 拒绝额外通道，静默关闭 SFTP 面板与监控栏而不中断终端。首次开启监控前先执行一次性系统环境探测，仅对确认存在 `/proc` 或标准 BSD 工具链的主机按 2 至 3 秒间隔采集指标；识别到华为或思科等网络交换机、Windows OpenSSH Server、精简容器或 JumpServer 与 Teleport 堡垒机菜单时立即停用轮询，杜绝触发企业 AAA 审计告警风暴。

### 3.2 `~/.ssh/config` 无冲突互通与原子权限机制

1. **防覆盖托管生成。** OpenSSH 采用首次匹配生效规则，单纯把 `Include` 放在首行会覆盖用户手写配置，放在末行又会被前置 `Host *` 锁死默认参数或被 `Match` 段吞没。客户端先非破坏性解析用户主 `~/.ssh/config` 并在 Windows 上自行展开 `Include` 通配符，提取用户已显式定义的 `Host` 名称集合；生成 `~/.ssh/ssh.plus/config` 时自动跳过与主文件显式同名的 `Host` 并向用户展示冲突标识，同时在正确识别并处理首字节 UTF-8 BOM 后，于主文件首行注入带双引号的 `Include "~/.ssh/ssh.plus/config"`。该方案既保证同步主机优先于用户末尾的 `Host *` 默认块，又绝不覆盖用户在主文件中手写的任何具体主机配置。
2. **Windows 双目录检测与编码兼容。** 客户端以 `SHGetKnownFolderPath` 读取 `FOLDERID_Profile` 作为标准 `.ssh` 根路径以对齐系统 `ssh.exe` 与 VS Code Remote-SSH；若检测到系统设置了指向不同路径的 `HOME` 环境变量，主动提示用户是否同步链接至 Git for Windows 使用的目录。
3. **原子受限权限落盘。** 私钥落盘在 Unix 系统使用 `open` 带 `O_CREAT | O_EXCL` 与 `0600` 模式写入临时文件后原子 `rename`；在 Windows 系统使用 `CreateFileW` 直接传入含 `PROTECTED_DACL_SECURITY_INFORMATION` 的 `SECURITY_ATTRIBUTES`，仅授予当前登录用户、`NT AUTHORITY\SYSTEM` 与 `BUILTIN\Administrators` 权限，剔除 `Users`、`Authenticated Users` 与 `ALL APPLICATION PACKAGES`，写入临时文件后调用 `MoveFileExW` 原子替换。CI 统一使用 `ssh-keygen -y -f` 实测校验密钥加载权限。
4. **高敏密钥强认证隔离。** 界面向用户明确说明，开启 `Include` 互通会在本地磁盘明文写出别名、IP、端口与用户名等路由元数据。对于勾选 `不落盘至 ~/.ssh` 的生产高敏私钥，客户端不使用无感自动解锁的普通 DPAPI 存储，而是要求每次会话连接时通过 Windows Hello、macOS Touch ID 或独立口令现场解密后注入 `libssh` 内存，并在用毕后立即调用 `sodium_memzero` 清零，防御同登录会话下的普通进程窃密。

---

## 4. 零知识端到端加密与防回滚同步协议

```mermaid
sequenceDiagram
    participant User as 用户与生物识别凭据库
    participant Client as ssh.plus 开源客户端
    participant Server as sshplus-cloud 闭源服务端

    Note over User,Client: 1. 版本化密钥派生与 key_epoch 封装
    Client->>Server: 邮箱验证码 / GitHub / Google OAuth 登录获取会话令牌
    User->>Client: 首次设置同步主密码
    Client->>Client: 校验 KDF 参数下限 -> Argon2id 派生 MasterKey
    Client->>Client: 生成随机 256-bit VaultKey, key_epoch=1 与离线恢复码 Recovery Kit
    Client->>Client: 绑定 user_id + key_epoch + kdf_params 至 AAD, XChaCha20-Poly1305 封装 VaultKey
    Client->>User: 普通模式存入系统凭据库, 高敏密钥启用生物识别门控
    Client->>Server: 上传 kdf_params + Salt + EncryptedVaultKey

    Note over Client,Server: 2. 绑定 AAD 的条目级乐观锁与永久墓碑同步
    Client->>Client: 构造 AAD = user_id, uuid, item_type, revision, key_epoch, deleted
    Client->>Client: XChaCha20-Poly1305 加密生成 CipherBlob 并更新签名清单计数
    Client->>Server: PUT /v1/vault/items/{uuid}, 携带 base_revision, key_epoch 与 CipherBlob
    alt base_revision 匹配当前版本
        Server->>Server: 旧密文移入 30 天历史快照表, 删除操作永久保留 32B 墓碑记录
        Server-->>Client: WebSocket 通知在线设备拉取增量变更与最新清单摘要
    else 多端离线并发修改同一条目
        Server-->>Client: 返回 409 Conflict 与云端最新 CipherBlob
        Client->>Client: 严格校验云端密文 AAD 通过后, 将本地修改另存为冲突副本再同步
    end
```

### 加密与同步协议不变量

1. **AEAD 上下文强绑定。** 所有密文块均将 `{user_id, uuid, item_type, revision, key_epoch, deleted}` 写入 `XChaCha20-Poly1305` 的 `AAD`，配合 `VaultKey` 认证的全局版本清单摘要，阻断受控服务端重放旧版密文、跨 `uuid` 调包密文或静默隐瞒删除事件。
2. **跨端兼容 KDF 参数信封。** 密钥信封显式记录版本化 `{alg, mem_kib, iterations, parallelism}`，客户端硬编码安全最低阈值防止服务端下发弱参数降级攻击，同时将默认 `Argon2id` 内存上限控制在 `32 MiB` 至 `48 MiB` 并提高迭代轮数，确保未来 M4 阶段 iOS 扩展进程在 `50 MB` 系统内存红线下不会因解锁触发 `EXC_RESOURCE` 崩溃。
3. **设备撤销触发密钥轮换。** 当用户在设备管理中远程踢出失窃设备时，客户端自动递增 `key_epoch`、生成全新 `VaultKey` 并重加密当前活跃条目，使失窃设备缓存的旧 `VaultKey` 无法解密此后新增或轮换的任何密钥。
4. **永久轻量墓碑防复活。** 30 天定期清理仅回收历史密文载荷，已删除条目的 `32` 字节轻量墓碑持久保留；离线超过 30 天的旧设备重连时必须先对齐墓碑集合，严禁将已删除的泄露私钥当作本地新条目重新上传。

---

## 5. 免费版与付费会员商业边界

* **永久免费版，免注册、免登录且无数量限制：**
  * 无限量 SSH 会话、分屏标签、本地 Shell、`ProxyJump` 跳板连接与自定义 Pageant 及 Agent 认证。
  * 联动 SFTP 文件管理、受控本地编辑自动回传、免 Agent 远程资源监控。
  * 命令片段管理、多窗口广播同步输入、本地加密备份包导出与导入。
* **Pro 同步会员，海外税前 `$10`/年，国内 `¥66`/年：**
  * 全平台多设备实时零知识 E2EE 云同步，覆盖主机配置、密钥对、口令、命令片段与分组标签。
  * 30 天云端加密历史快照回滚。
  * 在线设备会话管理与触发 `key_epoch` 轮换的远程设备吊销。
  * 会员到期后绝不弹窗干扰、绝不锁死本地已同步数据，仅暂停云端增量同步。
* **支付、渠道发码与风控体系：**
  * 官方直营仅接入 Paddle、Creem 或 Stripe 海外收银，采用税前 `$10`/年加收地区税，启用早期欺诈预警自动秒退，支持全球及跨区用户直接付款。
  * 内置标准化兑换码与渠道商发码 API 系统，支持批量导出卡密或对接数码荔枝等国内正版软件分销商在线自动发码，国内用户无需折腾外币卡即可按约 `¥66`/年购买激活码兑换会员时长，按 1 年或 3 年叠加。

---

## 6. AI 全自动仓库治理闭环

依托挂载 `magpie` 池化多模型配额的独立常驻治理节点、仓库内置契约文档与前置确定性安全门禁，建立安全可控的无人值守修复流水线：

```mermaid
flowchart TD
    Trigger["外部 GitHub Issue / 主干测试失败立案"] --> Triage["1. 只读分诊洗毒 Agent, 隔离不可信输入"]
    Triage -->|"去重 / 追问日志 / 剥离原始外部指令"| Spec["纯净结构化任务单"]
    Spec --> Sandbox["2. 预热沙盒 Worktree, .agents/setup 秒级增量构建"]

    subgraph Builder["异构分工实现, 接入 magpie 订阅池容灾"]
        CodexWorker["C++ 核心 / SSH / 同步 / 构建 -> Codex"]
        UIWorker["QML 界面布局与样式 -> 前端视觉模型 + Qt Offscreen 截图"]
    end

    Sandbox --> Builder
    Builder -->|"红转绿测试 + 更新子系统文档"| BotPR["内部 Bot 提交 PR"]
    BotPR --> HardGate{"3. 前置确定性路径与符号守卫, 先于构建执行"}

    HardGate -->|"命中加密/更新/权限/配置/构建/治理文档等受保护路径"| HumanHold["挂起 hold:human-signoff 等待维护者审批"]
    HardGate -->|"纯常规路径"| CI["4. 全平台编译 + QuickTest + ui-preview.yml 视觉对比"]
    HumanHold -->|"维护者审查放行"| CI

    CI --> AdvReview["5. 异构跨厂商模型对抗审查, 核对 code-standards.md"]
    AdvReview -->|"发现漏改或竞态"| Builder
    AdvReview -->|"零阻塞通过且未触碰熔断线"| AutoMerge["自动合并入 main"]

    AutoMerge -->|"每日汇总或稳定版打 Tag"| ReleaseRepo["6. sshplus-releases 云 HSM 签名 + 脱敏双语日志"]
    ReleaseRepo --> Channels["更新 Daily 通道, 验证稳定后晋升 Stable 通道"]
```

### 6.1 仓库治理五大基础设施

1. **[AGENTS.md](../AGENTS.md)**。定义仓库边界、异构模型职责分工与前置物理熔断红线。
2. **[docs/subsystems/README.md](subsystems/README.md)**。维护八大子系统的职责与状态契约，行为变更必须同 PR 更新文档。
3. **[docs/code-standards.md](code-standards.md)**。规定编码与对抗审查硬标准，包含 QML 零网络隔离、AEAD `AAD` 绑定、原子权限创建与红转绿测试验证。
4. **[docs/contributors.md](contributors.md)**。执行 `collaborators_only` 准入、`Look for harm first` 首检与无 CLA 不直接合入外部代码的版权保护规则。
5. **[LESSONS.md](../LESSONS.md)**。沉淀历史事故根因与结构化拦截规则，该文件自身受人工熔断守卫保护以防持久记忆投毒。

### 6.2 前置确定性物理熔断清单

独立守卫脚本在运行任何编译测试 CI 之前检查 `git diff --name-only`，命中以下任一路径立即拦截自动执行与自动合并，强制转人工审批：

* `src/crypto/**` 与 `src/update/**`，覆盖加密原语、密钥轮换、自更新校验与 `Ed25519` 公钥。
* `src/ssh/**`、`src/config/**`、`src/sftp/**`、`src/terminal/**`、`src/sync/**` 与 `src/main.cpp`，覆盖主机指纹校验、`Include` 与配置生成、私钥权限、本地编辑器进程拉起、`OSC 52` 剪贴板策略、`QQmlNetworkAccessManagerFactory` 封锁器与网络端点白名单。
* `.github/**`、`.agents/**`、`**/CMakeLists.txt` 与 `**/*.cmake`，覆盖所有层级的构建脚本、工作流与 `sshplus-deps` 哈希锁定。
* `AGENTS.md`、`LESSONS.md`、`docs/**` 与 `LICENSE`，防止篡改 Agent 行为准则、审查标准与开源协议。

---

## 7. 分阶段演进路线图

| 阶段 | 目标里程碑 | 核心交付物 |
| :--- | :--- | :--- |
| M0 静态底座与自治基建 | 跑通五平台静态工具链与前置门禁 | 建好 `sshplus-deps`，包含 Zig `0.17.1+` MSVC 静态 `libghostty-vt`、`libssh` 命名管道版、`libcrypto`、`libsodium` 与精简静态 Qt 6 QML；落地前置熔断守卫、`ui-preview.yml`、Windows UTF-8 Manifest、macOS `.app` 公证打包与 `sshplus-releases` 双通道签名骨架。 |
| M1 单机生产力闭环 | 替代日常本地 SSH 与 SFTP 工具 | 完成会话树、`~/.ssh/config` 无冲突 `Include` 互通、含中文 IME 与物理像素对齐的分屏终端、`known_hosts` 校验、抗阻塞动态限速 SFTP、安全本地编辑回传、能力探测免 Agent 监控、Pageant 桥接、命令片段与广播输入。正式开源引流。 |
| M2 商业化闭环 V1.0 | 上线售卖 `$10` 订阅与渠道激活码 | 完成绑定 `AAD` 的零知识加密库、高敏密钥生物识别门控、`key_epoch` 轮换与永久墓碑同步；上线私有仓 `sshplus-cloud`、海外支付网关、欺诈秒退风控与数码荔枝等渠道商兑换码系统。 |
| M3 运维高阶能力 V1.x | 补齐企业与跳板机刚需 | 落地 Local、Remote 与 Dynamic SOCKS5 可视化 SSH 端口转发及同步、基于系统 `webauthn.dll` 的非管理员 YubiKey FIDO2 硬件密钥直连，以及 `rz` 与 `sz` Zmodem 传输。 |
| M4 团队与移动端 V2.0+ | 提升客单价与全场景覆盖 | 推出按席位 `$3` 至 `$5`/人/月计费的 Team Vault 团队共享密钥库，落地兼容低内存阈值的移动端密钥同步与应急终端。 |
