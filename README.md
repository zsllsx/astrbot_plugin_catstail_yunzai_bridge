# astrbot_plugin_catstail_yunzai_bridge

把 Yunzai 侧的 `catstail-yunzai-mcp` 接入 AstrBot，让 AI 在回答原神/星铁角色、武器（光锥）、面板、圣遗物（遗器）、练度、活动、体力、原石、深渊、剧诗、群排行与表情包问题时，基于真实数据而不是模型记忆。

## 功能

- 启动时自动写入/更新 AstrBot 的 MCP 配置（`data/mcp_server.json`）
- 自动重连：Yunzai 后启动或重启时按重试间隔自动连接；Yunzai 侧工具清单变化后执行 `/yz_mcp reload` 刷新
- 上下文注入：调用 `yz_*` 工具前把当前 QQ、群号、消息 ID 写进对应参数（只注入工具声明过的字段）
- 图片由 AstrBot 发送：角色图片 / 表情制作 / 表情包工具只返回图片内容（不注入群号），由本插件用 `send_message_to_user` 发给用户——谁收到消息就由谁发，多 bot 不串号
- 群友注入：把消息里被 **@** 的群友 QQ 注入 `qqs`，一次查多人面板（`yz_*_member_profile`）
- 图片注入：把本条消息与**引用消息**里的图片地址（仅 http/https）注入 `images`，供 `yz_meme_make` 制作表情
- 固定提示词：要求先查工具、缺失数据如实说明、面板数据带时间；角色别称/简写/错字先走 `yz_*_alias_resolve`
- 米游社在线查询：体力/原石札记/深渊/剧诗（`yz_*_daily_note` / `yz_*_primogem_ledger` / `yz_gs_abyss` / `yz_gs_theater`），未绑 CK 时引导用户发 `#扫码登陆`
- 角色图片与群排行：`yz_*_character_image` / `yz_*_group_rank`
- 剧情/语音语料：`yz_*_lore_search` / `lore_entry` / `voice_list` / `voice_line` 与 `yz_lore_sources`；Yunzai 侧未导入语料时整组不注册，插件也不会追加语料规则
- 表情包：`yz_meme_search` / `yz_meme_info` / `yz_meme_make`；Yunzai 侧 `features.meme` 关闭时不注册，插件也不会追加表情规则
- 猫尾互动：群禁言（`yz_cat_mute`）、小号发言（`yz_cat_speak` / `yz_cat_bots`）、群资料/公告/文件/成员/管理列表；Yunzai 侧 `features.cat` 关闭时不注册。禁言只在管理员配置的群里可用，小号发言永不用当前账号
- 随插件提供 Skill：`game-data-advisor`
- 管理指令：`/yz_mcp status|reload|reconnect|tools|update`

## 前置条件

1. Yunzai 已安装并启用 `catstail-yunzai-mcp`。
2. Yunzai 的 `config/config/server.yaml` 已开启 `auth`。Yunzai 侧 MCP 插件不再维护独立 Token，`/mcp` 与其它 Yunzai HTTP 接口共用这份凭据；`auth` 为空时插件拒绝挂载 `/mcp`。
3. AstrBot 能访问 Yunzai 的 HTTP 地址（同机用 `127.0.0.1`，Docker 用宿主机 IP / 服务名）。
4. 需要剧情/语音能力时，Yunzai 侧先导入语料（`node plugins/catstail-yunzai-mcp/scripts/lore-import.mjs --from genshin-db --game gs`），否则语料工具不会注册。
5. 需要体力/原石/剧诗时，用户要在 Yunzai 所在聊天里发送 `#扫码登陆` 绑定米游社 Cookie（插件不存储、只透传查询）；深渊可退回共享 CK。
6. 需要表情能力时，Yunzai 侧需安装 `meme-plugin` 并打开 `catstail-yunzai-mcp` 的 `features.meme`（默认关闭）。

## 安装

