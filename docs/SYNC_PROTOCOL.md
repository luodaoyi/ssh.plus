# `ssh.plus` 零知识同步协议与二进制格式规范

本规范定义公开客户端 `ssh.plus` 与闭源服务端 `sshplus-cloud` 之间的共享通信契约。C++ 客户端与 Go 服务端必须按完全一致的字节序、标签和错误码实现，任何单方改动须同步更新本文档。

---

## 1. 密钥体系与版本化 KDF 信封

### 1.1 默认与安全下限参数

`kdf_params` 对象固定使用以下字段，桌面端默认内存设为 `49152` KiB 以兼顾未来移动端 `50 MB` 扩展内存上限：

```json
{
	"alg": "argon2id13",
	"mem_kib": 49152,
	"iterations": 4,
	"parallelism": 1
}
```

客户端硬编码强制校验下限：`alg` 必须为 `"argon2id13"`，`mem_kib >= 32768` 且 `<= 262144`，`iterations >= 3`，`parallelism >= 1`。服务端返回低于下限的参数时，客户端立即拒绝派生并报安全降级错误。

### 1.2 `EncryptedVaultKey` 封装格式

客户端首次设置同步主密码时生成 `16` 字节随机 `Salt` 与 `256-bit` 随机 `VaultKey`，通过 `libsodium` `crypto_aead_xchacha20poly1305_ietf_encrypt` 封装为以下 JSON 信封：

```json
{
	"ver": 1,
	"key_epoch": 1,
	"kdf_params": {
		"alg": "argon2id13",
		"mem_kib": 49152,
		"iterations": 4,
		"parallelism": 1
	},
	"salt_b64": "<base64_16B>",
	"nonce_b64": "<base64_24B>",
	"ciphertext_b64": "<base64_vaultkey_plus_16B_tag>"
}
```

封装 `VaultKey` 时，`XChaCha20-Poly1305` 的 `AAD` 为以下字段按大端 `uint32` 长度前缀依次拼接的二进制串：

```text
len32("sshplus.vaultkey.v1") || "sshplus.vaultkey.v1" ||
len32(user_id)               || user_id_utf8          ||
u32_be(key_epoch)            ||
len32(kdf_params.alg)        || kdf_params.alg_utf8   ||
u32_be(mem_kib)              || u32_be(iterations)    || u32_be(parallelism)
```

---

## 2. 单条记录 `CipherBlob` 与确定性 `AAD`

每次写入一条同步记录，客户端必须调用 `randombytes_buf` 生成全新的 `24` 字节随机 Nonce。支持的 `item_type` 取值限定为 `"host"`、`"key"`、`"snippet"`、`"group"` 与 `"manifest"`。

### 2.1 `AAD` 二进制编码

所有记录密文均须使用 `VaultKey` 在 `XChaCha20-Poly1305` 下绑定以下确定性 `AAD`：

```text
len32("sshplus.item.v1") || "sshplus.item.v1" ||
len32(user_id)           || user_id_utf8      ||
len32(item_uuid)         || item_uuid_utf8    ||
len32(item_type)         || item_type_utf8    ||
u64_be(revision)         ||
u32_be(key_epoch)        ||
u8(deleted)
```

其中 `deleted` 在正常写入时为 `0x00`，标记删除时为 `0x01`。解密任一条目时，客户端用请求返回的元数据本地重构 `AAD` 验签，若服务端篡改任意元数据或调包跨 `uuid` 密文，Poly1305 校验立即失败并中止同步。

### 2.2 全局版本清单校验

客户端维护一条固定 `item_type = "manifest"` 的加密记录，内容包含 `{active_count, highest_revision, key_epoch, updated_at_ms}`。每次完成增量拉取后，客户端将本地合并后的活跃记录数与最大版本号同解密后的清单核对，识别服务端截断历史或隐瞒删除墓碑的异常。

---

## 3. REST 与 WebSocket 接口契约

| 接口 | 方向与用途 | 关键请求与响应字段 | 状态码契约 |
| :--- | :--- | :--- | :--- |
| `POST /v1/auth/oauth/{provider}` | 第三方登录换取会话 | 请求携带 OAuth Code 与 `device_id`；返回短期 JWT、Refresh Token | `200` 成功，`401` 失败 |
| `POST /v1/auth/email/verify` | 邮箱验证码登录 | 请求携带邮箱与验证码及 `device_id`；返回短期 JWT、Refresh Token | `200` 成功，`429` 限流 |
| `GET /v1/vault/bootstrap` | 拉取密钥信封与游标 | 返回 `encrypted_vault_key` 信封、`key_epoch`、`server_seq` | `200` 成功，`404` 未初始化 |
| `GET /v1/vault/changes` | 增量拉取变更与墓碑 | 查询 `since_seq` 与 `limit`；返回 `items[]`、`tombstones[]` 与 `next_seq` | `200` 成功，含过期只读会员 |
| `PUT /v1/vault/items/{uuid}` | 乐观锁写入或更新 | 携带 `base_revision`、`key_epoch`、`item_type`、`nonce_b64`、`ciphertext_b64` | `200` 新 `revision`/`seq`；`409` 冲突；`402` 会员过期 |
| `DELETE /v1/vault/items/{uuid}` | 删除条目并写永久墓碑 | 携带 `base_revision`；旧密文移入 30 天历史表，永久保留 `32` 字节墓碑 | `200` 已删除，`409` 冲突，`402` 会员过期 |
| `GET /v1/vault/items/{uuid}/history` | 拉取 30 天历史密文 | 返回不超过 30 天内的历史 `revision`、`nonce_b64` 与 `ciphertext_b64` | `200` 成功，`402` 会员过期 |
| `DELETE /v1/devices/{device_id}` | 远程吊销设备会话 | 立即作废目标设备 JWT 与 Refresh Token 并断开其 WebSocket | `204` 成功 |
| `POST /v1/vault/rotate-epoch` | 吊销后原子轮换密钥 | 原子提交新 `encrypted_vault_key` 与 `key_epoch + 1` 重加密活跃条目集合 | `200` 成功，`409` 冲突 |
| `WSS /v1/ws` | 实时变更唤醒通道 | 仅推送 `{"type":"sync_notify","seq":<u64>,"key_epoch":<u32>}`，零密文零密钥 | `101` 升级，断线指数退避重连 |

会员过期时，所有 `PUT`、`DELETE` 与历史回滚接口统一返回 `402 Payment Required`，而 `GET /v1/vault/bootstrap` 与 `GET /v1/vault/changes` 始终返回 `200`，保障用户随时只读拉取既有数据。
