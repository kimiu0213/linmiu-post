# SSH 主机管理：实现报告

> 目标：给 AI 助手补一个「内置 VPS 连接」——人在设置里录一次主机，之后 AI 只用**别名 + 命令**。
> 基线：仓库 `lin-orange`，分支 `dev`，开发前对照点 `pre-ssh`（空提交 `30968b23`）。
> 结果：**BUILD SUCCESSFUL**，`assembleDebug` 出包正常。

---

## 一、改了什么（8 改 + 4 新增）

### 新增文件

| 文件 | 行数 | 职责 |
|---|---:|---|
| `data/security/SshCredentialCipher.kt` | 103 | Keystore 加密/解密凭据字段 |
| `data/ai/tools/local/SshConnectionTester.kt` | 81 | 只建连、不执行命令的连通性测试 |
| `ui/pages/setting/SettingSshHostsPage.kt` | 390 | 列表 + 编辑对话框 + 就地测试结果 |
| `ui/pages/setting/SshHostsVM.kt` | 104 | 列表/测试/保存/删除的状态机 |

### 修改文件

| 文件 | 改动 |
|---|---|
| `data/repository/SshHostRepository.kt` | **重写**：加密落库、明文读取时自动迁移、别名唯一 + 三元组去重、`resolveAuth()` |
| `data/ai/tools/local/SshTool.kt` | `ssh_exec` 增加 `repo` 参数；`host` 支持别名，命中别名时不要求 user/凭据 |
| `data/ai/tools/local/SshHostsTool.kt` | `save_ssh_host` 改走新仓储（加密 + 去重）；`list_ssh_hosts` 不再返回「有没有密码」这种可推断信息，改为 `auth_type` + `credential_ok`；`ssh_exec_saved` 用 `resolveAuth` |
| `data/ai/tools/local/SshSftpTool.kt` | `ssh_upload` / `ssh_download` 改用 `getMeta` + `resolveAuth`（原来直接读实体明文） |
| `data/ai/tools/LocalTools.kt` | 注册处把 `sshHostRepository` 传给 `sshExecTool` |
| `RouteActivity.kt` | 新增路由 `Screen.SettingSshHosts` + `entry` |
| `ui/pages/setting/SettingPage.kt` | 「模型与服务」区新增 **SSH 主机** 入口 |
| `di/ViewModelModule.kt` | 注册 `SshHostsVM` |

**没动 Room**：见 §三。

---

## 二、Keystore 怎么用

### 2.1 密钥

- 存在 **AndroidKeyStore** 里，别名 `ssh_credential_v1`，AES-256，GCM，`ENCRYPTION_PADDING_NONE`。
- `setRandomizedEncryptionRequired(true)`：每次加密强制随机 IV，禁止调用方复用 IV。
- `setUserAuthenticationRequired(false)`：**故意不绑生物识别/锁屏**。因为后台 AI 工具会在无人值守时解密；绑了会导致工具在息屏时全部失败。

### 2.2 存储格式

```
enc:v1: + Base64( 1 字节版本 || 12 字节 IV || 密文(GCM tag 已附加) )
```

- 版本字节留给以后换算法（例如换成 XChaCha20）时平滑迁移。
- 空值/空字符串原样返回，表示「没设置」。

### 2.3 明文不落地的保证

| 出口 | 处理 |
|---|---|
| Room | 只写密文。表结构没变，`password` / `privateKey` / `passphrase` 三列**内容**变成密文 |
| logcat | 加密/解密失败只打印 `异常类名`，**不打印任何字段内容**；成功路径没有日志 |
| 崩溃报告 | 同上——异常消息里不含凭据；`SshHostEntity` 的 `toString()` 只可能出现在调试打印里，代码中没有任何地方打印整个实体 |
| AI 工具返回值 | `list_ssh_hosts` 只返回 `auth_type` + `credential_ok`；`save_ssh_host` 只回 `success` + 别名 |
| UI | 编辑时密码框是 `PasswordVisualTransformation`；私钥框显示「留空则不修改」，**不会把已存内容回填到界面** |