从 GitHub 安装时，AstrBot 会按 `metadata.yaml` 中的 `name` 创建插件目录，仓库名不影响安装结果。

手动安装时，目录名必须是合法 Python 标识符，不能带连字符：

```text
<AstrBot>/data/plugins/astrbot_plugin_catstail_yunzai_bridge/
```

> 本地开发目录 `astrbot-plugins` 带连字符，不能直接作为插件目录名；复制时请重命名为上面的名称。

重启 AstrBot，或在 WebUI 的插件页重载。插件不需要额外 pip 依赖（使用 AstrBot 自带的 `aiohttp`）。

## 配置

WebUI → 插件 → `Catstail 游戏数据桥接`。

| 配置 | 默认 | 说明 |
| --- | --- | --- |
| `enabled` | `true` | 总开关 |
| `base_url` | `http://127.0.0.1:2536` | Yunzai 地址，不带 `/mcp` |
| `mcp_path` | `/mcp` | MCP 路由路径 |
| `token` | 空 | Yunzai `server.auth` 中的凭据（`config/config/server.yaml` 里 `Bearer ` 之后那段）；留空时回退环境变量 `CATSTAIL_MCP_TOKEN` |
| `server_name` | `catstail-yunzai` | AstrBot 中的 MCP 服务名 |
| `auto_register` | `true` | 自动写入并启用 MCP 配置 |
| `overwrite_existing` | `true` | 配置存在时也重写并重连，使新 Token/地址生效 |
| `inject_identity` | `true` | 调用 `yz_*` 前注入当前 QQ / 群号 / 消息 ID（同时是下面两个注入项的总开关） |
| `inject_mentions` | `true` | 把被 @ 的群友 QQ 注入 `qqs`（批量查面板） |
| `inject_images` | `true` | 把本条/引用消息里的图片地址注入 `images`（表情制作） |
| `image_file_service` | `true` | 图片没有 http 地址时，转存到 AstrBot 文件服务（`/api/file/<token>`）再交给 Yunzai |
| `image_public_base` | 空 | Yunzai 访问 AstrBot 的地址；留空用 `callback_api_base`，再退到 `http://127.0.0.1:<dashboard 端口>` |
| `inject_prompt` | `true` | 追加游戏数据规则到系统提示词 |
| `tool_prefix` | `yz_` | 需要注入身份的工具前缀 |
| `connect_timeout` | `30` | 连接/清单请求超时（秒） |
| `enable_timeout` | `30` | 动态启用 MCP 超时（秒） |
| `sse_read_timeout` | `1800` | MCP 读取超时（秒），建议 ≥ 900 |
| `retry_max` | `10` | 启动连接失败的最大尝试次数 |
| `retry_interval` | `15` | 重试间隔（秒） |

### 跨公网 / Docker

- AstrBot 在容器内、Yunzai 在宿主机时，`base_url` 填宿主机可达地址，例如 `http://192.168.1.10:2536` 或 `http://host.docker.internal:2536`。
- 跨公网建议使用 HTTPS 反向代理，并在 Yunzai 侧配置 `publicBaseUrl` 与 `allowedIps`。
- 不要把凭据写进公开仓库或截图，也不要贴进群聊。

### 鉴权：复用 Yunzai 的 `server.auth`

Yunzai 侧 MCP 插件**不再维护自己的 Token**，`/mcp` 与其它 Yunzai HTTP 接口共用 `config/config/server.yaml` 里的 `auth`，所以只需要配一处：本插件 `token` 填 `Bearer ` 之后那段（整串填 `Bearer xxx` 也可以，插件不会重复加前缀）。

- `/mcp`、`/mcp/manifest`、`/mcp/health` 会被 Yunzai 侧插件主动移出 `Bot.express.skip_auth`，请求必须先通过 `serverAuth`，因此不存在"两套凭据对不齐"的 401；
- `server.auth` 为空时 Yunzai 侧插件**拒绝挂载** `/mcp`，日志：`Yunzai 未开启 server.auth，拒绝挂载 /mcp`（避免端点裸奔）；此时本插件会表现为连不上，而不是 401；
- 这个凭据等同于 Yunzai 全站 HTTP 凭据（`/api`、`/File` 等接口同样认它），不要外泄。

