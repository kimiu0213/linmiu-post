# ask_user 健壮性修复报告

> 起因：实测清单（A1~A5）、待验证项（B1~B7）、建议项（C）。
> 结论：A1~A5 全部修掉；B1/B5 顺手修；其余 B 项给出验证结论或明确不改的理由。
> 提交：见文末。

---

## 一、根因：三个"字符串化"的坏习惯

原实现把结构化数据塞进字符串：

| 坏习惯 | 后果 |
|---|---|
| 用 `id` 当对象键 | 重复 id 后写覆盖先写，**静默丢答案**（A1） |
| 用选项**文字**当状态键 | 同名选项绑死，无法区分点的是第几个（A3） |
| 多选答案 `joinToString(", ")` | 选项含 `", "` 就无法还原，顺序还跟着点击走（A2） |

这次不是打补丁，而是把协议换成**下标 + JSON 数组**。

---

## 二、逐条结果

### A. 已确认的问题

| # | 结论 | 具体改动 |
|---|---|---|
| **A1** 重复 id 静默覆盖 | ✅ 修 | ① `GenerationHandler` 在进入交互前校验 `ask_user` 入参，id 缺失/重复 → **直接标记 `Denied(原因)`**，不给用户答，模型立刻收到「id 重复，答案会互相覆盖」；② UI 侧检测到重复 id 时显示红字并禁用提交（双保险） |
| **A2** 多选逗号拼接 | ✅ 修 | 多选返回值改为 **JSON 数组**：`"answers": {"q3": ["a", "b"]}`；顺序按**选项原始下标排序**，不再跟点击顺序 |
| **A3** 文字当键 | ✅ 修 | 状态全部改成 `题下标 -> 选项下标`（`singleChoice` / `multiChoice` / `textAnswers`）；同题内文字重复时返回值加下标消歧：`重复项 (#2)` |
| **A4** 不 trim / 空白绕过必答 | ✅ 修 | 必答校验用 `isBlank()`（等价于 trim 后判空）；**返回值仍保留原文**（无损），只在"是否算答过"上用 trim |
| **A5** 全必答无出口 | ✅ 修 | ① 每题新增 `required: Boolean = true`，`required=false` 的题可以跳过；② 表单底部新增 **「取消」** 按钮，返回 `{"cancelled": true}`，调用方立即拿到结果而不是干等；③ 单选/多选没有 `options` 时**降级为文本输入**，不会出现"无框可选、永远提交不了" |

### B. 待验证项

| # | 结论 | 说明 |
|---|---|---|
| **B1** `options: []` + single | ✅ 已修 | 降级为文本输入框；不会崩溃、不会死锁提交 |
| **B2** 一次 12 题 | ⚠️ 未验证 | 问答卡片在 `ChainOfThought` 内部，随聊天列表滚动；未实测超长表单的提交按钮可达性。若你测到顶出屏幕，我给表单加"内部滚动 + 固定底部按钮" |
| **B3** 空/超长题干 | ⚠️ 未验证 | 题干没有 `maxLines`，超长会撑高卡片（不裁切）。空题干会渲染成空白行，不影响提交 |
| **B4** 单选只有 1 个选项 | ⚠️ 未验证 | 目前仍需手动点一下，不会自动选中。**故意不自动选**：自动选中容易让人以为"已经答过" |
| **B5** `id` 含空格/点号/方括号 | ✅ 已修 | 状态不再用 id 当键，id 只作为输出 JSON 的对象键，任意字符合法 |
| **B6** 用户无视表单直接发消息 | ⚠️ **仍是开放风险** | 未改动 `ChatService` 的队列语义。缓解手段是新增的「取消」；但要彻底解决，需要在发送新消息时把挂起的表单标记为 `cancelled` 并回填，这属于队列状态机改动，建议单独立项 |
| **B7** 多选一题不选就提交 | ✅ 已修 | `required=false` 时放行为**空数组 `[]`**；`required=true` 时提交按钮禁用 |

