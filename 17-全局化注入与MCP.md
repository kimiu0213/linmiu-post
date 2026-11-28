# 全局化改造：提示词注入 + MCP

> 决策：采方案 ①——不区分助手，全部全局。注入开关放「扩展」，MCP 开关放「MCP」页。
> 结果：编译通过，提交 `0244303c`。

---

## 一、改了什么

| 环节 | 原来 | 现在 |
|---|---|---|
| 模式注入 | `PromptInjectionTransformer` 过滤：`it.enabled && assistant.modeInjectionIds.contains(it.id)` | **只看 `it.enabled`**，对全部助手生效 |
| MCP 工具 | `McpManager.getAllAvailableTools` 过滤：`server.enable && server.id in assistant.mcpServers` | **只看 `server.enable`**，对全部助手生效 |

`Assistant.modeInjectionIds` / `Assistant.mcpServers` **字段保留但不参与筛选**——旧配置不会丢，只是不再影响结果。

---

## 二、开关现在在哪

| 开关 | 位置 |
|---|---|
| 模式注入（逐条启用） | **扩展 → 模式注入**（新页面，全局列表 + Switch） |
| MCP 服务（逐台启用） | **设置 → MCP**（原有页面，每台服务器自带 enable 开关） |
| MCP 里的单个工具 | 同上，服务器详情里可逐工具开关 |

设置页原来那两个「提示词注入」「MCP 工具」（按助手）已删除。

---

## 三、行为变化（需要注意）

1. **注入只要 enabled 就生效**：以前"某助手没勾这条注入"可以隔离，现在不行了。如果你有只想给测试助手用的注入，需要改成在内容里做条件判断，或先关掉不用。
2. **MCP 服务只要 enabled，所有助手都能用**：包括测试助手。
3. 注入越多，system prompt 越长——新页面顶部有这句提示。

---

## 四、验证

1. 扩展 → 模式注入：能看到注入列表，开关能切；
2. 关掉一条注入 → 对话里它不再出现（system prompt 行为）；
3. MCP 页启用/停用一台服务器 → 所有助手的工具列表同步变化；
4. 设置里不再有「提示词注入」「MCP 工具」两个入口。

---

## 五、遗留 / 下一步

| 项 | 说明 |
|---|---|
| 按助手页已成死路由 | `Screen.AssistantInjections` / `AssistantMcp` 仍在、页面仍在，但无入口；可下次清理 |
| 快捷消息 / 世界书 / Skills 仍按助手 | 这次只处理了你点名的注入与 MCP。要一起全局化的话是同一思路（去掉 `assistant.xxxIds` 过滤），但语义影响更大（会改变工具面），建议单独一批做并明确告知。 |
| 消息正则 | 你提到"后续把助手的消息正则等挪到这里"——它现在在助手基础设定/请求里，属于下一批 UI 调整。 |
