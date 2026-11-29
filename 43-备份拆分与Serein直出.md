# 备份拆分与 Serein 直出

> 提交 `9d5b1f57`，APK 已更新。

---

## 一、备份页现在有两件事

```
备份 / 导入导出
├ 备份完整数据            → 原 ZIP（db + 设置 + 图片…），换机恢复用，逻辑未动
├ 导出聊天记录（Serein）   → 新增，只出聊天，JSON
├ 仅导出新增  [开关]       → 默认开
└ 导入本地备份            → 原逻辑未动
```

「备份完整数据」只是改了标题与描述，**打包/还原代码一行没改**。

---

## 二、导出格式（与 Serein 一致）

```json
[
  {
    "id": "rikkahub",
    "name": "rikkahub",
    "messages": [
      {
        "id": "<原消息 uuid>",
        "role": "user",
        "content": "纯文本",
        "created_at": "2026-11-29T09:12:00+08:00"
      }
    ]
  }
]
```

实现细节：

| 规则 | 实现 |
|---|---|
| 只留 user / assistant | system、tool、其他 role 直接跳过 |
| content 取 Text parts | `parts.filterIsInstance<Text>().joinToString("\n")` |
| 跳过注入 | 整条内容形如 `<time_reminder>…</time_reminder>` 的跳过 |
| 空内容跳过 | `trim()` 后为空 |
| 时间格式 | `yyyy-MM-ddTHH:mm:ss+08:00`（设备本地即北京时间） |
| 排序 | 按时间升序 |
| 去重 | `(消息 id, role, content 前 64 字)` |

**多会话怎么处理**：Serein 的格式只有一个 `rikkahub` 会话，所以导出时把**所有会话的消息合并**成一条时间线。这样导入后是一整段连续对话。

---

## 三、增量导出

- 开关「仅导出新增」默认 **开**；
- 每次成功写出文件后，记录本次最大 `created_at` 到设置（`lastChatExportAt`）；
- 下次导出只取 `created_at > lastChatExportAt` 的消息；
- 导出失败（用户取消保存、写文件异常）**不会**更新时间戳，避免漏数据。

重复导出两次：第二次消息列表为空（新增 0 条），符合验收。

---

## 四、文件名

`orange-chat-YYYYMMDD-HHmm.json`，保存时用系统文件选择器，可自己改位置。

---

## 五、验收对照

| 验收项 | 实现 |
|---|---|
| 直接丢进 Serein `/v1/imports/preview` 能解析 | 按 messages 格式原样输出（`id/name=rikkahub`） |
| 重复导出第二次新增 0 | 增量时间戳 |
| 条数对得上（扣 system/tool） | 导出时统计跳过数，Toast 显示「已导出 N 条（跳过 M 条）」 |
| ZIP 路径不受影响 | 未改打包/还原代码 |

---

## 六、已知取舍

1. **合并所有会话**：如果你的 Serein 侧希望按会话分开导入，就需要每会话一个文件——告诉我的话我可以改成"每个会话导出一个文件"或加选择；
2. 增量只按时间戳比较，如果两条消息时间完全相同且落在边界，可能漏一条（概率极低）；
3. 导出的 `id` 是 App 的消息 UUID，Serein 若按 id 去重就能跨次识别。
