# 首次从 Serein 原文层回填统计

> 提交 `0bfe9642`，APK 已更新。

---

## 一、为什么需要回填

本地统计表只覆盖「现存消息」——压缩会把原文删掉，被压掉的日期在本地就是空的。

Serein 的原文层有完整历史（`/api/search-raw`），所以首次启动时补一遍。

---

## 二、回填怎么跑

触发：**首次启动自动**（`statsSereinBackfilled == false` 且 Serein 已启用）。

流程：

1. **找最早的一天**：用「直到某天之前有没有任意原文」做单调二分，约 12 次请求定位起点；
2. **按天拉取**：从最早一天到**昨天**，每天一次 `POST /api/search-raw`（`limit=100`）；
   - 某天满 100 条就拆成 4 个 6 小时窗口再拉，避免截断；
3. **只补空日期**：统计表里已有记录的日期跳过（避免和本地增量重复计数）；
4. 跳过今天（今天的消息由本地增量负责）；
5. 完成后写 `statsSereinBackfilled = true`。

失败处理：记录尝试时间，**12 小时后**再试。

---

## 三、开销

- 请求数 ≈ 历史天数（每天 1 次，部分天 4 次）；
- 若你的原文层有 1~2 年，大约 300~700 次请求，后台跑几分钟；
- 每次请求之间 sleep 40ms，避免打爆 Serein；
- 全程在启动的 LaunchedEffect 里异步执行，**不阻塞 UI**。

logcat 关键字：

```
CompanionStats: backfill from Serein: <最早日期> .. <昨天>
CompanionStats: backfill done: N messages
```

---

## 四、口径与限制

- 只统计 `user` / `assistant` 的原文；
- 只处理陪伴助手（Serein 原文没有助手维度，统一归到陪伴）；
- 与本地重叠的日期**跳过**，所以个别"部分压缩"的日子可能略少算（宁可少算不重复）；
- 如果 Serein 里混有别的来源（比如其他客户端的原文），也会被算进来——目前没有 source 过滤，需要的话我加。

---

## 五、验证

1. 装新版 → 打开 App（确保 Serein 已启用、token 有效）；
2. logcat 先看到 `backfill from Serein: ...`，几分钟后 `backfill done: N messages`；
3. 用备份导出 DB（或等 UI 做好）查 `companion_stats_day`：应出现早于本地消息的日期；
4. 再次重启 → 不应该再回填（flag 已置位）。

---

## 六、后续

- UI 做好后可以显示回填进度/结果；
- 想过滤来源的话，给 `searchRaw` 加 `source` 参数即可；
- 如果嫌首次请求多，可以改成「只回填最近 N 个月」。