> 早期版本自带独立 Bearer Token + `skip_auth`，并有一个 `authMode` 开关，均已移除；现在没有第二种模式可选。

### 清空 data 目录 / 重装插件后的恢复

插件不会（也不应该）自己变出凭据。清掉 `data/config/astrbot_plugin_catstail_yunzai_bridge_config.json` 后，配置回到 schema 默认值（`base_url=http://127.0.0.1:2536`、`token` 为空），此时行为是：

- `_apply()` 第一步抛 `未配置 MCP 凭据`，`data/mcp_server.json` **不会生成**，日志里是 `桥接配置错误: 未配置 MCP 凭据…`；
- 容器内 `127.0.0.1` 指向容器自身，即便填了凭据也连不到宿主机的 Yunzai（日志会有 `base_url 指向 127.0.0.1` 的告警）。

两种恢复方式：

1. 面板里重填 `base_url` + `token`（Yunzai `server.auth` 的凭据），保存后 `/yz_mcp reload`；
2. 更省事：写进容器环境变量，清空重装都不会丢：

```yaml
# compose.yml
environment:
  - CATSTAIL_MCP_URL=http://172.20.0.1:2536   # AstrBot 访问 Yunzai 的地址
  - CATSTAIL_MCP_TOKEN=<Yunzai config/config/server.yaml 里 auth 的凭据>
```

`CATSTAIL_MCP_URL` 优先级高于面板配置（能覆盖默认的回环地址）；`CATSTAIL_MCP_TOKEN` 只在面板 `token` 为空时生效。

**Skill 不需要恢复**：AstrBot 每次列举技能时实时扫描 `plugins/<插件目录>/skills/*/SKILL.md`，新技能默认 `active=true`，`data/skills.json` 被删会自动重建。如果重装后 `data/skills.json` 里始终没有 `game-data-advisor`，说明插件目录没被正确识别（常见于解压 zip 多出一层 `xxx-main/` 目录）。

## 身份与上下文注入

- `qq` 取当前发言人（不取被 @ 的人），"查我自己"由插件注入；`uid` 仍可由模型按用户明说的值填写，Yunzai 侧显式 UID 优先。**例外：`yz_group_poke` 的 `qq` 是戳一戳目标**，按「消息里被 @ 的人（排除机器人）> 模型显式填的非发送者目标 > 发送者」注入，缺省才戳发送者。
- `qqs`：消息里被 **@** 的群友 QQ（排除机器人自己与 @全体成员，上限 10），用于 `yz_*_member_profile` 一次查多人。模型从 `@昵称(qq)` 纯文本里读可能漏人，因此以消息段为准并合并模型给的值。
- `group_id`：模型给纯数字时保留（允许显式操作其他群），否则用当前群；**戳一戳例外**——群聊强制用当前群号，私聊清空模型群号（避免群戳变私聊或私聊变群戳）；**图片类工具除外**——`yz_*_character_image`、`yz_meme_make`、`yz_sticker_send` 一律不注入群号（并清掉模型给的值），否则 Yunzai 会自己发图，多 bot 时串号。
- `scene`：仅 `yz_group_poke` 注入 `group` / `private`；群聊事件缺数字群号时 Yunzai 直接报错，不降级为私聊戳。
- `message_id`：强制用本条消息 ID；取不到时清空模型值，让服务端返回“缺少 message_id”，而不是贴到随机消息上。
- `bot_id`：收到这条消息的机器人账号（平台 `self_id`），强制注入。群禁言/戳一戳/贴表情优先用它执行；小号发言（`yz_cat_speak`）用它**排除自身**，保证不会用当前账号冒充小号。Yunzai 群聊选号会优先当前账号且要求账号在当前群，不会随便换成 `Bot.uin` 里的第一个其它 bot。
- 禁言工具（`yz_cat_mute`）额外处理：从 manifest 读 `cat.muteGroups`，当前群不在名单里就不注入 `group_id`（Yunzai 会直接拒绝），避免在未开启的群里误操作。
- `images`：本条消息与**引用消息**里的图片地址，只接受 http/https（Yunzai 侧按 URL 下载），本地路径或 `file://` 不会下发。
- 非 QQ 平台或取不到发送者时，会移除模型可能编造的 `qq`，让 Yunzai 返回 `UID_NOT_BOUND`。
- 本插件不做权限审计；该凭据等同于 Yunzai 全站 HTTP 访问权限（`/api`、`/File` 同样认它），不要外泄。

