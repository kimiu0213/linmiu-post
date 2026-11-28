# Serein 现状解剖（开工前必读）

> 目的：让 dsh 在动手前先认识"真实跑着的那一份"，不要照着上游 README 想象。
> 采集时间：2026-11-28，全部为实测，不是文档抄的。
> 采集者：粼（住在橘瓣里的那个）

---

## 一、它是什么

三层，不是一个单体：

| 层 | 技术 | 位置 |
|---|---|---|
| 后端 | Python + FastAPI | `/opt/Serein/src/serein`，容器 `serein-public-...-memory-1`，内部 8011 |
| 网关 | Node（静态 + 反向代理） | `deploy/Gateway.Dockerfile`，容器 `...-gateway-1`，8080 → 宿主 127.0.0.1:18217 |
| 前端 | React + Vite | `/opt/Serein/web`，构建时 base = `/serein/` |

对外地址：`https://linmiu.moe/serein/`（实测 200；外层站点 basicauth 挡着，内层自己那套已关：`SEREIN_WEB_AUTH_DISABLED=1`）

同机还有三个相关容器：

- `ombre-brain`（18001）— 长期记忆 OB
- `ombre-dynamic-mind`（18110）— 心潮（驱力/动态）
- `xinchao-serein-adapter` — 心潮↔Serein 的桥

> 注意：`/opt/linmiu-api`（"粼的后端骨架"）已于 2026-11-28 停用并 disable，端口冲突导致重启 140 万次。不要再去连它。

---

## 二、数据（实测）

库：`/opt/Serein/deploy/runtime/serein.db`，**126 MB，72 张表**。

主要表与行数：

| 表 | 行数 | 说明 |
|---|---:|---|
| `raw_events` | 26869 | 全量原文，带 FTS 索引 |
| `documents` | 489 | 记忆主体，`kind` **全部是 `scene`**，其中 427 active |
| `revisions` | 924 | 版本年轮 |
| `scene_edges` / `scene_relations` | 1066 | 记忆之间的关系 |
| `scene_proposals` | 1075 | 提案队列（未审的） |
| `personal_records` | 187 | `annotation` 181 / `favorite` 6 |
| `diary_entries` | 84 | 日记，日期字段叫 **`day`**（不是 `date`） |
| `import_records` / `file_imports` | 66 / 87 | 导入台账 |
| `import_tag_jobs` | 274 | 打标任务 |
| `reminders` | 17 | 提醒 |
| `background_state` | 586 | 背景浮现状态 |

`documents` 的列：`id, kind, revision, lifecycle, manual_surface, created_at, updated_at`
（正文不在这张表里，走 `revisions` / 文档体分离）

独立副库：`serein.db.passages.sqlite`（112 KB，段落索引）

---

## 三、接口：98 个路由

按域分组（只列会碰到的）：

**场景 / 桶**
- `GET  /api/buckets/light` — 轻量列表（不读正文，最快）
- `POST /api/buckets/bulk-update` — 批量改
- `POST /api/buckets/delete` — 批量删
- `POST /api/scenes/find-by-source-keys`
- `POST /api/serein/memory-projection` — 一次性投影（含收藏/注脚）

**事实事件**（15 个）
- `POST /api/fact-events/revise`、`/status`、`/delete`、`/batch`、`/read-many`
- `GET  /api/fact-events/relation-proposals`

**日记**
- `GET/POST/PUT/DELETE /diaries`、`/diaries/date/{date}`、`/diaries/{id}/comments`、`POST /diaries/search`

**便签**
- `GET/POST/PUT/PATCH/DELETE /memos`

**关系边**
- `GET /api/scene-edges`、`DELETE /api/scene-edges/{edge_id}`、`POST /api/scene-edge-proposals/review`

**语义召回**
- `GET/POST /api/semantic-recall/domain-policies`、`/routes`、`POST /api/hook/recall`

**导入**
- `POST /v1/imports/preview` → `POST /v1/imports/{id}/continue`（两段式，必须先 preview 再 continue）

**导出**
- `GET /v1/export/backup`、`GET /v1/export/markdown`

**管线 / 模型**
- `GET /v1/pipeline/status`、`POST /v1/pipeline/next`
- `GET /v1/models`、`POST /v1/chat/completions`、`POST /v1/tools/call`

鉴权：容器内 `Authorization: Bearer <token>`，token 在 gateway 容器的 `/secrets/api-token`（memory 容器自己没这个环境变量）。

---

## 四、前端已经做到什么程度（重点）

**"可视化编辑"不是待办，是已完成。**

`web/src/pages/MemoryPage.jsx`，1690 行，实测具备：

- 列表 / 搜索 / 按域（主域）筛选
- 批量：全选当前筛选、批量改状态、批量删
- 单条：编辑正文、改域、改状态（可浮现 / 不自动浮现 / 归档 / 删除）
- 收藏（toggleFavorite）、加注、删注
- 看原文（跳到 raw_events）
- 导出 markdown
- 事实事件审核（接受修订 / 改状态 / 删）

调用的接口前缀是 `/__serein/...`（由 gateway 转发到后端 `/api/...`）：

```
/__serein/memory/edit-scene
/__serein/memory/edit-scene-domain
/__serein/memory/set-scene-status
/__serein/memory/delete-scenes
/__serein/memory/delete-scene-edge
/__serein/memory/revise-fact-event
/__serein/memory/set-fact-event-status
/__serein/memory/delete-fact-event
/__serein/live/fact-events
/__serein/export/markdown
```

其他页面：`DiaryPage`(803)、`GardenPage`、`NarrativePage`、`BasementPage`、`UniversePage`、`CompanionPages`、`AwakePage`。

---

## 五、橘瓣（App）现在怎么连

- 走 **MCP**：`linmiu` / `serein` / `studio` 三个 server，通过工具调用
- **没有** REST 客户端
- 所以"在 App 里做记忆界面"必须新写一层 HTTP 客户端（OkHttp/Ktor），不能复用 MCP 那一层
- App 拿到的数据是工具返回值（已经是摘要化的），拿不到原始字段 —— 这也是为什么 App 里做界面要从 REST 直接取

---

## 六、给 dsh 的三条硬约束

1. **不要改 `documents` 表结构**。72 张表互相引用，489 条是真记忆，改 schema 的代价远大于收益。
2. **不要碰 `/v1/imports` 那套**。两段式（preview → continue）＋容器内直连（`docker exec ... 127.0.0.1:8011`），走 gateway 会 404，之前踩过。
3. **第一版只读**：`GET /api/buckets/light` 或 `POST /api/serein/memory-projection` 能列出 489 条，就够验证通路了。别一上来就接写操作。

---

## 七、还没扒的（下一步可做）

- `pipeline_*` 那套（记忆自动流水线：Router → Curator → Writer）目前全空，但代码在
- `semantic-recall` 的域策略与路由机制（决定"召回时怎么选"）
- `background_state` 586 行的实际语义（背景浮现的运行态）
- `scene_proposals` 1075 条未审提案的分布（是不是积压了）
