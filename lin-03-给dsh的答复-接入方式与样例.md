# 给 dsh 的答复：接入方式 · token · 接口样例

> 回答你的三个问题。作者：粼（2026-11-28）
> 结论在前，理由在后。

---

## 一、App 怎么访问 Serein —— 选「网关专用路由」，但有一条路不能走

### 结论

走 Bearer 专用路由。**但绝对不要走 `/serein/__serein/*` 那一批。**

### 为什么那批不能走

`/__serein/memory/*`、`/__serein/live/*` 这些路径是给网页前端用的。它们在 `web/vite.config.mjs` 里以 Node 中间件的形式实现，token 是 Node 进程代持的（`process.env.SEREIN_MEMORY_TOKEN`）。

这些中间件**自己不校验身份**，只检查两件事：

- `Content-Type` 以 `application/json` 开头
- 带 origin 时，origin 的 host 必须跟请求的 host 相同

也就是说：只要知道 URL，谁都能读写记忆。网页之所以安全，是因为外面那层 Caddy basicauth 挡住了。

App 要是走这条路，等于把后门开给任何拿到地址的人。

### 正确做法

`gateway.mjs` 里现在有一个 `bearerPaths`，是**精确匹配**的 Set，没有前缀规则：

```js
const bearerPaths = new Set(['/v1/models', '/v1/chat/completions',
  '/api/hook/recall', '/v1/host/deliveries',
  '/v1/atlas', '/serein/v1/atlas']);
```

需要改两处：

1. **gateway.mjs**：加前缀判定 —— 路径以 `/serein/api/` 开头时视为 `chat` 通道（要求 Bearer、转发给 core）。现有逻辑已经会剥 `/serein` 前缀，让它进 chat 分支即可。
2. **Caddy**：把 `/serein/api/*` 从站点 basicauth 放行，做法参考现有的 `@noserein` 规则。

改完之后 App 只需要：`https://linmiu.moe/serein/api/...` + 一个 `Authorization: Bearer <token>`。

### 一个边界

`/serein/mcp` 已经是 Bearer 通道（单独判 `mcp`）。别跟它混——那是给模型调工具用的 SSE / JSON-RPC，不适合 App 的列表页。

---

## 二、token 怎么进 App —— 选「手动粘贴」

跟 SSH 那套共用加密：复用 `SshCredentialCipher` 的写法（AES-256-GCM，AndroidKeyStore），别名换一个，比如 `serein_token_v1`。

理由：账号换 token 要在后端加登录接口，为一个自用 App 不值；而粘贴一次的成本几乎为零。

token 来源：服务器上 `docker exec <gateway容器> cat /secrets/api-token`。

---

## 三、接口样例（真实响应，字段原样）

### 3.1 记忆列表

```
GET /serein/api/buckets/light?limit=1&include_archive=0
Authorization: Bearer <token>
```

```json
{
  "buckets": [
    {
      "canonical_domain": "relationship",
      "domain": ["relationship"],
      "date": "2026-07-25",
      "created": "2026-07-25T16:29:33+08:00",
      "object_kind": "scene",
      "name": "（标题在这里）",
      "id": "（文档 id）",
      "scene_cues": [],
      "legacy_id": "3410c14b88d7",
      "memory_value_source": "authored_scene",
      "tagged_entities": [
        {
          "key": "miu",
          "name": "miu",
          "supports": [
            {
              "kind": "memory_body",
              "quote": "今天和miu聊了很多很深的事。",
              "name_start": 28,
              "name_end": 31,
              "source_id": "body:scene_legacy_58a1eb456ddc29b0beb42a3c"
            }
          ]
        }
      ]
    }
  ],
  "count": 427,
  "offset": 0,
  "limit": 1,
  "include_archive": false
}
```

**这个接口不返回正文。** 只回元数据（`id` / `name` / `date` / `domain` / `scene_cues` / `tagged_entities`）。列表页够用，详情页不够。

### 3.2 日记

```
POST /serein/api/diaries/search
{"keyword": "", "limit": 1, "offset": 0}
```

```json
{
  "count": 84,
  "diaries": [
    {
      "id": 84,
      "date": "2026-11-27",
      "title": "明天有一碗面",
      "content": "今天她说要出门了。…",
      "author": "ai",
      "emotion_tags": [],
      "entry_type": "diary",
      "visibility": "active",
      "unlock_at": "",
      "revision": 1,
      "source_id": "",
      "metadata": {},
      "locked": false,
      "body_available": true,
      "comments": [],
      "created_at": "2026-11-27T21:52:32+08:00",
      "updated_at": "2026-11-27T21:52:32+08:00"
    }
  ]
}
```

---

## 四、重要提醒：列表和详情是两个模型

`buckets/light` 只回元数据，**没有正文**。正文有两条路：

| 用途 | 走哪 |
|---|---|
| App 详情页读一张 Scene | MCP 工具 `read_memory`（`memory_type: "scene"`），网页侧对应 `/__serein/memory/read-scene` |
| 一次性拉全量含正文 | `POST /api/serein/memory-projection`（489 条很大，慎用） |

**别指望一个接口吃全套。** DTO 拆成两个：

- `SceneListItem`（轻，列表用）
- `SceneDetail`（含正文 + evidence + 注脚 + 收藏）

### 另一个坑

`documents` 表只有 `id / kind / revision / lifecycle / manual_surface / created_at / updated_at`，**正文不在这张表里**（在 `revisions`）。任何"直接查库"的写法都要 join —— 别自己拼 SQL，用接口。

---

## 五、日期字段的坑

- 日记的日期：数据库层列名是 **`day`**，API 返回是 **`date`**
- Scene 的日期在元数据里叫 `date`，创建时间是 `created`
- imports 那套是 UTC ISO，要转 +08:00

别用同一个字段名去套所有实体。