## 在线查询（需要用户绑定 CK）

体力、原石/星琼札记、剧诗必须使用用户本人的米游社 Cookie，本插件不存储 Cookie：

- 未绑定：工具返回 `CK_NOT_BOUND`，提示词要求模型让用户在聊天里发送 `#扫码登陆`；
- Cookie 失效：米游社 `retcode=-100`，同样引导重新扫码；
- 深渊：没绑 CK 时模型可传 `uid`，Yunzai 侧退回共享 CK 查询公开战绩；
- 剧诗元素限定接口不返回，`elements_source` 为 `config`（管理员配置）或 `none`（无数据）时，模型不应说具体元素。

## 表情与图片

`yz_meme_make` 的图片有两种来源：

1. **消息里的图片**：插件把本条消息与引用消息中的图片注入 `images`。还没有 http 地址时（平台只给本地路径）会转存到 AstrBot 文件服务并生成 `…/api/file/<token>`（该接口免鉴权，token 有效期 15 分钟），Yunzai 按 URL 下载。
2. **头像**：`qq`（发送者）与 `qqs`（被 @ 的群友）由插件注入，Yunzai 侧图片不足时用 QQ 头像补图——**只 @ 一个人就能做“贴头像”类表情**，不需要发图。

相关开关与地址：

- `inject_images` / `image_file_service`：控制图片注入与文件服务兜底；
- `image_public_base`：Yunzai 访问 AstrBot 的地址，留空依次取 AstrBot 的 `callback_api_base`、`http://127.0.0.1:<dashboard 端口>`；
- 平台给的图片 URL 有时效，过期会生成失败，让用户重新发图即可；
- 只有 Yunzai 侧 `features.meme=true` 时才有表情工具；未注册时提示词里也不会出现表情规则。

**图片谁发**：`yz_*_character_image` / `yz_meme_make` / `yz_sticker_send` 都是 `kind: media`，只把图片作为工具结果返回，由 AstrBot 用内置的 `send_message_to_user` 发出（发到当前会话、用收到消息的那个账号）。插件会通过 `MEDIA_RULES` 要求模型“拿到图片立刻转发，且只发一次”，并允许模型自己决定用不用表情包（不必用户点名），频率由 Yunzai 侧冷却与本插件限流共同约束；命中冷却时不报秒数，让模型自然接话。

## 猫尾互动（群管理 / 小号）

Yunzai 侧 `features.cat: true` 时才注册以下工具，插件会条件追加 `CAT_RULES`：

| 工具 | 类型 | 说明 |
| --- | --- | --- |
| `yz_cat_mute` | action | 群禁言/解禁；仅 `cat.mute.groups` 里的群；时长按 `min/maxDurationMs` 截断 |
| `yz_cat_speak` | action | 用其他 bot 账号发言，**排除当前账号**；短/长双层限频 |
| `yz_cat_bots` | query | 列出在线 bot 账号，便于模型挑「小号」 |
| `yz_cat_group_info` / `yz_cat_announce` / `yz_cat_files` / `yz_cat_member` / `yz_cat_admins` | query | 群资料、公告、文件、成员、管理员 |