### 2.4 两个边界情况

1. **换机/清数据/恢复备份**：数据库能恢复，但 Keystore 私钥不可导出 → 解密失败。
   此时 `resolveAuth()` 返回 null，UI 显示「凭据不可用，请重新填写」，AI 工具返回 `credential_unavailable` 而不是崩溃或空密码重试。
2. **历史明文行**（上个版本用 `save_ssh_host` 存过的）：读取时识别「没有 `enc:v1:` 前缀」→ 自动加密写回一次。
   如果加密失败（Keystore 异常），**保留原值而不是丢弃凭据** —— 宁可暂留明文也不让用户丢密码。

---

## 三、为什么没动 Room

`SshHostEntity` 的三个凭据列本来就是 `String?`，只是内容从明文换成密文，**schema 完全一致**：

- 不需要 `version = 30`，不需要迁移脚本，不需要改 `schemas/`；
- 避开了这个项目 Room 迁移序列不连续的历史坑（v29 里有 6 处缺口，动它风险高）。

代价：字段名仍叫 `password` / `privateKey`，语义已是「密文」。已在实体 KDoc 里写清。

---

## 四、AI 工具的调用链（重点）

### 4.1 只给别名 + 命令

```
LLM 调用 ssh_exec(host="vps", command="df -h")
        │
        ▼
SshTool.sshExecTool(context, repo)
        │  explicitUser == null && explicitAuth 不可用
        ▼
SshHostRepository.getMeta("vps")            ← 查 Room（只取元数据，不解密）
        │  命中
        ▼
SshHostRepository.resolveAuth("vps")        ← 解密 password/privateKey/passphrase
        │  返回 SshAuth（明文只活在这个对象里）
        ▼
execOneShot(context, meta.host, meta.port, meta.user, auth, command, ...)
        │  探测网络 → newJSch(known_hosts) → openSshSession
        ▼
JSch Session.connect() → ChannelExec
        │
        ▼
返回 { success, exit_code, stdout, stderr }
```

`ssh_exec_saved(name=...)` 走的是同一条链路（只是跳过「host 是不是别名」的判断）。
`ssh_upload` / `ssh_download` 也走 `getMeta` + `resolveAuth`。

### 4.2 兼容旧用法

如果调用方显式给了 `user`（或给了 `password` / `private_key`），行为与原来完全一致——`host` 被当作真实地址，不查库。
所以**旧会话/旧提示词里那种「地址 + 凭据」的调用不会坏**。

### 4.3 参数变化

| 工具 | 之前 | 现在 |
|---|---|---|
| `ssh_exec` | required: `host, user, command` | required: **`host, command`**；`user`/`port`/凭据都可省略（`host` 是别名时） |
| `list_ssh_hosts` | 返回 `has_password` / `has_private_key` | 返回 `auth_type`（password/private_key/none）+ `credential_ok` |
| `save_ssh_host` | 直接 upsert 明文 | 走仓储：加密 + 别名/三元组校验，失败返回结构化错误 |

**注意**：`LocalToolOption` 里的 `sms` / `check_token_usage` 两个废弃枚举**一行没动**（约束遵守）。

---

## 五、「测试连接」怎么判定

`testSshConnection()` 只做「建连 → 立即断开」，不执行命令；与真正执行共用 `openSshSession`，所以 known_hosts 策略、IPv4 优先、socket 超时、KeepAlive 行为完全一致。

结果映射（UI 就地显示）：

| 结果 | 判定依据 | 界面文案 |
|---|---|---|
| 成功 | `session.isConnected` | ✓ 连接成功（xx ms） |
| 认证失败 | 复用 `wrapConnectError` 的 `auth_failed` 分支 | ✗ 认证失败：用户名/密码/私钥不匹配 |
| 超时 | 异常消息含 timeout / 外层兜底超时 | ✗ 连接超时：地址或端口不通 |
| 主机密钥变化 | `host_key_changed` 分支 | ⚠ 主机密钥已变化（确认重装后可忘记旧密钥） |
| 其他 | 异常消息前 200 字 | ✗ \<原因\> |
| 凭据不可用 | 解密失败 | ⚠ 没有可用凭据，请先编辑填写 |

