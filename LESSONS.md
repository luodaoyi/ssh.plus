# LESSONS.md 历史踩坑与自我免疫账本

本文件记录架构验证与线上运行中暴露的真实缺陷、根因与结构化拦截规则。所有编码与审查 Agent 动手前必读；对本文件的任何修改均受前置物理守卫保护，必须经维护者人工审批以防持久规则投毒。

---

## Seed-001 `sme_deps_qt` 缺 QML 模块，且 `libssh` 在全平台均强制依赖静态 `libcrypto`

* **症状。** 直接复用 `spatial-model-editor/sme_deps_qt` 无法使用 Qt Quick 与 QML；而误以为在 Windows 与 macOS 启用系统原生 TLS 就能彻底省掉编译 OpenSSL，会导致 `libssh` 在配置阶段直接报错退出。
* **根因。** `sme_deps_qt` 仅构建了关闭 OpenSSL 与 SQL 的 `qtbase`。同时系统原生 Schannel 与 SecureTransport 仅供 `QtNetwork` 发起 HTTPS 请求使用，上游 `libssh` 的 `CMakeLists.txt` 在所有操作系统上都必须链接 OpenSSL `libcrypto` 或 MbedTLS 才能执行 SSH 协议加解密。
* **拦截规则。** `sshplus-deps` 在全部五个平台统一静态编译 OpenSSL 3 的 `libcrypto`、`libsodium`、锁定提交 `ee5627aaf6` 及之后以包含 Windows 命名管道 Agent 支持的 `libssh`、`qtbase`、`qtshadertools`、仅保留 `Basic` 控件风格的 `qtdeclarative` 与 `qtsvg`。

## Seed-002 `libghostty-vt` 官方 Windows 预编译包不兼容 MSVC `/MT`，且构建强制要求 Zig `0.17.1+`

* **症状。** 在 VS 2022 `/MT` 下链接官方发布的 `ghostty-vt-*-x86_64-windows-gnu.zip` 报 `fatal error LNK1143`；用 Zig `0.16.0` 编译源码报版本不满足 `0.17.0`；编译 `aarch64-windows-msvc` 在缺 ARM64 工具链的机器上报 `LibCStdLibHeaderNotFound`。
* **根因。** 上游发布的 Windows 静态库为 MinGW GNU COFF 格式，无法被 MSVC `link.exe` 消费；源码构建要求 Zig `0.17.0+` 且依赖目标架构对应的 MSVC 与 Windows SDK UCRT 头文件。
* **拦截规则。** `sshplus-deps` 固定使用 Zig `0.17.1+` 从源码带 `-Demit-lib-vt -Doptimize=ReleaseFast -Dstrip=true` 分别构建 `x86_64-windows-msvc` 与预装 `VC.Tools.ARM64` 及 ARM64 SDK 的 `aarch64-windows-msvc`，主仓 MSVC 编译目标统一加 `/utf-8` 与 `GHOSTTY_STATIC`，并在可执行文件嵌入启用 `activeCodePage=UTF-8` 的 Windows Manifest 以消除 `libssh` 窄字符路径在中文用户名下的乱码失败。

## Seed-003 OpenSSH `Include` 位置悖论与 Windows 私钥 `ssh -G` 假阳性测试陷阱

* **症状。** 将 `Include ~/.ssh/ssh.plus/config` 插在首行会覆盖用户在主文件手写的同名 `Host` 参数；移至末行又会被前置 `Host *` 默认块锁死端口与用户名，或被末尾 `Match` 段吞掉。此外对留有 `BUILTIN\Users:(R)` 泄露权限的私钥运行 `ssh -G` 返回退出码 `0` 造成测试假绿。
* **根因。** OpenSSH 遵循首次匹配生效原则；`ssh -G` 仅输出解析配置而不调用 `sshkey_perm_ok` 校验密钥文件权限；事后调用 `SetNamedSecurityInfoW` 存在先落盘后改权限的竞态窗口。
* **拦截规则。** 生成托管配置前先解析用户主 `~/.ssh/config`，在 Windows 下自行展开通配符并处理首字节 UTF-8 BOM，自动跳过与主文件显式同名的 `Host`，再于首行写入带双引号的 `Include "~/.ssh/ssh.plus/config"`。Windows 私钥必须在 `CreateFileW` 时传入仅含当前用户、`SYSTEM` 与 `Administrators` 的受保护 DACL 写临时文件并原子替换；CI 强制用 `ssh-keygen -y -f` 实测密钥权限加载。

## Seed-004 单 `ssh_session` 跨线程非线程安全、SFTP 队头阻塞与异构主机轮询事故

* **症状。** 多线程并发操作同一 `ssh_session` 引发包交错崩溃；单连接上传大文件时终端打字延迟高达 `1.68` 秒；在跳板机内层发出的 `OSC 7` 导致左侧 SFTP 误改外层宿主机文件；对网络交换机每 2 秒轮询 `/proc/stat` 每天触发 `43,200` 条 AAA 审计告警。
* **根因。** `libssh` 单会话非线程安全且单条 TCP 连接无帧抢占机制；未校验 `OSC 7` 主机名且未探测远端系统类型即盲目执行 POSIX 命令。
* **拦截规则。** 每个 `ssh_session` 绑定唯一工作线程串行驱动；终端按键活跃期将 SFTP 在途未确认数据限制在 `32 KiB` 至 `64 KiB`；`OSC 7` 强制校验主机名匹配；开启监控前先做一次性系统探测，遇到 `MaxSessions 1`、交换机、Windows SSH 或堡垒机菜单立即静默降级停用轮询。

## Seed-005 双击远端文件默认关联导致本机代码执行，且本地监听保存易触发 `0` 字节清空远端文件

* **症状。** 在 Windows 上对远端 `.js`、`.bat`、`.hta` 与 `.lnk` 调用 `QDesktopServices::openUrl` 会直接由 `WScript.exe` 或 `cmd.exe` 在本机执行代码；Vim 原子重命名保存后 `QFileSystemWatcher` 永久丢失监听；记事本截断保存瞬间触发读取会把 `0` 字节空内容覆盖到远端生产配置。
* **根因。** Windows Shell 对脚本扩展名的默认动词为执行而非编辑；原子替换会改变文件 `FileId` 与 `inode`；截断与写入存在时间差。
* **拦截规则。** 远端文件编辑严禁调用系统默认打开关联，仅允许启动用户显式指定的编辑器程序；监听隔离临时父目录而非单文件句柄，执行防抖、句柄释放确认、非零字节保护与远端 `mtime` 比对，并保留远端符号链接目标与原始权限位。

## Seed-006 缺少 AEAD `AAD`、静态 `VaultKey` 与 30 天墓碑清理引发回滚调包与泄露密钥复活

* **症状。** 未绑定 `AAD` 时服务端可将旧版密文伪装新版回放或跨条目调包；被盗设备被吊销会话后仍能用缓存的静态 `VaultKey` 解密新数据；删除泄露私钥 30 天后，超期离线的旧电脑联网会将其重新上传扩散。
* **根因。** 加密层未认证条目元数据上下文，设备吊销未轮换数据密钥，删除墓碑随历史快照一并被物理清除。
* **拦截规则。** 所有密文强制将 `{user_id, uuid, item_type, revision, key_epoch, deleted}` 写入 `XChaCha20-Poly1305` 的 `AAD`；远程吊销设备同步递增 `key_epoch` 轮换 `VaultKey`；高敏不落盘私钥强制按次生物识别或口令门控；永久保留 `32` 字节轻量删除墓碑。
