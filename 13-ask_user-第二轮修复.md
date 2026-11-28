# ask_user 第二轮：返回协议稳定性修复

> 输入：你的实测清单（P0×2、P1×2、P2×3）以及"已验收勿回退"8 项。
> 结论：**7 条全部处理**，其中 P0-1 是真正的崩溃源（返回形状不稳定）。

---

## P0

### 1. 取消分支返回结构缺键 ✅

**原因**：取消走了一个独立的 early-return，只塞了 `cancelled` + `answers` 两个键。这正是"形状不稳定"的典型——调用方 `r.unanswered.map(...)` 直接 TypeError。

**修法**：抽出**唯一的组装入口** `buildAnswerPayload(cancelled, timeout)`，提交/取消/超时三条路径全部复用，只改参数：

| 场景 | 返回 |
|---|---|
| 提交 | `{"cancelled":false,"answered":true,"answers":{...},"unanswered":[...]}` |
| 取消（无内容） | `{"cancelled":true,"answered":false,"answers":{},"unanswered":["q1","q2"]}` |
| 取消（有内容，确认后） | 同上（`answers` 仍为 `{}`，语义就是全量作废） |
| 超时 | 同上，另加 `"reason":"timeout"` |
| 参数非法 | 同上，另加 `"error":"duplicate_question_id"` |

**键永不为空**：`cancelled` / `answered` / `answers` / `unanswered` 四个键在任何分支都存在。

### 2. 取消无二次确认 ✅

- `answeredCount() == 0` → 直接取消（不多一步）；
- `answeredCount() > 0` → 弹 `AlertDialog`：**「已填写 N 题，取消后这些答案都会作废，且无法恢复。」**，按钮为「放弃 / 继续作答」。

---

## P1

### 3. 无超时 ✅（含一条重要限制）

- 新增工具参数 `timeout_seconds`：默认 **600**，范围 **30~3600**；
- 表单在 `LaunchedEffect(toolCallId, isPending)` 里计时，到点自动返回 `{"cancelled":true,"reason":"timeout",...}`；
- 一旦被回答，`isPending` 变化会取消计时器，不会重复触发。

**限制（必须写清）**：这个计时器活在 UI 协程里。**如果应用被系统杀掉、或长时间在后台被冻结，计时不会触发**。所以调用方仍然应该自设超时兜底——这次没有把"绝对可靠的服务端超时"做出来，因为那需要在 ChatService 的生成会话里挂定时器（属于队列状态机改动），建议单独立项。

### 4. 错误类型未区分 ✅

拆成三类，且保留详细原因：

| 场景 | 返回 |
|---|---|
| 参数非法（未展示给用户） | `{"error":"validation_error","reason":"question id 重复（dup1）...","hint":"参数未通过校验，未展示给用户；修正后重试。"}` |
| 用户主动拒绝 | `{"error":"user_denied","reason":"用户填的理由"}` |
| 用户点取消 | `{"cancelled":true,"answered":false,...}` |

实现方式：`ToolApprovalState.Denied` 的 reason 加内部前缀 `validation_error: `，在生成循环里识别前缀后分流。**前缀不会漏给模型**（已剥离）。

---

## P2（行为正确，补进描述）

### 5. 重名选项的返回格式 ✅（选方案一）

工具描述新增：

> When an option label appears more than once in a question, the returned label is `"label (#index)"` (1-based) so the choice can still be identified.

没有重名时不加后缀（保持 `"基线B"` 这种干净值）。**结构化 `{label,index}` 方案暂未采用**：那会让 single/multi 的值类型从 string/array 变成 object，对模型更不友好；如果以后你确实需要机器可比的返回值，再改。

### 6. text 不 trim ✅

描述新增：

> Text answers are returned verbatim (NOT trimmed) — trim them yourself if needed.

与校验侧（`isBlank()`）的差异是刻意的：校验用 trim 判"是否作答"，输出保留原文以免破坏用户有意的排版。

### 7. 取消丢弃已答数据 ✅

描述新增：

> Cancelling discards all entered answers; there is no partial result.

配合 P0-2 的二次确认，误触成本已经很低。

---

## 已验收项：无回退

| 项 | 本次是否触碰 |
|---|---|
| 重复 id 执行前硬拒 | 未改判定逻辑，只改了报错包装 |
| 多选数组 / 顺序 | 未改 |
| `required:false` 可跳过 | 未改 |
| 无 options 回落文本 | 未改 |
| 纯空白校验 | 未改（仍 `isBlank()`） |
| 取消立即返回 | 未改（仍立即，只是加了确认） |

---

## 仍开放的两件事（需要你决策）

1. **B6：表单挂着时用户直接发新消息**——目前语义未定义（排队 / 顶掉 / 挂起）。要彻底解决得改 `ChatService` 的会话队列，建议单独立项；
2. **服务端级超时**（应用被杀也能触发）——同上，属于队列状态机改造。

---

## 改动文件

| 文件 | 改动 |
|---|---|
| `ui/components/message/ChatMessageTools.kt` | 统一 `buildAnswerPayload`；取消二次确认；`timeout_seconds` 计时；`LaunchedEffect` 导入 |
| `data/ai/tools/LocalTools.kt` | 新增 `timeout_seconds` 参数；描述补 4 条语义（重名后缀 / text 原文 / 取消丢弃 / 超时） |
| `data/ai/GenerationHandler.kt` | `validation_error` 前缀常量；Denied 分支按前缀分流成 `validation_error` / `user_denied` |
