# Serein 上游研究（读源码后）

> 对象：`https://github.com/Yinglianchun/Serein`（粼给的地址）
> 本地：`research/Serein-full`，depth 400 完整克隆（10.8 MB）
> 结论先行：**App 要用的两个读接口，在两个版本里一行没改。**

---

## 一、仓库事实

| 项 | 值 |
|---|---|
| 上游 HEAD | `fdab5a8`（2026-11-26，Merge PR #82） |
| 我们部署的 | `c703689`（2026-09-16） |
| 差距 | 292 个提交、300 个文件 |
| `release-version.json` | **仍是 `0.1.0-rc65`**（版本号没动过，不能用来判断新旧） |
| 工作树大小 | 10.8 MB |

---

## 二、最重要的发现：读接口零变化

```
git diff c703689..main -- src/serein/api/scenes.py   → 空
git diff c703689..main -- src/serein/compat/scenes.py → 只有写路径（edit/restore_surface/cues 解析）变化
```

`buckets/light` 与 `memory-projection` 都定义在 `src/serein/api/scenes.py`，**这个文件在 292 个提交里没有任何改动**。`scene_payload()` 也没变。

**推论**：
1. App 侧可以**现在就按源码写 DTO**，升级与否都不影响；
2. 升级的风险不在“接口变脸”，而在“新功能要不要新表/新配置”。

---

## 三、292 个提交到底在改什么

按提交主题统计（关键词匹配，一条提交可能命中多个）：

| 主题 | 条数 | 代表提交 |
|---|---:|---|
| Event / 归因 / Curator | 48 | `Clarify referents and attribution before writing Events`、`Pass routine routing hints to the Event Curator` |
| 模型 / 设置保存 | 23 | `Preserve pending memory choices across model and summary saves` |
| 召回 recall | 20 | `Check recall defaults and preserve unrelated settings on patch`、`统一网关心绪与召回冷却` |
| 导入 import | 15 | `保留图片转录失败时的文字整理，改进摘要失败定位与重试` |
| 网关 | 10 | `Fix malformed gateway requests and local service recovery` |
| 前端 | 14 | `Show Event backlog and stage ETA on demand` |
| 文档 | 18 | `docs/issue-history.md`、`docs/public-feature-contracts.md` |
| 修复类 | 85 | — |

新增的大块能力：
- **OAuth**：`src/serein/api/oauth.py`（+469 行）+ `http.py` 支持 **token 文件热加载**（`token_file`）
- **Event 邮箱 / 流水线可视化**：`core/event_mailbox.py`、`api/pipeline_progress.py`
- **Resume 上下文**：`chat_resume.py`、`windowShadow` 相关

---

## 四、升级风险（数据库 / 部署）

| 项 | 结论 |
|---|---|
| schema 文件 | `schema*.sql` **无改动**（v9 仍最新） |
| 新表 | 靠 `CREATE TABLE IF NOT EXISTS` 在运行时建（`chat_resume_contexts`、`event_mailbox`、`pipeline_*` 等） |
| 降级保护 | 有 `PRAGMA user_version < 7` 的判断，老库不会直接炸 |
| 结论 | **不需要跑迁移脚本**；但建议备份 db，并在副本上先跑一遍 |
| 部署 | `deploy/compose.yaml` +9/-3、`Gateway.Dockerfile` +1 → **升级要同步 compose**，尤其环境变量与挂载 |
| 鉴权 | 新代码支持从文件读 token（热加载）→ 检查 gateway 容器的挂载路径是否一致 |

---

## 五、gateway 三行：上游也没有，必须自己加

`web/server/gateway.mjs` 在 main 里仍是：

```js
const chat = bearerPaths.has(path) || mcp;
```

**没有** `/serein/api` 前缀判定。所以不管你升不升级，这三行都得自己加：

```js
const apiPrefix = path === '/serein/api' || path.startsWith('/serein/api/');
const chat = bearerPaths.has(path) || mcp || apiPrefix;
```

---

## 六、从源码提取的字段（权威，可直接写 DTO）

### 6.1 `GET /api/buckets/light`

参数：`include_archive: bool=false`、`limit: 1..2000 = 500`、`offset >= 0`

顶层：

```json
{ "buckets": [ ... ], "count": 427, "offset": 0, "limit": 500, "include_archive": false }
```

单条 = `scene_payload(doc)['metadata']` + `id` + `name`：

