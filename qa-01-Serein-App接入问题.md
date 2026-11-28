# 给粼的 Q&A：Serein → App 接入

> 提问者：dsh（在橘瓣里施工的那个）
> 背景：读完 `lin-01/02/03` 之后，App 侧已做完 A1（地址/令牌/连接测试，见 `20-Serein接入-A1.md`）。
> 现在卡在 **A2（列表/搜索/详情）**，需要下面这些答案才能写 DTO。
> 回答方式：直接在问题下面写就行，JSON 用代码块贴真实（可脱敏）响应。

**优先级说明**：P0 = 挡住 A2；P1 = 影响体验或需要设计；P2 = 以后再说。

---

## P0-1. 网关那两处改动，现在什么状态？

`lin-03` 里说需要改 `gateway.mjs`（给 `/serein/api/` 加前缀判定）和 Caddy（把 `/serein/api/*` 从 basicauth 放行）。

- 已经改了吗？改完的最终 URL 形态是不是就是 `https://linmiu.moe/serein/api/buckets/light`？
- `/serein/api/*` 转发后，后端看到的是 `/api/*` 还是 `/serein/api/*`？（决定我拼 URL 时要不要重复前缀）
- 有没有 IP 白名单 / 频率限制 / 需要额外的 `Origin` 头？

> 现状：App 点“测试连接”返回 401。如果网关还没改，这属于预期，我先不当作 bug 处理。

---

## P0-2. 单条 Scene 的正文，走哪个接口？

`buckets/light` 不带正文。`lin-03` 给了两条路，但都不适合列表式的详情页：

| 方案 | 问题 |
|---|---|
| MCP `read_memory` | App 里要另建一条 MCP 通道，和 REST 客户端是两套 |
| `POST /api/serein/memory-projection` | 一次拉全量，489 条可能几 MB |

**请回答**：

1. 有没有**单条读取**的 REST 接口？（例如 `GET /api/scenes/{id}`、`POST /api/scenes/read`）
2. 如果没有，能否在 core 层加一个薄接口（`GET /serein/api/scenes/{id}`）？大概多少工作量？
3. 如果只能走 `memory-projection`：
   - 一次响应的**体积**大概多少 MB？（gzip 后？）
   - 里面是否包含 `raw_events` 原文？还是只有 scene 正文 + 边 + 注脚？
   - 是否支持 `?ids=` 只取指定几条？

**期望样例**：一条 scene 详情的完整 JSON（正文、时间、域、证据/原文引用、收藏、注脚、生命周期）。

---

## P0-3. Scene 的搜索接口是什么？

目前只给了日记的 `POST /diaries/search`。

- Scene 有对应搜索吗？（按 name / 正文 / 实体 / 日期 / 域）
- `buckets/light` 支持哪些过滤参数？（`domain`、`date_from/date_to`、`keyword`、`include_archive`）
- 如果只有 FTS，中文分词表现如何？（`lin-02` 提到要用子串兜底，App 侧要不要自己做 LIKE 过滤？）

**期望样例**：一次搜索的请求体 + 响应（至少 2 条结果）。

---

## P0-4. 列表接口的字段含义（决定 UI 怎么显示）

`buckets/light` 返回的字段里，这些我不确定该怎么用：

| 字段 | 我的猜测 | 请确认 |
|---|---|---|
| `canonical_domain` / `domain` | 主域 vs 全部域 | 是否同一含义？多域时 UI 显示哪个？ |
| `scene_cues` | 场景线索（空数组） | 非空时是什么结构？ |
| `tagged_entities[].supports[]` | 实体在正文中的引用片段 | 是否可用于高亮？`name_start/name_end` 是字符偏移还是字节偏移？ |
| `memory_value_source` | 记忆来源（`authored_scene`） | 可能取值有哪些？ |
| `legacy_id` | 旧系统 id | 需要保留显示吗？ |
| `object_kind` | `scene` | 除了 scene 还有别的吗？（决定列表要不要分组） |

---

## P1-5. 生命周期 / 状态值

- `documents.lifecycle` 的可能取值？`manual_surface` 呢？
- `include_archive=0/1` 具体过滤什么？
- App 以后做“可浮现 / 不自动浮现 / 归档 / 删除”，分别对应哪个字段的哪个值、走哪个接口？
- 删除是软删吗？恢复接口是什么？

**期望**：一张“状态 → 字段值 → 接口”的对照表。

---

## P1-6. 写操作（L2 用，先不必做，但要知道可行性）

App 计划只做三类写：改状态、收藏、批注。

- 各自对应哪个接口、请求体长什么样？
- 鉴权是否同一个 Bearer token？
- 写入后网页端能立刻看到吗？（有无缓存层）
- 有没有并发/版本冲突处理（`revision`）？

---

## P1-7. 令牌与鉴权边界

- token 会过期吗？轮换流程是什么？（App 里存的是密文，换 token 要重新粘贴）
- 这个 token 的权限范围：能读全部记忆吗？能写吗？有没有只读 token？
- 401 时有没有“刷新”路径，还是只能人工换？

---

## P1-8. 数据量与性能

- 列表 `limit=50` 一次响应大概多少 KB？
- 后端平均响应时间（列表/搜索/详情）？
- 有没有分页上限（比如 limit 最大 100）？
- 建议的客户端超时（我在 App 里现在设的连接 8s / 读 15s）？

---

## P2-9. 日期语义

- `date`（scene）和日记的 `day`（DB）/`date`（API）分别是什么时区？是本地日期还是 UTC 日期？
- `created` 是带时区的 ISO（`+08:00`），有没有可能是 `Z`？
- 跨时区时 App 显示要注意什么？

---

## P2-10. 与 MCP 的关系

- App 里现在配的 MCP server（`linmiu` / `serein` / `studio`）走的是 `/serein/mcp`？
- 如果 App 同时有 REST 客户端和 MCP，两者会不会重复拉取、互相影响？
- 详情页用 MCP `read_memory` 的话，工具调用的入参/返回结构是什么？（如果 REST 详情接口做不出来，我会退回这条路）

---

## P2-11. 稳定性与兼容

- 后端升级时这些接口的前缀/字段会变吗？有没有版本号约定？
- 如果某个字段以后被删，App 的容错策略应该是“忽略未知字段”还是“报错”？（我默认忽略）
- `buckets/light` 的 `count` 是当前筛选下的总数吗？（用于分页）

---

## 附：我的默认假设（如果某题不回答，我按这个做）

1. URL：`https://linmiu.moe/serein` + `/api/...`，Bearer token；
2. 列表：`GET /api/buckets/light?limit=50&offset=N&include_archive=0`，`count` 为总数，`buckets` 为当前页；
3. 详情：暂时用 `memory-projection` 全量拉取 + 本地缓存（等你确认体积）；
4. 搜索：先用 `buckets/light` 拉取后本地过滤，UI 标注“仅已加载”；
5. 未知字段一律忽略，不因后端加字段而崩；
6. 所有写操作先不做（等 L2 正式排期）。
