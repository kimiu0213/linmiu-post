# Serein 接入 A1：配置、令牌、连接测试

> 依据：`19-Serein接入评估.md`；你的决定——网关专用路由、手动粘贴 token、新建「记忆库」页、样例稍后给。
> 结果：编译通过，提交 `8523337d`。**样例没到之前不写业务 DTO**，所以这一批只做"能连上"。

---

## 一、这一批做了什么

| 组件 | 文件 | 作用 |
|---|---|---|
| 通用密文工具 | `data/security/SecretCipher.kt` | Keystore AES-256-GCM，**按别名隔离密钥**；Serein 用 `serein_token_v1`，SSH 仍用 `ssh_credential_v1` |
| 客户端 | `data/serein/SereinClient.kt` | 专用 OkHttp（连接 8s / 读 15s，不走 SSE 那套长超时）；`probe()` 只判断连通性 |
| 配置 | `PreferencesStore.kt` | `sereinEnabled` / `sereinBaseUrl` / `sereinTokenCipher`（密文） |
| 页面 | `ui/pages/setting/SereinMemoryPage.kt` | 开关、地址、令牌、保存、测试连接、结果提示 |
| VM | `ui/pages/setting/SereinMemoryVM.kt` | 加密保存、解密后探测、错误映射 |
| 入口 | 设置 → 记忆库 | 与「记忆」（本地）并列，语义分开 |

### 为什么另起密钥别名

`SshCredentialCipher` 是 `object` + 固定别名。直接复用会带来两个问题：轮换 token 时可能误伤 SSH；出问题时无法判断是哪个用途的密钥坏了。所以新写了 `SecretCipher(alias)`，SSH 那边保持不动（后续可平滑迁过去）。

---

## 二、连接测试怎么做

请求：`GET {baseUrl}/api/buckets/light?limit=1`，头 `Authorization: Bearer <token>`。

| 返回 | 页面提示 |
|---|---|
| 2xx | 连接成功（HTTP 200，响应 N 字节） |
| 401 | 令牌无效或已过期 |
| 403 | 被拒绝（可能是站点 basic auth 或网关未放行） |
| 404 | 路径不对，检查地址前缀 |
| 超时 | 连接超时 |
| 其它 | HTTP xxx：响应体前 300 字 |

> `PROBE_PATH` 是常量，网关路由确定后改一行即可。

---

## 三、你需要做的三步验证

1. 设置 → **记忆库**，填地址（例如 `https://linmiu.moe/serein-app`）和 token → 保存；
2. 点「测试连接」 → 看返回 200 还是 401/403/404；
3. 杀掉 App 再进来，确认 token 还在（密文持久化生效）。

如果 403：说明网关那条路由还没放行；404：路径前缀不对；401：token 不对。

---

## 四、下一步需要的输入

**样例 JSON（三条）**：`buckets/light` 列表、单条详情（含正文）、搜索响应。

拿到后 A2 直接做：列表 + 分页 + 搜索 + 详情。字段我按真实结构写，不猜。

---

## 五、小提示

仓库里现在有**两组 17/18**：粼的（Serein 解剖、记忆库方向）和我的（全局化注入、对话菜单精简）。要不要我把我的两篇改成 20/21？链接我可以一并更新。
