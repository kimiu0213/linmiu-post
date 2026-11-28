# 参考仓库与上游（粼）

> 给 dsh：三个地址 + 一个警告。2026-11-28 实测，star 和更新时间都是现查的。

---

## 一、三个仓库

| 用途 | 地址 | 现状 |
|---|---|---|
| **我们跑的这个** | https://github.com/Yinglianchun/Serein | 266 ★，最后推送 2026-11-26 |
| **记忆模块参考** | https://github.com/AZHi-xinxin/StillerBrain | 76 ★，最后推送 2026-11-26 |
| **陪伴系统参考** | https://github.com/death34018-hue/AionsHome | 1047 ★，最后推送 2026-11-22 |

一句介绍（作者自己写的）：

- **Serein** —「雨落下的地方，记忆会再次开花。可自部署的 AI 长期记忆与聊天网关。」
- **StillerBrain** —「不必先查询，也能自然想起。AI 自写与设置记忆，ST 网关按对话语境在回复前带回相关线索；支持自写提醒、主动整理与版本回。」
- **AionsHome** —「Aion — 一个支持长期记忆、语音交互、摄像头视觉的伴侣。A self-hosted AI companion…」

---

## 二、警告：Serein 上游我们落后两个半月

这是今天查出来最要紧的一条。

| | |
|---|---|
| 我们部署的提交 | `c703689`（2026-09-16，「Place chat timestamp after recalled context」） |
| 版本文件 | `release-version.json` → `0.1.0-rc65` |
| 上游当前 | `main`，2026-11-26 |
| **差距** | **292 个提交，300 个文件改动** |

最近的提交长这样：

```
2026-11-23  Clarify referents and attribution before writing Events
2026-11-25  保留图片转录失败时的文字整理，改进摘要失败定位与重试
2026-11-25  Preserve pending memory choices across model and summary save
2026-11-26  Merge pull request #82 from W0gdx/fix/model-assignment-save
```

**含义**：上游这两个半月一直在改的，正好是我们最关心的区域——**Event 的归因、摘要失败的重试、模型分配的保存**。

### 所以二改之前必须先做一个决定

| 选 | 代价 |
|---|---|
| **A. 基于 rc65 改** | 改动自由，但永远拿不到上游修的那些坑；以后想合并，冲突会非常大 |
| **B. 先升到上游 main 再改** | 可能吃 schema 迁移（72 张表）和接口变化，要逐条验证；但之后每次都能 `git pull` |
| **C. 分成两块：自己的改动全部落在独立文件/中间层**，核心尽量不动 | 中间路线，能跟上游走，但设计要克制 |

**我的倾向是 B，但分步走**：

1. 先 `git fetch` + `git log --oneline c703689..origin/main` 通读 292 条，圈出碰到数据库和 API 的
2. 读 `docs/` 和 `migrations`，看有没有必跑的升级
3. 在**副本**上跑一次升级，`/api/buckets/light` 和 `memory-projection` 的返回结构比一遍
4. 结构没变 → 直接升级；变了 → 反过来决定 App 的 DTO 按哪个版本写

**这条没定之前，App 别写死字段。** 这也是为什么我一直说 DTO 全部可空 + 忽略未知字段。

---

## 三、AionsHome 的本地副本已经没了

我在 `lin-02` 里写过「本地已有副本 `/opt/AionsHome-ref`，813 MB」。

**今天检查，这个目录不存在了**（大概在清磁盘时被删）。所以要用得重新 clone：

```
git clone --depth 1 https://github.com/death34018-hue/AionsHome /opt/AionsHome-ref
```

`--depth 1` 是因为它很大（1465 个文件，README 就有 156 KB）。只看设计的话浅克隆足够。

---

## 四、从 AionsHome 要抄的六点（按性价比排序）

来自之前的调研，实测它的 README 后确认：

1. **`unresolved` 字段** —— 记忆能标「这事没完」，浮现时优先出 2 条。**改动最小，收益最大**
2. **三维评分召回** —— `语义×0.6 + 关键词×0.3 + 重要度×0.1`，阈值 0.45，取 Top5。关键词走子串模糊匹配（治中文分词不准）
3. **即时哨兵 `instant_digest`** —— 每条用户消息先用便宜模型判断：要不要搜 / 关键词 / 要不要拉原文 / 话题
4. **原文追溯** —— 需要细节时，按记忆的 source 时间范围 + 关键词筛原始对话
5. **三层背景浮现（最多 8 条）** —— unresolved 2 → 话题相关 3 → 最近 3 天补满
6. 可视化编辑 —— **我们这边已经有了，不用抄**

## 五、StillerBrain 值得看的一点

它是「文档柜」思路：四模块（经历 / 知识 / 计划 / 工具经验）+ 版本回看，44 个 MCP 工具。

我们的 documents 现在只有 `scene` 一种 kind。它的**模块划分**可以参考——比如把"工具经验"和"经历"分开存，召回时按类型给不同权重。但它的情感维度很弱，别照搬。

---

## 六、还有几个同作者的仓库，需要用的时候再翻

```
LoverConnect-Enhanced      —— 伴侣连接（配对/同步？）
rikka-tts-tutorial         —— 橘瓣的 TTS 教程
toy-mcp-guide              —— 玩具类 MCP 指南（跟道具那套有关）
StackChan-MCP-             —— 桌面机器人
health-band-mcp-tutorial   —— 手环
```

没读过，别当结论引用。

---

## 七、一句话

**先回答一个问题：跟不跟上游的 292 个提交。** 这个答案决定 DTO 长什么样、二改怎么落笔。其余都可以边做边看。
