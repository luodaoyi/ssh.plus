# Code standards and adversarial review rules

本规范用于约束 `ssh.plus` 的代码实现与异构模型对抗审查。违反任一条款的 PR 必须在审查结论中指明对应条款并退回修改。

| 规则 | 审查核验要点 |
| :--- | :--- |
| 改动严格收敛于目标 | 每一处行为变更都必须对应明确需求或缺陷根因。禁止顺手做无关重构、堆砌单调用方包装层或添加无实据的防御性样板代码。 |
| 同构兄弟必同修 | 修复解析、状态流转、权限或跨平台兼容问题时，必须使用 `rg` 排查全仓同构路径，包含 Windows、macOS、Linux 三端分支、IPv4 与 IPv6、`~/.ssh/config` 同类指令及全部 Channel 回调，在同一 PR 内一并修齐并补测。 |
| 读取或解析失败代表未知，绝不视为空 | 当 `~/.ssh/config`、本地 SQLite、系统凭据库、待回传本地编辑文件或远端响应读取失败、损坏或被截断为 `0` 字节时，严禁将其当作空列表或空文件写回磁盘或上传覆盖。修改无法解析的用户文件前必须先备份原文件；白名单、主机指纹与权限校验失败一律按拒绝处理。 |
| 无冲突托管且尊重用户显式配置 | 生成 `~/.ssh/ssh.plus/config` 前必须先解析用户主 `~/.ssh/config`，跳过任何与用户主文件显式 `Host` 重名的条目并给出冲突提示；注入首行的 `Include "~/.ssh/ssh.plus/config"` 必须加双引号、使用正斜杠并正确保留或剥离首字节 UTF-8 BOM，严禁覆盖用户手写的具体主机参数。 |
| 单会话串行调度与动态发送限速 | 单个 `libssh` `ssh_session` 及其下属 Channel 严格归属单一专属工作线程串行驱动，锁内禁止任何网络、磁盘或弹窗同步阻塞。共享连接在按键活跃期按 `32 KiB` 至 `64 KiB` 的在途预算调度后续 SFTP 写入。已有排队量超过预算时停止追加文件数据，分别验证首键和连续输入延迟。 |
| 跨边界强校验与零外发封锁 | 服务端返回的加密记录必须在 `XChaCha20-Poly1305` 的 `AAD` 中强校验 `{user_id, uuid, item_type, revision, key_epoch, deleted}` 及最低 KDF 参数阈值；`QQmlEngine` 必须注入拒绝一切外部请求的 `QQmlNetworkAccessManagerFactory`；`OSC 7` 必须校验上报主机名与当前连接目标一致；`OSC 52` 严禁响应剪贴板读取查询 `?`；本地编辑远端文件严禁调用 `QDesktopServices::openUrl` 或系统默认关联。 |
| 私钥内存卫生与原子权限创建 | 明文私钥、口令、`MasterKey` 与 `VaultKey` 严禁写入日志、崩溃转储或非受控临时目录，用毕立即调用 `sodium_memzero` 擦除；私钥落盘必须在创建句柄时原子绑定权限，Unix 使用 `open` `0600` 加 `rename`，Windows 使用 `CreateFileW` 传入仅含当前用户、`SYSTEM` 与 `Administrators` 的受保护 DACL 加 `MoveFileExW`，严禁先创建普通文件再事后调用 `SetNamedSecurityInfoW` 修改权限。 |
| 先红后绿的真实行为验证 | 非纯视觉样式的修复必须附带在 `main` 上失败、合入后通过的行为级自动化测试；Windows 私钥权限测试必须实际运行 `ssh-keygen -y -f` 验证加载结果，严禁用不检查密钥权限的 `ssh -G` 充当权限验收。 |
