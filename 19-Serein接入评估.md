# Serein 接入评估（读 17/18 号文档后）

> 输入：粼写的 `17-Serein现状解剖.md`、`18-记忆库改造方向与参考.md`。
> 本文只做**核对 + 落地细化**，不重复它们的调研内容。
> 编号说明：这份用 19，因为 17/18 已被粼占用；我此前那两份（全局化注入、对话菜单精简）建议改成 20/21。

---

## 一、与代码的核对结果

| 文档说法 | 代码实际情况 | 结论 |
|---|---|---|
| App 走 MCP、没有 REST 客户端 | 确实没有 Serein 客户端；但有全局 `OkHttpClient` 单例（`DataSourceModule` L191），可直接复用 | ✅ 成立，新增一层薄客户端即可 |
| 入口放“设置 → 记忆” | 该入口现在打开的是**本地记忆**（`AssistantMemory`，按助手存的 0~N 条文本） | ⚠️ 概念不同，建议**新开「记忆库」入口**，不要和本地记忆混在一页 |
| token 用 Keystore 加密（复用 SSH 那套） | `SshCredentialCipher` 是 `object` + 固定别名 `ssh_credential_v1` | ⚠️ 可复用写法，但**不要复用同一个密钥别名**——建议 `SecretCipher(alias)` 泛化，Serein 用 `serein_token_v1` |
| `memory-projection` 一次拿全 489 条 | 489 条含正文，响应可能几 MB；Android 侧解析 + 渲染会卡 | ⚠️ 列表用 `buckets/light` 分页，详情单独取 |
| 外层有 basicauth | App 直连会先被 401 挡在站点层 | ⚠️ 需要在部署上给 App 留一条路（见问题 1） |
| `pipeline_*` 全空、`scene_proposals` 积压 1075 | 无法从本地验证（碰不到你的服务器） | ℹ️ 信任你的实测，但 App 侧第一版**不依赖**这两块 |

**一句结论**：文档给的路线（HTTP 客户端 → 只读列表 → 写 → 召回）是对的，我只补两点——**入口要独立**、**token 密钥要独立**。

---

## 二、L1（只读）的具体落地设计

### 目录与职责

```
data/serein/
├── SereinConfig.kt        // baseUrl / token(密文) / enabled
├── SereinClient.kt        // OkHttp 薄封装：GET/POST + Bearer + 超时 + 错误映射
├── SereinRepository.kt    // 分页、搜索、详情、内存缓存
└── SereinModels.kt        // DTO（按你给的样例字段写，不猜）
ui/pages/memory/
├── SereinMemoryPage.kt    // 列表 + 搜索 + 分页加载
└── SereinMemoryDetail.kt  // 正文 + 元数据 + 跳原文
```

### 配置项（进 DataStore，复用现有 Settings 体系）

```kotlin
val sereinEnabled: Boolean = false,
val sereinBaseUrl: String = "",          // 例如 https://linmiu.moe/serein
val sereinTokenCipher: String = "",      // Keystore 加密后的 Base64
```

- `sereinEnabled=false` 时**整块 UI 隐藏**，客户端不初始化 → 这就是回滚开关。
- token 只在设置页输入时出现明文，保存即加密，任何日志不打印。

### 错误映射（列表页要能区分）

| HTTP / 异常 | 提示 |
|---|---|
| 401 | “令牌无效或已过期，请到设置重新填写” |
| 403 | “没有访问权限（可能是站点层 basic auth）” |
| 404 | “接口路径不对，检查 baseUrl 是否带 /serein” |
| 超时 | “连接超时（服务器不可达）” |
| 5xx | “服务端错误：<code>” |

### 分页与搜索

- 列表：`GET /api/buckets/light?limit=50&offset=N`（字段按样例）
- 搜索：优先用后端搜索（`POST /diaries/search` 那套是日记的，场景搜索要看有没有对应路由）；没有就客户端对已加载页做过滤，并在 UI 上标注“仅当前页”
- 触发：滚动到底加载下一页；下拉刷新

---

## 三、L2 / L3 的边界建议

| 层 | 建议 | 理由 |
|---|---|---|
| L2 写 | **只做三类**：改 lifecycle（可浮现/不浮现/归档）、收藏、批注 | 都是可逆的；批量删除放网页端 |
| L2 删除 | 不做真删，只做 `lifecycle=deleted` 软删 | 误触成本低 |
| L3 召回 | 单独开关；先只做“注入摘要”，不动 GenerationLoop 结构 | 聊天主流程是不能失手的部分 |
| 本地记忆 vs Serein | **先并存**：本地记忆继续用，Serein 只作为“可浏览的外部库” | 合并语义是产品决策，不是接入的一部分 |

---

## 四、我这个环境碰不到你的服务器（重要）

我能连 GitHub（git 走 openssl），但**普通 HTTPS 请求出不去**（沙箱 TLS 限制）。所以：

- 我无法实测 `/api/buckets/light` 的真实字段；
- DTO 如果靠猜，第一次对接大概率要返工。

**需要你（或粼）给我 2~3 段真实响应样例**（脱敏即可）：

1. `GET /api/buckets/light?limit=3` 的一条完整 JSON；
2. 一条 scene 详情（含正文的接口）的响应；
3. 搜索接口的请求体 + 响应。

有了样例，L1 基本一次成型。

---

## 五、待你确认的 4 件事

1. **App 怎么访问**：直连 `https://linmiu.moe/serein`（需要把站点 basic auth 的凭据也放进 App）？还是在网关上开一条 App 专用路由/子域（推荐，App 只带 Bearer token，不碰站点密码）？
2. **token 从哪来**：你手动粘进 App（简单）／App 内用账号换（要后端加登录）／暂不接？
3. **入口位置**：设置 → 新建「记忆库」页（推荐，和本地记忆分开）？还是并进现有「记忆」页做 Tab？
4. **样例 JSON**：能否按上面三条给我？没有的话我只能先写“结构可容错”的解析（字段缺失不崩），但体验会打折。

---

## 六、确认后的第一批（预计 2 批）

| 批次 | 内容 | 验收 |
|---|---|---|
| A1 | `SereinConfig` + `SereinClient` + token 加密存储 + 设置页「记忆库」入口（含 baseUrl/token/测试连接） | 点“测试连接”能返回 200 并显示条数 |
| A2 | 列表 + 分页 + 搜索 + 详情 | 能看到 489 条、能搜到、点开有正文 |

写完这两批再看 L2。