外层还有 `timeoutMs + 3s` 的兜底，防止 JSch 的 blocking read 卡死 UI 协程。

---

## 六、唯一性与去重

| 规则 | 实现位置 | 失败返回 |
|---|---|---|
| 别名唯一 | `name` 是 Room 主键；新建时若已存在 → 拒绝（`overwrite=false`） | `DuplicateAlias` |
| host+port+user 去重 | `save()` 里遍历 `getAll()` 比对（`host` 忽略大小写） | `DuplicateEndpoint(existingName)` |
| 编辑同名 | `overwrite=true`，允许更新 | — |

UI 上：新建时别名可编辑；**编辑时别名锁定**（避免「改名 = 新行 + 旧行残留」的歧义）。

---

## 七、手工验收步骤

1. 设置 → **SSH 主机** → 右下角 `+`；
2. 填别名 `test`、host、port、user、密码 → 保存；
3. 列表出现一行，显示 `别名 / host:port / user / 密码认证`；
4. 点「测试连接」→ 应显示 `✓ 连接成功（xx ms）`；故意填错密码 → `✗ 认证失败`；填一个不通的端口 → `✗ 连接超时`；
5. 回到聊天，让 AI 执行：**「用 test 这台机器跑一下 uptime」**；
6. AI 应调用 `ssh_exec`（或 `ssh_exec_saved`）且**参数里没有密码**；
7. 验证加密落库：`adb shell "run-as me.rerere.orangechat.dev cat databases/rikkahub.db" | strings | grep -c "你的密码"` → 应为 **0**；
   正常应能看到 `enc:v1:` 开头的串。

---

## 八、补充：为什么 AI 会说「没有对应工具」（已修）

第一次装机验证时，主机能连上，但 AI 回答「没有对应工具」。原因不是工具没注册，而是**没启用**：

- `Assistant.localTools` 的默认值只有 `listOf(LocalToolOption.TimeInfo)`，**SSH 默认关闭**；
- 开关藏在「助手 → 本地工具」列表的**最底部**（“SSH 远程连接”），很容易漏看；
- 工具是**按助手**启用的，不是全局开关。

修复（提交 `eebf787d`）：在「设置 → SSH 主机」页顶部新增一个总开关 **「为当前助手启用 SSH 工具」**：

- 打开 = 把 `LocalToolOption.Ssh` 加进当前助手（`settings.assistantId` 指向的那个）的 `localTools`；
- 关闭 = 移除；
- 开关下方会直接提示「未启用时 AI 看不到任何 SSH 工具，会回答『没有对应工具』」。

原有的「助手 → 本地工具 → SSH 远程连接」仍然保留，两处改的是同一份状态，互相同步。

> 如果你用的是多个助手，注意这个开关只作用于**当前会话使用的那个助手**（`settings.assistantId`）。切到别的助手需要单独开启。

---

## 九、已知限制（诚实列出）

1. **没有做密钥/密码的「查看」**：设计上就不回显，忘了只能重填。
2. **私钥认证只支持单密钥**（JSch `addIdentity` 一次），不支持 agent 转发或多跳。
3. **known_hosts 是 accept-new**：首次连接自动信任。这是原有策略，本次未改；换服务器重装后需要手动 `ssh_forget_host_key`。
4. **测试连接不验证能否执行命令**：只验证握手成功。权限受限的账号（能登录但没 shell）会显示成功。
5. **Keystore 绑定设备**：备份恢复到新机后，凭据必然失效，需要重填（这是设计取舍，不是 bug）。
6. **端口默认 22**，不做自动探测。
