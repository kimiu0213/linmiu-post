# Serein A2 方案（读 `qa-01-粼的答复` 后修订）

> 结论：原计划"列表走 `buckets/light`、详情走 projection"作废。
> 改为 **一次全量 projection + 本地缓存**，列表/搜索/详情全从缓存出。
> 依据：粼的实测——2.44 MB / gzip 0.76 MB / 2 秒，489 条正文全在里面。

---

## 一、关键结论（从答复里提取）

| 问题 | 结论 | 对实现的影响 |
|---|---|---|
| 网关 | Caddy 已放行 `/serein/api/*`；**gateway.mjs 还差 3 行**（见第五节） | 改完之前 App 请求只会拿到 HTML（200 但不是 JSON） |
| 详情接口 | **没有**单条 REST；`read_memory` 是 MCP；projection 带一条 `source_id` 反而更大 | 放弃单条详情接口，走全量缓存 |
| 搜索 | `buckets/light` **不支持 keyword/domain/日期**；语义召回 `POST /api/hook/recall` 要 0.4~7.1 s 且有分数阈值 | 本地子串过滤为主，语义召回作为"深入找找" |
| 字段 | `canonical_domain` 主域、`domain` 是数组；`title` 可能是十六进制旧 id；`name_start/end` 是**字符偏移** | UI 用主域；标题异常时退回正文首行 |
| 生命周期 | active 427 / archived 62；`can_surface` 与 `lifecycle` 目前重合但语义不同 | 详情显示"可浮现"徽标，别用 archived 推 |
| 写操作 | 改正文/状态走 **MCP**；REST 只有 bulk-update（改域）、delete（要 `confirm:"DELETE"`）、personal（收藏/注脚） | L2 只做 REST 能做的，改正文/状态留给 AI 工具 |
| 鉴权 | token 永不过期、全权、无只读版、401 人工换 | 401 时提示重新粘贴，不重试 |
| 性能 | `limit` 上限 2000；语义召回 7 s 常态 | **读超时改 30 s**（现在 15 s 会掐断召回） |
| 时间 | `created_at` 是 +08:00，**`updated_at` 是 +00:00** | 必须用 `OffsetDateTime`/`Instant` 解析，不能 `LocalDateTime` |
| 兼容 | 无版本号；新增字段不破坏、删字段才破坏 | DTO 全用可空 + 默认值 |

---

## 二、A2 的架构（缓存优先）

```
SereinClient.fetchProjection()  →  raw JSON（2.4 MB, gzip 0.76 MB）
        ↓
SereinRepository
  ├── 解析成 List<SceneMemory>（nullable 字段 + 默认值）
  ├── 写磁盘缓存：filesDir/serein/projection.json + meta.json(时间戳/条数/etag?)
  └── 内存 Map<id, SceneMemory>（489 条，约 5~10 MB，可接受）
        ↓
UI
  ├── 列表：LazyColumn + 本地分页（按 date 倒序）
  ├── 过滤：主域（canonical_domain）/ 是否含归档
  ├── 搜索：本地子串（title + body + domain），即时
  └── 详情：直接从缓存取，无网络
```

### 刷新策略

- 首次打开：缓存为空 → 拉取（显示进度与大小提示）；
- 之后：缓存 24h 内直接用；超过 24h 后台刷新；
- 手动：下拉刷新；
- **不做**增量（无 `updated_at` 查询接口），全量覆盖。

### 语义召回（可选按钮）

- 入口：搜索框旁"深入找找"；
- 调用 `POST /api/hook/recall`，`max_cards: 5`；
- 超时 30 s，UI 明确"可能要几秒"；
- 结果与本地结果分两栏展示（来源标记 `scene:…`），避免混淆"字面命中"和"语义相关"。

---

## 三、字段映射（DTO 草案）

`SceneMemory`（名称先不定，等 projection 样例）：

| UI | 来源 | 备注 |
|---|---|---|
| 标题 | `title`（projection 里可能在 document.title） | 形如 `3410c14b88d7` 时退化为正文首行 |
| 日期 | `date` | 本地日期字符串，直接显示 |
| 主域 | `canonical_domain` | 单值 |
| 正文 | `body_md`（document 内） | Markdown 渲染 |
| 可浮现 | `surface_state.can_surface` | 徽标 |
| 归档 | `lifecycle == archived` | 徽标 |
| 来源 | `memory_value_source` | `authored_scene` / `imported_original` 小标记 |
| 实体高亮 | `tagged_entities[].supports[]` | 字符偏移，注意 UTF-16 代理对 |

---

## 四、A2 的分批

| 批次 | 内容 | 验收 |
|---|---|---|
| A2-1 | projection 拉取 + 解析 + 磁盘缓存 + 列表页（含分页/空态/错误态） | 能看到 489 条、重启后不重新拉 |
| A2-2 | 本地搜索 + 主域筛选 + 详情页（Markdown 正文、日期、徽标） | 搜索即时命中、详情无网络请求 |
| A2-3 | 语义召回按钮 + 结果合并 + 30s 超时 | "记忆库改造"能召回到卡片 |

---

## 五、需要你（或粼）在服务器上做的：gateway 三行

`gateway.mjs`：

```js
// 原来
const chat = bearerPaths.has(path) || mcp;

// 改成
const apiPrefix = path === '/serein/api' || path.startsWith('/serein/api/');
const chat = bearerPaths.has(path) || mcp || apiPrefix;
```

`upstreamPath` 已有剥前缀逻辑（`req.url.replace(/^\/serein(?=\/)/, '')`），不用动。

改完的效果：

| | |
|---|---|
| App 请求 | `https://linmiu.moe/serein/api/buckets/light?limit=50` |
| 到 core | `/api/buckets/light?limit=50` |
| 鉴权 | 只认 `Authorization: Bearer <token>`，不需要站点密码、无需 Origin |

**改完之前**：App 打过去会拿到 HTML（200），不是 401。我的错误提示里"HTTP 200 但解析失败"要单独给一句"可能是网关未放行，返回了网页"。

---

## 六、还需要问的（已写进 `qa-02`）

- `memory-projection` 的**响应结构**（顶层 keys + 1 条完整记录）——没有它我没法写 DTO；
- projection 是否包含归档/已删、是否含批注/收藏/证据；
- 语义召回的 `session_id` 是否必须真实会话；
- gateway 三行由谁改、何时。