要点：

- 禁言由 AI 判断（色情低俗、辱骂、恶意刷屏等），时长参考写在 `CAT_RULES` 里，实际范围从 `manifest.cat` 动态填充；工具返回 `duration_seconds` 为**实际生效**时长；
- 小号发言是「角色扮演/嘴替/自问自答」，规则明确要求**不承认是自己**、也不提「小号/机器人」；频率由 Yunzai 侧双计数器限制；
- 群资料类只回答工具返回内容，读不到就如实说，不编造公告/成员/管理员。

## 指令

| 指令 | 权限 | 作用 |
| --- | --- | --- |
| `/yz_mcp status` | 管理员 | 查看地址、Token 掩码、连接状态、工具数（含语料/在线/表情/扩展分类）、注入开关、自愈参数、最近错误 |
| `/yz_mcp reload` | 管理员 | 重新写入配置并重连 MCP |
| `/yz_mcp reconnect` | 管理员 | 立即自愈连接（不重写配置） |
| `/yz_mcp tools` | 管理员 | 列出已注册的 `yz_*` 工具 |
| `/yz_mcp update` | 管理员 | 拉取插件最新代码，然后自动重启 AstrBot 生效 |
| `/yz_mcp update no-restart` | 管理员 | 只检查/拉取，不重启（想自己挑时间重启时用） |

## 插件自更新

容器里管理面板更新不便时，可以直接在群里拉代码：

```text
/yz_mcp update
```

1. `git fetch` 当前分支 —— 容器镜像通常没装 ssh，而 `origin` 是 SSH 地址，会自动改用 HTTPS 重试（公开仓库无需凭据）；
2. 对比 `HEAD` 与远端提交，相同就直接回「已是最新版本」；
3. 有更新则 `git merge --ff-only`（不做合并提交，本地有改动/分叉会直接失败并回报）；
4. 回复 `旧提交 → 新提交` 与变更文件，再调用 AstrBot 内置 `restart_process` 自动重启，新代码即时生效。

注意：插件目录是 bind mount，容器内 `git` 操作会直接改宿主机工作区，与在宿主机执行等价；重启期间 AstrBot 会有几秒不可用。

## 连接自愈

AstrBot 只会在 `anyio.ClosedResourceError` 时自动重连 MCP，而 Yunzai 侧会话 30 分钟无请求会被回收，之后抛的是 `McpError("Session terminated")` / `404 Session not found` —— 不会触发重连，表现为**失败一次之后就一直失败，直到重启 AstrBot**。

本插件补了兜底（`auto_heal` 默认开启）：

- **调用前探针**：调用 `yz_*` 前用 `session.list_tools()` 探一次会话（默认 15s 内只探一次），失效就先重连再执行。
- **后台巡检**：默认 60s 一次，先 `GET /mcp/health` 判断 Yunzai 是否可达，不可达直接跳过；可达则探会话并自愈。巡检会刷新服务端 `lastSeen`，等于顺带保活。
- **两层重连**：优先 `client._reconnect()` 原地换 session（工具对象不变，用户无感）；失败再退回 `disable + enable` 重注册工具。
- **冷却**：`heal_cooldown` 默认 10s，断网期间不会反复重连把 AstrBot 拖住。

可调项：`auto_heal` / `health_interval` / `probe_interval` / `probe_timeout` / `heal_cooldown`，建议 `sse_read_timeout` 保持 ≥ 900 秒。

## 工作流程

