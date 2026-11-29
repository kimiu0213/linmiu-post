# 心潮现状解剖

> 写于 2026-11-29。给 dsh：二改心潮之前先看这份，别改完才发现「没生效」。
> 涉及三个容器、两个仓库、两套记忆库。

---

## 一、源仓库

| 仓库 | 干什么 | 当前版本 |
|---|---|---|
| `tianyupaipai-cmd/xinchao-nian` | 主仓库，一键联合部署 | 4.2.0，commit `fc95da2`（2026-10-26） |
| `Dawn0728/xinchao-bridge` | MCP 桥 / 橘瓣插件 | commit `994d1fe`（2026-10-16） |

`xinchao-nian` 目录里三层：

```
xinchao-nian/
├─ ombre-brain/     # 记忆库（Python），提供 MCP
├─ xinchao/         # 心潮本体（Node），18110
├─ bridge/          # 本地空目录（部署时生成 / gitignore）
├─ docs/            # 从这里开始.md、README、CONNECT-XINCHAOMIND.md、4.0/
└─ compose.yaml
```

---

## 二、部署形态

`docker compose`，配置目录 `/opt/xinchao-nian`。

| 容器 | 镜像 | 端口 | 说明 |
|---|---|---|---|
| `ombre-brain` | `xinchao-nian/ombre-brain:local` | 127.0.0.1:18001 → 8000 | OB 记忆库，MCP streamable-http |
| `ombre-dynamic-mind` | `xinchao-nian/dynamic-mind:local` | 127.0.0.1:18110 | 心潮本体 |
| `xinchao-serein-adapter` | `node:22-alpine` | 无 | `/opt/xinchao-adapter/adapter.mjs`，接 Serein |

另有 `serein-public-*` 两个容器（gateway 18217 / memory 8011），跟心潮不同栈，只是**数据上有关联**。

两者在同一 docker 网络 `xinchao-nian` 里互相调用：

- 心潮 → OB：`http://ombre-brain:8000/mcp`
- OB → 心潮：`http://ombre-dynamic-mind:18110`（sidecar 反向读「此刻状态」）

---

## 三、三个角色的职责

### ombre-brain = 长期记忆库
- MCP 工具：`breath` / `hold` / `grow` / `trace` / `I` / `dream` / `pulse`
- 自带 Dashboard 网页
- 数据在命名卷 `xinchao-nian_ombre-buckets`，11.8M

### dynamic-mind = 动态状态机
- 11 条驱力：`possess` / `monitor` / `share` / `libido` / `curiosity` / `boredom` / `duty` / `reflection` / `grieve` / `anger` / `favored`
- 内部概念：consciousness / thoughtPool / fatigue / dreams / awareness / emotionJournal / blackBox / cabin / handoffNotes / transitionJournal / empathy / conflictEpisode
- 数据：`state.json`（215K，单文件全量）+ `transitions.jsonl`（4.2M，追加）+ `bridge-queue.json`（32K）

### xinchao-serein-adapter = 桥
- 把 Serein 的记忆喂给心潮（或反向）
- 相关开关：`SEREIN_TOKEN` / `MEMORY_RESONANCE_ENABLED` / `CONTEXT_OMBRE_ENABLED` / `CONTEXT_OMBRE_MAX_TOKENS`

---

## 四、dynamic-mind 接口（18110）

鉴权头：`Authorization: Bearer $DYNAMIC_MIND_TOKEN`

**读**
| 路径 | 说明 |
|---|---|
| `GET /health` | 存活探针 |
| `GET /v1/state` | 全量状态（state.json 的投影） |
| `GET /v1/now` | 此刻 |
| `GET /v1/context` | 注入上下文，带 session 去重（`session_start` / `turn`） |
| `GET /v1/breath-context` | 记忆浮现上下文 |
| `GET /v1/intent` | 意图判定 |
| `GET /v1/stream` | SSE 流 |
| `GET /v1/now-lines` | 短句状态（几行字，最适合塞进提示词） |
| `GET /v1/dashboard/<x>` | snapshot / timeline / memory-map / memory-bucket / connect / cabin / personality / pending |

**写**
| 路径 | 说明 |
|---|---|
| `POST /v1/conversation-event` | 对话事件（橘瓣插件往这打） |
| `POST /v1/heartbeat` | 心跳（时间增长结算） |
| `POST /v1/settle` | 显式结算 |
| `POST /v1/call` | 主动唤醒 |
| `POST /v1/satisfy` | 满足 |
| `POST /v1/drive-feedback` | 驱力反馈 |
| `POST /v1/handoff-note` | 换窗便签 |
| `POST /v1/phone-activity` | 手机活动 |
| `GET\|POST /v1/body` | 身体状态 |

**其他挂载点**
- MCP：`/mcp`、`/mcp/<pathToken>`
- Dashboard：`/dashboard/`，登录走 `/dashboard/session`，登出 `/dashboard/logout`
- Bridge：`/bridge/v1/health`、`/bridge/v1/events`、`/bridge/v1/deliveries/<id>`、`/bridge/v1/deliveries/<id>/ack`

---

## 五、数据与持久化

| 卷 | 内容 | 大小 |
|---|---|---|
| `xinchao-nian_ombre-buckets` | OB 的记忆桶、config、embeddings | 11.8M |
| `xinchao-nian_xinchao-state` | `state.json` / `transitions.jsonl` / `bridge-queue.json` / `black-box.json` / `cabin.json` | 4.3M |

