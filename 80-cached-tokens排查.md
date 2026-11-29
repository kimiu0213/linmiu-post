# cached tokens 排查

> 提交 `3052dc25`，APK 已更新。

---

## 一、这个数字是什么

每条 AI 消息下方的 `207.5k tokens (15.2k cached)` 来自**这一条回复的请求用量**：

| 字段 | 含义 |
|---|---|
| `promptTokens` | 本次请求发出去的输入 token 数（上下文 + 工具定义 + 注入） |
| `completionTokens` | 本次回复生成 |
| `cachedTokens` | 本次请求里**命中前缀缓存**的输入 token 数 |

所以：

- `207.5k tokens` **不是累计**，是这一轮的上下文大小——随着对话增长会变大，正常；
- `cached` 是服务端告诉我们的"这轮命中了多少缓存"，不是 App 算的。

---

## 二、我查到的问题

`parseTokenUsage` 之前只认 OpenAI 的字段：

```kotlin
prompt_tokens_details.cached_tokens
```

但 **DeepSeek 兼容接口**返回的是：

```json
"usage": {
  "prompt_cache_hit_tokens": 15200,
  "prompt_cache_miss_tokens": ...
}
```

这两个字段我们之前没读。如果你的模型走的是 DeepSeek 风格接口，`cachedTokens` 会一直是 0（或只在某些响应里取到旧值）。

**已修**：现在按顺序回退：

```
prompt_tokens_details.cached_tokens
→ prompt_cache_hit_tokens
→ cache_read_input_tokens
```

Response API 那条路径也加了同样的兜底。

---

## 三、为什么可能"一直是 15.2k"

如果修复后每次回复的 `cached` 仍然固定在 15.2k，那不是显示问题，而是**前缀缓存只命中了前 15.2k**。常见原因：

1. **系统提示词每轮都在变**（比如模板里注入了当前时间/日期）→ 前缀从第一段就失效；
2. 历史里某条消息内容被修改（重新生成/编辑）；
3. 注入内容放在了历史之前；
4. 服务端本身只缓存部分前缀（某些聚合平台的行为）。

我们这边的注入（记忆/情绪）是放在**最后一条用户消息之前**的，正常应该保持前缀稳定。所以先看修复后的数据，再看日志。

---

## 四、我加了日志，方便定位

每轮回复完成后会写一条：

```
I/Usage: prompt=207512 cached=15200 completion=...
```

在设置 → 日志文件 → 导出应用日志里能看到。

**你可以这样确认**：

1. 装新版，聊 3~4 轮；
2. 导出应用日志；
3. 看 `Usage` 行：
   - 如果 `cached` 随 prompt 增长 → 修好了；
   - 如果 `cached` 固定、`prompt` 涨 → 前缀被破坏或平台只报部分命中，我再看系统提示词模板；
   - 如果 `cached` 一直是 0 → 该平台根本不返回缓存字段。

---

## 五、备注

- 显示本身没有聚合错误（就是读 `message.usage`）；
- 如果你希望把这条 nerd line 改成"本轮 + 累计"两行，我可以加；
- 207.5k 上下文已经偏大，注意模型上限。
