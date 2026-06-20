# 飞书群聊模拟多 Session

> 用飞书群聊实现手机端多 session 切换，替代 Hermes Desktop 的 session 侧边栏。

## 背景

Hermes Desktop 有多 session 侧边栏，可以随时切换上下文。但手机端（飞书 DM）只有一个对话流，所有话题混在一起。

飞书 DM 有「话题」功能，但创建话题的操作很别扭——必须先发消息，再长按创建，bot 可能先于话题创建就回复了。

**最实用的方案：创建多个飞书群，每个群 = 一个独立 session。**

## 配置步骤

### 第 1 步：找到正确的 .env 文件

**这是最常见的坑。** Windows 上 Hermes 可能有两个 `.env` 文件：

```
C:\Users\你\AppData\Local\hermes\.env    ← Gateway 读这个
C:\Users\你\.hermes\.env                  ← 不是这个
```

验证方法：

```bash
hermes config path
# 看 "Secrets:" 那行就是 gateway 读的路径
```

### 第 2 步：在 .env 中添加两个变量

```bash
FEISHU_REQUIRE_MENTION=false
FEISHU_GROUP_POLICY=open
```

**两个都要加，缺一不可。**

- `FEISHU_REQUIRE_MENTION=false` — 群消息不需要 @bot
- `FEISHU_GROUP_POLICY=open` — 允许任何人跟 bot 说话（默认是 `allowlist`，会拦掉非白名单用户）

### 第 3 步：从独立终端重启 Gateway

```bash
hermes gateway stop
hermes gateway start
```

**注意事项：**
- 不能从飞书或 Hermes 内部重启，会被拦截（"Refusing to restart from inside the gateway process"）
- 不要用 `hermes gateway restart`，stop + start 更可靠
- 飞书 WebSocket 重连需要 1-3 分钟，比 Telegram/Discord 慢，正常

### 第 4 步：创建飞书群

1. 创建几个飞书群（如 "Hermes-日常"、"Hermes-开发"、"Hermes-设计"）
2. 把 Hermes bot 拉进每个群
3. 直接发消息，不需要 @

### 效果

```
飞书
├── 群: Hermes-日常      ← 直接说话，独立 session
├── 群: Hermes-开发      ← 直接说话，独立 session
└── 群: Hermes-设计      ← 直接说话，独立 session
```

## 飞书群 Session 机制详解

### 每个群是独立 Session 吗？

**是的。** 每个飞书群聊对应一个独立的 session，互不干扰。你在"日常"群说的话不会出现在"开发"群的上下文里。

Session Key 格式：
```
飞书群聊：agent:main:feishu:group:<chat_id>:<user_id>
飞书私聊：agent:main:feishu:dm:<chat_id>
```

每个群有唯一的 `chat_id`（`oc_xxx`），所以每个群天然就是一个独立的 session 边界。

### Session 存储在哪？

**所有平台的 session 都存在同一个 SQLite 数据库里**，包括飞书、Telegram、Discord、CLI：

```
~/.hermes/state.db
```

这意味着：
- 飞书群的对话记录 **不会丢失**，和 CLI 的 session 一样持久化
- 可以用 `session_search` 全文搜索（FTS5）跨所有平台的 session
- 可以用 `hermes --resume <session_id>` 恢复任何平台的历史 session

### 与 Hermes Desktop 的关系

飞书群 session 和 Hermes Desktop CLI 的 session **完全等价**，都在同一个数据库里。区别在于：

| 对比项 | Hermes Desktop / CLI | 飞书群聊 |
|--------|---------------------|---------|
| Session 存储 | `~/.hermes/state.db` | 同一个 `state.db` |
| 上下文隔离 | 侧边栏切换 session | 不同群 = 不同 session |
| 搜索历史 | `session_search` | 同样可用 `session_search` |
| 恢复 session | `hermes --resume` | 同样可用 `hermes --resume` |
| 交互方式 | 键盘 + 终端 | 手机飞书 App |

**一句话：飞书群聊就是"手机端的多 session 侧边栏"。** 每个群 = Desktop 上的一个 session tab。

### 跨平台恢复

如果在飞书群聊过一个重要话题，之后想在 Desktop CLI 继续：

```bash
# 先搜到那个 session
hermes search "飞书群里的关键词"

# 然后恢复
hermes --resume <session_id>
```

反过来也行——CLI 的 session 可以通过 `/handoff feishu` 转到飞书继续。

## 按群精细控制（可选）

如果想某些群要 @、某些群不要，可以在 `config.yaml` 中配置：

```yaml
platforms:
  feishu:
    extra:
      default_group_policy: "open"
      group_rules:
        "oc_群ID1":
          policy: "open"
          require_mention: false    # 这个群不用 @
        "oc_群ID2":
          policy: "open"
          require_mention: true     # 这个群要 @
```

群 ID（`oc_xxx`）可以在飞书群设置或 bot 事件日志中找到。

## 踩坑记录

| 坑 | 说明 |
|----|------|
| 写错 .env 文件 | `~/.hermes/.env` 不是 gateway 读的，要写 `AppData\Local\hermes\.env` |
| 少了一个变量 | 只设 `REQUIRE_MENTION=false` 不够，`GROUP_POLICY` 默认是 `allowlist` 会拦人 |
| 重启方式不对 | 从飞书内部重启会被拦截，必须从独立终端 stop + start |
| 等待时间 | 飞书 WebSocket 重连要 1-3 分钟，比 Telegram 慢 |

## 相关环境变量速查

| 变量 | 默认值 | 说明 |
|------|--------|------|
| `FEISHU_REQUIRE_MENTION` | `true` | 群消息是否必须 @ |
| `FEISHU_GROUP_POLICY` | `allowlist` | open / allowlist / disabled |
| `FEISHU_ALLOWED_USERS` | 空 | 白名单 open_id 列表 |
| `FEISHU_ALLOW_BOTS` | `none` | none / mentions / all |
| `FEISHU_HOME_CHANNEL` | 空 | cron 通知输出的群 ID |

## 官方文档

https://hermes-agent.nousresearch.com/docs/zh-Hans/user-guide/messaging/feishu
