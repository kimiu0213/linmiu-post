# 99-旧 MCP 工具名兼容 + 清日志二次确认

## 1. 旧 MCP 工具名仍报 not found

现象：MCP 设置里已经没有旧的世界之窗服务器，但 AI 仍调用 `mcp_<hex>_window_*` 的名字并报 `Tool ... not found`。

原因：这些名字来自**历史消息**（以前 AI 调过旧 MCP），模型看到对话上下文里的旧工具名后会继续照着用；当前注册的只有本地的 `window_*`。

修复：工具解析增加别名回退：

```kotlin
toolsInternal.find { def ->
    def.name.startsWith("window_") && (
        ToolNaming.toDisplayName(tool.toolName) == def.name ||
        tool.toolName.endsWith("_${def.name}")
    )
}
```

- `mcp_<hex>_window_list` → `window_list`
- 其它 `*_window_read` 之类的旧名也能匹配；
- 只在找不到精确工具名时回退，正常调用不受影响。

## 2. 清空应用日志加二次确认

设置 → 通用设置 → 日志文件 → 清空应用日志：

- 点击先弹确认框「清空应用日志？会清掉本地 app.log，无法恢复」；
- 确认后才清空并提示；
- 取消则不动。

## 备注

- MCP 配置的一次性清理迁移仍在（移除名称/URL 含 haven/世界之窗的服务器）；
- 如果 AI 还报错，请把实际 toolName 发我或导日志。