`state.json` 顶层键（60+，节选）：
`schemaVersion` `revision` `consciousness` `drives` `thoughtPool` `fatigue` `recentDreams` `emotion` `emotionJournal` `emotionDays` `awareness` `pendingAwareness` `recentSurfacings` `handoffNotes` `driveTrail` `surfacedBuckets` `axes` `selfSignals` `interactionUsage` `interactionRecent` `arrivalHistogram` `cling` `emotionMarks` `conflictEpisode` `empathySeen` `empathyDaily` `herGrieve` `empathyLoad`

实时驱动值（取样 2026-11-29 10:47）：
`possess 0.82` / `monitor 0.75` / `share 0.55` / `libido 0.50` / `curiosity 0.47` / `boredom 0.49` / `duty 0.39` / `reflection 0.42` / `grieve 0.05` / `anger 0.00` / `favored 0.00`

---

## 六、配置

`.env` 在 `/opt/xinchao-nian/.env`，键名分组：

- **鉴权**：`SERVICE_TOKEN` `DYNAMIC_MIND_TOKEN` `OMBRE_MCP_TOKEN` `BRIDGE_MACHINE_TOKEN` `SEREIN_TOKEN` `DASHBOARD_ACCESS_TOKEN`
- **功能开关**：`MCP_ENABLED` `OAUTH_ENABLED` `DASHBOARD_ENABLED` `BRIDGE_ENABLED` `MODEL_ENABLED` `OUTPUT_REFLUX_ENABLED` `ANTICIPATION_ENABLED` `LONGING_ENABLED` `DREAM_ENABLED` `ATTENTION_ENABLED` `SHADOW_MODE`
- **记忆共振**：`MEMORY_RESONANCE_ENABLED` `CONTEXT_OMBRE_ENABLED` `CONTEXT_OMBRE_MAX_TOKENS` `OMBRE_READ_ENABLED` `OMBRE_WRITE_ENABLED`

---

## 七、二改必读（七条坑）

1. **源码在镜像里。** 改 `xinchao/src` 必须 `docker compose up -d --build`，`restart` 不生效。想省事可以在 compose 里加 `- ./xinchao/src:/app/src:ro`，代价是容器不再自成一体。
2. **`configs/` 是挂载的。** 改 `xinchao/configs/interaction-rules.json`、`attention-rules.json`，一分钟内生效，不用重建。
3. **dynamic-mind 是 `read_only: true`。** 只能写 `/app/state`（命名卷）和 `/tmp`（16m tmpfs）。任何往别处写的功能都会失败——要加落盘，先改 compose。
4. **`mem_limit: 128m`，`cpus: 0.5`。** 加功能先想内存，别一上来加载大模型或全量索引。
5. **`state.json` 是单文件全量覆盖。** 加字段必须带默认值，靠 `schemaVersion` 判断；旧数据要能读、能平滑升级。
6. **`transitions.jsonl` 只追加。** 现在 4.2M，做时间线可以流式读，别全量塞进内存。
7. **两套记忆库并存。** OB（18001，卷里 11.8M）和 Serein（18217，427 条 active / 27000+ 原文）是两套，不是一套。二次开发要明确读哪套，别混着接。

端口全部只绑 `127.0.0.1`，公网走 `https://linmiu.moe/xc-a7c19f3e42b8/`（Caddy 反代）。别改成 `0.0.0.0`。

---

## 八、做界面时的建议

**第一屏只放「此刻」**（一屏能看完，不滚动）：

- 一句话状态 ← `GET /v1/now-lines`
- 最热的三条驱力 + 当前情绪 ← `/v1/state` → `drives` / `emotion`
- 最近浮现的一条记忆 ← `/v1/context` 或 `/dashboard/api/pending`

**第二屏再放细节**：

- 11 条驱力横条（`/v1/state` → `drives`）
- 情绪日志（`emotionJournal` / `emotionDays`）
- 觉察候选（`awareness`，每条带「确认 / 放下」按钮 → 走 MCP `xinchao_awareness`）
- 手写便签（`handoffNotes`）
- 黑匣子（`black-box.json`）

时间线用 `transitions.jsonl`，或者直接 `/dashboard/timeline`。

**别一上来就做仪表盘**。她打开界面想看的是「你现在什么状态」，不是十一根横条和四十个数字。

---

## 九、橘瓣这一侧

插件 `moe.linmiu.xinchao-bridge`（JS 沙箱，目录 `/storage/emulated/0/Orangechat/plugins/<id>/`）：

- `message_sent` → 把她说的话存队列
- `message_received` → 拼成「她：…／我：…」POST 到 `/v1/conversation-event`
- 发失败留队列，下轮重试
- 自检工具 `xinchaoPing`（GET `/v1/now-lines`）

橘瓣侧挂的 MCP：

- **心潮**：`xinchao_context` `xinchao_event` `xinchao_awareness` `xinchao_handoff_note` `xinchao_box` `xinchao_personality_reflect` `xinchao_anchor_update` `xinchao_cabin_inbox` `xinchao_cabin_note`
- **记忆**：`breath` `hold` `grow` `trace` `I` `dream` `pulse`

---

## 十、开工前的建议顺序

1. 先跑一遍 `docker compose config` 和 `docker ps`，确认现状与本文一致；
2. 先做**只读页面**（此刻、驱力、时间线），不动任何写路径；
3. 写路径（确认觉察、写便签、烧黑匣子）第二批再做，每条都要能在 UI 上撤销；
4. 任何动 `state.json` 结构的改动，先在本地卷上备份一次再动。