```text
AstrBot 启动
  └─ on_astrbot_loaded
       ├─ GET /mcp/manifest 校验凭据 / 获取工具清单
       ├─ 写入 data/mcp_server.json 的 catstail-yunzai 节点
       ├─ disable + enable MCP（刷新工具）
       └─ 失败则按 retry_interval 重试

用户提问
  ├─ on_llm_request：追加固定规则；存在语料/表情工具时按需追加对应规则
  ├─ 模型调用 yz_gs_player_profile（不填 qq）或 yz_gs_lore_search
  ├─ on_using_llm_tool：注入 qq / group_id / message_id / bot_id，
  │   戳一戳额外按 @ 目标注入 qq、注入 scene，并强制定位当前群/当前账号；
  │   按工具声明再注入 qqs（被 @ 的群友）与 images（消息/引用里的图片）；
  │   图片类工具不注入 group_id（让 Yunzai 只返回图片）
  ├─ MCP 返回数据；图片工具返回 MCP image content
  └─ 模型基于数据回答；图片再经 send_message_to_user 由 AstrBot 发给用户
```

## 排障

| 现象 | 排查 |
| --- | --- |
| `/yz_mcp status` 未连接 | 检查 `base_url` 是否可达、Yunzai 是否启动、凭据是否与 Yunzai `server.auth` 一致 |
| 401 / 凭据无效 | 对照 `config/config/server.yaml` 的 `auth` 重新复制凭据（`Bearer ` 之后那段），保存后 `/yz_mcp reload`；`auth` 为空时 Yunzai 侧插件根本不挂载 `/mcp` |
| `status` 里「Token 指纹: 配置 X / 磁盘 Y」不一致 | 配置改了但 `data/mcp_server.json` 还是旧值，执行 `/yz_mcp reload`（插件重载时也会自动纠正） |
| 改完凭据仍 401，且 Yunzai 日志显示收到的是旧凭据 | 实际发送的是 `data/mcp_server.json` 里的 `Authorization`，不是插件配置项；重启 AstrBot 或 `/yz_mcp reload` 才会重写 |
| 重装插件后配置里的凭据变空 | AstrBot 安装失败时会删除 `_config.json`；重填 `token`，或给容器设置 `CATSTAIL_MCP_TOKEN` 兜底 |
| 重装后 MCP 不自动注册、`mcp_server.json` 里没有该服务 | 配置被重置为空凭据，`_apply()` 在第一步就退出；见「清空 data 目录 / 重装插件后的恢复」 |
| 重装后 `skills.json` 里始终没有 `game-data-advisor` | 插件目录没被识别，常见于解压 zip 多出一层 `xxx-main/`；确认 `plugins/<目录名>/metadata.yaml` 的 `name` 与目录名一致 |
| 工具列表为空 | 查看 AstrBot 日志中的 `MCP 已连接`；`/yz_mcp status` 会分行显示 数据/语料/在线/表情 各有多少个工具 |
| 缺少 `lore_*` / `voice_*` | 语料组按数据注册：Yunzai 侧未导入 `data/lore` 时属正常现象；已导入则执行 `/yz_mcp reload` 刷新清单 |
| 缺少 `yz_meme_*` | Yunzai 侧 `features.meme=false`（默认关闭）；打开后 `/yz_mcp reload` |
| 缺少 `daily_note` / `abyss` / `theater` | Yunzai 侧 `features.mys` 或 `mys.enabled` 关闭 |
| 体力/原石返回 `CK_NOT_BOUND` | 用户没绑定米游社 Cookie，让其在 Yunzai 所在聊天里发 `#扫码登陆`；不要改为让用户提供 UID |
| 体力/原石返回 `-100` | Cookie 已失效，重新 `#扫码登陆` |
| 深渊查不到数据且没绑 CK | `yz_gs_abyss` 需要传 `uid` 才能退回共享 CK；共享 CK 池为空时同样提示 `#扫码登陆` |
| 剧诗 `elements` 为空 | 接口不返回元素限定；需在 Yunzai `config.yaml` 的 `abyss.combatElements` 按档期配置 |
| 群排行结果为空 | 排行为 miao-plugin 的本地记录，只包含在群里查过面板的成员；让成员先 `#更新面板` |
| @ 了群友但没查到对方面板 | 对方未 `#绑定uid` 或未 `#更新面板`；`errors` 里会有具体原因 |
| 表情生成提示图片不足 | 一是图片没注入（看 `status` 的「图片回传」地址是否可达，必要时配 `image_public_base`）；二是图片没给也没 @ 人。可以只 @ 一个群友用其头像，或让用户重新发图 |
| 日志出现「消息里有图片，但没能转成可访问地址」 | 平台没给 http url 且文件服务转存失败：配置 AstrBot 的 `callback_api_base`（或本插件 `image_public_base`）为本机/内网可达地址；Yunzai 远程部署时必须填公网可达地址 |
| 图片回传地址是 `127.0.0.1:6185` 但 Yunzai 连不上 | Yunzai 与 AstrBot 不同机/不同网络时，`image_public_base` 要填 Yunzai 能访问的地址（如 `http://172.20.0.1:6185`、`https://astr.example.com`） |
| 工具返回了图片但群里没收到 | 模型没调用 `send_message_to_user`，或平台不支持主动消息（`support_proactive_message=false`）；确认图片类工具已注册（`/yz_mcp status` 的「图片投递」行） |
| 图片仍从别的 bot 号发出 | 说明还有 `group_id` 传给了图片类工具（插件已清空模型值）；升级本插件后重启，再确认 Yunzai 侧工具为 `kind: media` |
| 模型不调用工具 | 检查人格是否启用了 MCP 工具；确认 `inject_prompt` 未被关闭 |
| 查不到数据 | 用户是否绑定 UID、是否更新过面板；`stale=true` 时先 `#更新面板` |
| 剧情/台词答“没有查到” | 语料是否导入、问题是否超出语料范围；用 `yz_lore_sources` 确认版本与覆盖类型 |
| Docker 连不上宿主机 | 用宿主机内网 IP，或配置 `host.docker.internal` / 同一 compose 网络 |
| 工具一直报 `Session terminated` / `MCP session is not available` | 会话已失效但 AstrBot 不会自愈老逻辑；本插件会自动重建，也可 `/yz_mcp reconnect` 立即修复 |
| 自愈一直失败 | 看 `/yz_mcp status` 的「最近错误」：`/mcp/health` 不通说明 Yunzai 没起来；凭据失效会在自愈回退路径中报 401 |
| 空闲半小时后第一次调用失败 | 服务端会话 30 分钟 TTL 已回收；确认 `health_interval` < 1800s 且 `auto_heal` 未被关闭 |