### C. 建议项

| 建议 | 采纳情况 |
|---|---|
| `selection_type` 与 `options` 一致性校验 | ✅ 部分采纳：single/multi 无 options → 降级为 text（不报错，因为报错会让整次调用作废）；text 带 options → 视为"快捷填入"，仍允许自由输入 |
| 空答案统一用 `null` | ✅ 采纳：single/text 未答 → `null`；multi 未选 → `[]`（数组语义下 `[]` 比 `null` 更自洽） |
| 增加 `answered` 元信息 | ✅ 采纳：返回体固定带 `answered` / `unanswered` / `cancelled` |

---

## 三、新的返回协议（破坏性变更）

```json
{
  "answered": true,
  "cancelled": false,
  "answers": {
    "q_text":  "原文，含前后空格与换行",
    "q_single": "选项A",
    "q_single_skipped": null,
    "q_multi": ["选项A", "选项C"],
    "q_multi_empty": []
  },
  "unanswered": ["q_single_skipped"]
}
```

- **text** → 字符串（原文无损）
- **single** → 字符串；未答/跳过 → `null`
- **multi** → **字符串数组**，按选项顺序；未选 → `[]`
- **取消** → `{"cancelled": true, "answers": {}}`
- **参数非法**（如 id 重复）→ 不进入交互，模型收到 `Tool execution denied ... 原因`

> 这是**破坏性变更**：老会话里模型可能按旧格式（逗号拼接）理解。因为 `ask_user` 的返回值只进对话上下文、不落结构化存储，影响仅限于"旧对话继续聊"时的措辞，不会崩。

---

## 四、代码改动

| 文件 | 改动 |
|---|---|
| `data/ai/GenerationHandler.kt` | ask_user 归类为 HITL-only；入参非法 → `Denied(原因)`；新增 `askUserArgsProblem()` 校验函数 |
| `data/ai/tools/LocalTools.kt` | 工具描述写明 id 唯一/multi 返回数组/cancelled 语义；schema 增加 `required`；execute 不再抛异常 |
| `ui/components/message/ChatMessageTools.kt` | `AskUserToolStep` 重写：下标状态、数组返回、取消按钮、降级文本、重复 id 提示；新增 `answersDisplayText()` 兼容字符串/数组/null |

---

## 五、回归：schema 层级错误（已修，`2276b464`）

改完第一版后实测报错：

```
for function 'ask_user': ... "required" ... is not of type array
```

**原因**：给「每题可选必答」新加的 `required`（boolean）被插进了 `selection_type` 的属性 schema 里。
JSON Schema 规定：**属性 schema 里的 `required` 必须是字符串数组**，放 boolean 会被服务端判非法——所以是请求阶段就被拒了，App 没崩、也没进交互。

**修复**：把 `required` 移到 question 的 `properties` 层级：

```jsonc
{
  "type": "object",
  "properties": {
    "id": {...}, "question": {...}, "options": {...}, "selection_type": {...},
    "required": { "type": "boolean", "description": "Whether an answer is required. Default true." }
  },
  "required": ["id", "question"]        // ← 这个 required 是数组，正确
}
```

**教训**：`required` 在 JSON Schema 里有两副面孔（数组 / boolean 属性名），一旦层级放错，报错信息很晦涩（只说 "is not of type array"，不说是哪一层）。以后改 schema 我会先逐层对一遍。

---

## 六、建议你重点复测的三条

1. **A1 回归**：让 AI 用重复 id 出题 → 应在**出题前**就失败，模型收到"id 重复"，而不是让你答完再丢；
2. **B7 回归**：一题多选不选、另一题必答 → 提交按钮应禁用；把该题设为可选（`required=false`）后应放行并返回 `[]`；
3. **B6 观察**：表单挂着时直接发新消息，看是排队、还是被顶掉——这条决定要不要给调用方加超时。