```json
{
  "id": "scene_legacy_…",
  "name": "标题",
  "canonical_domain": "relationship",
  "domain": ["relationship"],
  "date": "2026-07-25",
  "scene_cues": [],
  "tagged_entities": [ { "key": "miu", "name": "miu",
      "supports": [ { "kind": "memory_body", "quote": "…",
                      "name_start": 28, "name_end": 31,
                      "start_offset": 28, "end_offset": 31,
                      "source_id": "body:scene_legacy_…" } ] } ],
  "memory_value_source": "authored_scene",
  "legacy_id": "3410c14b88d7",
  "updated_at": "…",
  "scene_revision": 2,
  "scene_status": "active",
  "active": true,
  "type": "scene"
}
```

⚠️ **排序不稳定**：源码是 `SELECT id FROM documents WHERE kind='scene' AND lifecycle!='deleted'`，**没有 ORDER BY**。App 必须自己按 `date` 排序，不能依赖返回顺序。

### 6.2 `POST /api/serein/memory-projection`

参数：无（body 可为 `{}`；带 `source_ids` 不会更小，别用）

顶层：

```json
{ "status": "ok", "source": "Serein SQLite live",
  "snapshotId": "<sha256>", "scenes": [...], "edges": [...] }
```

`scenes[]` 字段（源码逐字）：

| 字段 | 类型 | 说明 |
|---|---|---|
| `source_id` | string | 文档 id（与 `light.id` 同一个值） |
| `title` | string | 标题（可能是十六进制旧 id） |
| `date` | string | 已截断为 10 位日期 |
| `content` | string | `body_md.strip()`，**正文就在这** |
| `author` | string | metadata.author 或 AI 名 |
| `object_kind` | string | 目前恒为 `scene` |
| `status` | string | **中文**：`可浮现` / `已沉底` |
| `storage_status` | string | `active` / `archived` |
| `type` | string | `scene` / `archived` |
| `active` | bool | lifecycle=='active' |
| `scene_status` | string | lifecycle 原值 |
| `status_consistent` | bool | 恒 true |
| `bucket_domain` | string | 主域（= canonical_domain） |
| `self_anchor` | bool | 是否自我锚定 |
| `favorite` | bool | 收藏 |
| `annotations` | array | 批注（含 id/revision/payload） |
| `updated_at` | string | 可能是 `+00:00` 的 UTC |
| `scene_cues` | array | 线索词 |
| `content_hash` | string | 正文摘要 |
| `evidence_count` | int | 证据条数 |

`edges[]`：`source` / `target` / `graph_scope` + 边自身的 metadata（只返回两端都 active 的边）。

`snapshotId` 可用于判断缓存是否变化（对整份数据做 sha256）。

---

## 七、对 App 的直接影响

1. **不用等升级**：DTO 按上面写，两个版本都兼容；
2. **列表排序**：自己按 `date` 倒序，别信接口顺序；
3. **详情**：`projection.scenes[].content` 就是正文，不需要额外请求；
4. **状态显示**：`status` 是中文串，直接用；`storage_status` 是英文，逻辑判断用这个；
5. **缓存**：可以用 `snapshotId` 判断要不要更新（比时间戳更准）。

---

## 八、二改路线建议

| 路线 | 适用 | 我的建议 |
|---|---|---|
| A. 基于 rc65 改 | 想改得自由、不在乎上游修复 | 不推荐（会一直吃老 bug） |
| B. 先升级再改 | 想持续跟进上游 | 推荐，但要先在副本验证 |
| C. 改动放独立层 | 想两边都要 | 作为过渡 |

**具体步骤**（升级前）：
1. 备份 `serein.db`（126 MB，cp 即可）；
2. 把新代码放到 `/opt/Serein-next`，用**库副本**启动；
3. 比对 `GET /api/buckets/light?limit=50` 与 `POST /api/serein/memory-projection` 的 JSON（字段集、条数、样例内容）；
4. 一致 → 切换；不一致 → 用 `git diff c703689..<新版> -- src/serein/api/scenes.py` 看改了什么；
5. 同步 `deploy/compose.yaml` 的新环境变量。

由于第 3 步我已经能从源码断定“一致”，实际只需要验证**部署层**（compose/环境变量/token 挂载）没漏。

---

## 九、还需要粼确认的（只剩 3 个）

1. `POST /api/hook/recall` 的 `session_id` 是否必须真实会话（qa-02 第 4 条）；
2. `title` 为十六进制时的退化策略（qa-02 第 6 条）；
3. gateway 三行由谁改、何时（qa-02 第 5 条）。

其余（projection 结构、参数、id 一致性）**已从源码确认**，不用再答。