## 兼容性

- AstrBot `>=4.23.1`（`on_using_llm_tool` 钩子）。
- 依赖 AstrBot 内部 API：`get_llm_tool_manager()`、`load_mcp_config/save_mcp_config`、`enable_mcp_server/disable_mcp_server`、`mcp_server_runtime_view`。启动时会检查这些方法是否存在，缺失会明确报错而不是静默失败；升级 AstrBot 后需回归。
- 插件重载后会通过 `on_plugin_loaded` 重新同步 MCP 配置（老版本只在进程启动时同步一次）。
- 仅处理 `yz_*` 工具；Yunzai 侧已接入原神（`gs`）与星铁（`sr`），绝区零（`zzz`）未接入。
- 语料工具（`lore_*` / `voice_*` / `yz_lore_sources`）按数据注册，未导入 `data/lore` 时不出现，提示词里的语料规则也会自动省略。
- 在线查询（`daily_note` / `primogem_ledger` / `abyss` / `theater`）需 Yunzai 侧 `features.mys` 开启；权限由用户自己的米游社 CK 决定，插件只透传提示。
- 表情工具（`yz_meme_*`）需 Yunzai 侧 `features.meme` 开启，并依赖 `meme-plugin` 与可用的表情服务地址。
- 提示词中的工具清单按 `yz_<game>_*` 折叠成一行（如 `yz_gs_*: character_list/.../voice_line`，`yz_meme_*: search/info/make`），随 manifest 变化自动刷新。
