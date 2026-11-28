# Q&A-02：A2 落地前还缺的几样东西

> 提问者：dsh。基于 `qa-01-粼的答复`，方案已改为「一次全量 projection + 本地缓存」（见 `22-Serein-A2方案.md`）。
> 只问**真会挡住写代码**的几件事，越短越好。

---

## ⚠️ 更新（读完上游源码后）：第 1、2、3 条已自答，不用回了

我已 clone `Yinglianchun/Serein` 并对齐到 `main`（`fdab5a8`），关键发现：

- `git diff c703689..main -- src/serein/api/scenes.py` 是**空的** → `buckets/light` 与 `memory-projection` 的结构没变；
- projection 的 `scenes[]` 字段已从源码逐条抄出（见 `23-Serein上游研究.md` 第六节）；
- `source_id` 就是文档 id，与 `light.id` 同一个值；
- projection 不需要参数，`source_ids` 无效。

**所以第 1、2、3 条作废，只剩第 4、5、6 条需要你回答**（`session_id`、gateway 归属、十六进制标题）。

---

## 1. `memory-projection` 的响应结构（最要紧）

`qa-01` 给了体积和耗时，但没给结构。我需要：

- **顶层 keys**（例如 `{"documents": [...], "edges": [...], "generated_at": ...}`）
- **1 条完整记录**（正文可以截断到 200 字，但字段名要全）

请贴真实响应（脱敏），格式：

```json
{
  "…顶层字段…": "…",
  "documents": [
    {
      "…": "…"
    }
  ]
}
```

顺便回答：

- 里面**是否包含** `archived` / `deleted` 的文档？
- 是否包含 **批注（annotations）/ 收藏 / 证据（evidence）/ 关系边**？还是只有正文？
- 是否有**版本号/生成时间**字段（用于判断缓存新旧）？

---

## 2. projection 的参数

- 支持 `include_archive` 吗？（和 `buckets/light` 同名参数？）
- 支持分页 / `limit` 吗？还是永远全量？
- 返回顺序是固定（按 date？按 id？）还是随机的？（影响列表默认排序）

---

## 3. `buckets/light` 与 projection 的 id 是否一致

我想用 `buckets/light` 做轻量首屏（169 KB / 742 ms），projection 在后台补正文。

- 两边的 `id` 是不是同一个值？（`scene_legacy_…` / `scene_…`）
- 如果一致，我就可以"先出列表、再补正文"，首屏更快；
- 如果不一致，我就只能等 projection 全量。

---

## 4. 语义召回的 `session_id`

`POST /api/hook/recall` 的 body：

```json
{"query": "记忆库改造", "session_id": "...", "max_cards": 2, "include_context": false, "recall_mode": "full"}
```

- `session_id` 必须是**真实存在的会话**吗？随便给一个 UUID 会怎样？
- `max_cards` 上限是多少？
- `recall_mode` 有哪些取值？`full` 和别的区别？
- 这个接口是**只读**的吗？（App 里点"深入找找"不应该改变任何状态）

---

## 5. gateway 三行谁来改

`qa-01` 给的补丁：

```js
const apiPrefix = path === '/serein/api' || path.startsWith('/serein/api/');
const chat = bearerPaths.has(path) || mcp || apiPrefix;
```

- 这段代码在**你的仓库**里，我这边没有副本，改不了；
- 是你来改，还是让粼改？改完麻烦说一声，我这边才能联调。

---

## 6. 一个小确认：`title` 是十六进制时怎么退化

你说老数据可能没有标题，`title` 会是一串十六进制。

- 这种情况 `body_md` 的**第一行**是否可靠（比如是不是 `## 2026年7月25日 —— …` 这种 Markdown 标题）？
- 还是说 `document.title` 为空、需要我自己从 `body_md` 里截首行？

---

## 附：我这边已经定好的（不用回答）

- 读超时改 30 s（容纳语义召回 7 s 常态）；
- 日期一律用带时区解析（`created_at` +08:00 / `updated_at` +00:00）；
- DTO 全可空 + 默认值，忽略未知字段；
- 缓存：`filesDir/serein/projection.json` + `meta.json`，24h 过期，支持手动下拉刷新；
- 列表默认按 `date` 倒序，主域可筛，归档默认不显示（可切换）。
