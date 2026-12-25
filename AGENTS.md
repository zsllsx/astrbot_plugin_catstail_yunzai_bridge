# AGENTS.md

本文件记录当前的工作方式、约定与待办，供后续 AI/协作者快速接手。

## 这是什么

AstrBot 插件 `astrbot_plugin_catstail_yunzai_bridge`：把 Yunzai 侧的 `catstail-yunzai-mcp`（Streamable HTTP MCP Server）接入 AstrBot，
并在模型调用 `yz_*` 工具前注入当前 QQ、群号、消息 ID，避免模型询问 UID 或串号。

- 上游仓库：`git@github.com:zsllsx/astrbot_plugin_catstail_yunzai_bridge.git`（分支 `main`）
- 服务端仓库：`catstail-yunzai` 中的 `plugins/catstail-yunzai-mcp`
- 运行环境：Docker 容器 `astrbot`，`soulter/astrbot:latest`

## 工作目录已迁移（2026-11-25）

| 项 | 位置 |
| --- | --- |
| **当前唯一工作目录** | `D:\docker\astrbot\data\plugins\astrbot_plugin_catstail_yunzai_bridge`（本目录） |
| 容器内路径 | `/AstrBot/data/plugins/astrbot_plugin_catstail_yunzai_bridge` |
| 已废弃 | `D:\workspace\catstail-project\astrbot-plugins`（内容已发布并同步，勿再编辑） |
| 一键脚本 | 已不存在；直接用 git（见下方开发流程） |
| Git | 本目录已是仓库，`origin = git@github.com:zsllsx/astrbot_plugin_catstail_yunzai_bridge.git`，分支 `main`（2026-11-26 恢复） |

本目录是宿主目录与容器数据卷的同一份文件（bind mount），改完重启容器即生效，无需复制。

## 当前工作内容

### 已完成：对接 Yunzai 侧语料工具

Yunzai 侧新增 5 个语料工具（`yz_<game>_lore_search` / `lore_entry` / `voice_list` / `voice_line` / `yz_lore_sources`），
且**只在导入了 `data/lore` 时才注册**。本插件的对应改动：

1. `main.py`
   - 新增 `LORE_RULES`：剧情/台词必须先检索再取全文、`next_offset` 分页、检索为空不得编造。
   - 规则**条件追加**：仅当已连接的工具里存在 `lore_*` / `voice_*` / `yz_lore_sources` 时才拼进系统提示（`is_lore_tool()`）。
   - `_tool_summary()`：把工具名按 `yz_<game>_*` 折叠成一行，避免 20+ 个工具名撑长提示词。
   - `/yz_mcp status` 增加“语料: N 个工具 / 未注册（Yunzai 侧未导入 data/lore）”。
2. `skills/game-data-advisor/SKILL.md`：意图表补语料工具，补语料差异与禁止项。
3. `README.md` / `metadata.yaml`：工具数、前置条件（需先导入语料）、排障与功能描述同步。

### 已完成：对接 Yunzai 侧在线查询 / 图片 / 排行 / 表情（2026-12-03）

Yunzai 侧 `catstail-yunzai-mcp` 新增 15 个工具（体力、原石札记、深渊、剧诗、角色图片、群友面板、群排行、表情搜索/用法/制作），本插件同步：

1. `main.py`
   - `SYSTEM_RULES` 追加 11–16 条：米游社 CK（`#扫码登陆`）、深渊只有本期/上期、剧诗元素不得猜、@ 群友查面板、群排行空结果话术、角色图片、表情。
   - 新增分类判定 `is_online_tool` / `is_image_tool` / `is_rank_tool` / `is_meme_tool`，`GAME_SEGMENTS` 增加 `meme`（提示词折叠成 `yz_meme_*: search/info/make`）。
   - `inject_identity` 增加两类注入：`qqs`（消息里被 @ 的群友，排除机器人自身与 @全体，上限 10，与模型给的值合并）与 `images`（本条 + 引用消息中的 http(s) 图片，上限 4）。
   - `/yz_mcp status` 增加「在线 / 表情 / 扩展（图片·面板·排行）」与「注入: 身份/@群友/图片」。
2. `_conf_schema.json`：新增 `inject_mentions`、`inject_images`（都受 `inject_identity` 总开关控制）。
3. `skills/game-data-advisor/SKILL.md`：意图表补 8 行；新增在线查询差异、群友面板/群排行、角色图片小节；禁止项补“编造体力/原石/排行/表情”。
4. `README.md` / `metadata.yaml`：功能、前置条件（CK、meme-plugin）、配置表、注入规则、工作流程、排障、兼容性同步；版本 0.2.0。

### 已完成：修复表情取图 + 头像兜底（2026-12-03 下午）

现象：`yz_meme_make` 参数里从来没有 `images`，引用图片做表情一直报“需要 1 张图片”。

原因：
1. 平台消息段只给了本地路径/`file://`（没有 http url），插件按“只认 http(s)”直接跳过，等于没注入；
2. Yunzai 侧 `express.json()` 默认 100kb，**base64 塞进工具参数会 413**，所以只能走 URL，不能走 data URI。

修复：
- `main.py` 的 `_image_urls` 改为 async：先取组件 `url`/`file` 的 http 地址，没有就 `convert_to_file_path()` + `file_token_service.register_file(path, timeout=900, single_use=False)`，拼 `${image_public_base}/api/file/<token>`（AstrBot 该路由免鉴权，token 15 分钟）；
- 地址优先级：`image_public_base` > AstrBot `callback_api_base` > `http://127.0.0.1:<dashboard 端口>`；拿不到时只告警一次（`_warned_image`）；
- `/yz_mcp status` 增加「图片回传: 文件服务/仅平台 URL（base）」；
- 配置新增 `image_file_service`、`image_public_base`。

同时（Yunzai 侧）`yz_meme_make` 增加 `qqs` / `avatar_source`：图片不足时用 QQ 头像补图（@ 的人在前、发送者兜底，走 `q1.qlogo.cn`），所以「@ 某人做个表情」不再需要用户发截图。

### 已完成：图片改由 AstrBot 侧发送（2026-12-03 晚）

现象：多 bot 账号同时在线时，角色图片、表情包、表情制作的成品图有时从**别的号**发出（群聊、私聊都出现过）。

原因：发图是 Yunzai 侧执行的（`sendGroupImage` / `sendPrivateImage`），而 Yunzai 的 `Bot.pickGroup/pickFriend` 不传账号时按 `Bot.uin` 随机/轮换选号，插件完全没参与决策。

调整（客户端投递，符合 MCP 语义：工具返回内容，客户端决定用哪个账号发）：

1. Yunzai 侧：`yz_*_character_image`、`yz_meme_make`、`yz_sticker_send` 标为 `kind: media`，默认返回 MCP image content，只有显式传 `group_id` 才由 Yunzai 直发；`yz_sticker_send` 补了“无目标返回图片”分支；`qq` 改为限流身份，不再触发私聊发送；限流（meme / characterImage / sticker 冷却）与投递方式解耦，照常生效。
2. 本插件：`is_client_media_tool()` 判定图片类工具，**不注入 `group_id`**（并清掉模型给的值），只注入 `qq` 作身份；新增 `MEDIA_RULES` 规则块（图片必须用 `send_message_to_user` 转交、表情可主动使用、一次一个、命中冷却不报秒数而是自然接话），条件追加；`/yz_mcp status` 增加「图片投递: AstrBot 侧」。
3. 提示词：第 8 条放开表情包（可以主动用），第 16 条说明工具返回的是图片本身；`MEDIA_RULES` 明确“拿到图片必须立刻调用 `send_message_to_user` 发出，且只发一次”。
4. 按需求**不做**兜底开关（`media_delivery: client|yunzai`）；`yz_group_poke` / `yz_group_reaction` 仍是 Yunzai 执行（动作类没有可返回的内容）。

### 已完成：猫尾互动功能集（2026-12-03 晚）

新增 Yunzai 侧 `features.cat` 能力组（默认关闭）与本插件配套注入/规则：

1. Yunzai `features.cat: true` 注册 8 个工具：`yz_cat_mute`（表内 `enabled()` 依赖 `cat.mute.groups`，没配群就不注册）、`yz_cat_speak`、`yz_cat_bots`、`yz_cat_group_info` / `announce` / `files` / `member` / `admins`。禁言时长按 `min/maxDurationMs` 截断，群主/管理员拒绝，群号不在白名单返回 `FORBIDDEN`；小号发言排除 `bot_id` 自身，按最久未用轮换，双层计数器（短 3/60s、长 12/30min）限频。
2. `manifest.cat` 暴露 `muteGroups` / `muteMinSeconds` / `muteMaxSeconds` / `speak`，供本插件做注入与提示词。
3. 本插件：`is_cat_tool()` / `is_mute_tool()`；`bot_id` 注入（`get_self_id()`）；禁言群前置判断（未开启不注入 `group_id`）；`CAT_RULES` 条件追加（禁言判断与时长参考、小号不认亲、群资料不编造、不泄露 bot_id）；`/yz_mcp status` 增加「猫尾互动: N 个工具 / 禁言群 M 个」。
4. 文档：两边 README、`config.example.yaml`、锅巴字段、本文件与 SKILL 同步。

### 已完成：修复戳一戳私聊串号与账号/场景优先级（2026-12-25）

现象：群聊里要求戳某用户时，可能出现私聊戳（戳到发送者）且用了别的 bot 账号。

原因：
1. `inject_identity` 对所有工具把 `qq` 强制覆盖为发送者，但 `yz_group_poke` 的 `qq` 是**目标**——模型填的目标被覆盖成发送者，目标丢失；模型未传 `group_id` 时 Yunzai 走 `friend_poke`，表现为私聊戳发送者。
2. 群聊时 `group_id` 允许模型数字值覆盖当前群、未注入 `scene`，注入缺失/上下文异常时无法区分群聊与私聊。
3. Yunzai `resolveBot` 在 `bot_id` 不可用时按 `Bot.uin` 顺序退回任意在线账号，`resolveBotForGroup` 没有“优先当前账号 + 优先当前群内账号”的选号逻辑。

修复（桥接侧 + Yunzai 侧同步）：
- `main.py`：`yz_group_poke` 单独分支：`qq` 按“消息被 @ 人（排除机器人）> 模型非发送者目标 > 发送者”注入；群聊强制覆盖 `group_id` 为当前群并注入 `scene=group`，私聊清空 `group_id` 并注入 `scene=private`；补充 `_event_group_id` / `_event_scene` / `_self_id` 对 `raw_message` 多形态字段的兜底。
- `lib/yunzai.js`：新增 `resolveBotForGroup(groupId, botId)`，群聊优先自己的账号（在当前群或成员关系未知），其次群内其它账号，最后才兜底；`pokeTarget` 群聊走 `group_poke` 并使用该选号结果，私聊走 `friend_poke`。
- `tools/interact/poke.js`：schema 增加 optional `scene`；`scene=group` 缺群号直接 `BAD_REQUEST`（绝不静默降级私聊），`scene=private` 清空模型群号；说明补目标/账号/场景优先级。
- 文档：`docs/mcp/04` §5.1、`05` §3.1、两边 README 与本文件同步。

### 待办 / 可继续做

- [ ] 语义（向量）召回：目前依赖 Yunzai 侧 BM25，本插件无需改动。
- [ ] 语料工具的调用失败话术：被限流 / 语料缺失时引导用户说什么，可在 `LORE_RULES` 继续细化。
- [x] 把本文件纳入版本管理（2026-11-26 已随仓库初始化提交）。
- [ ] 剧诗元素提醒：Yunzai 侧没有配置 `abyss.combatElements` 时，可在 status 里提示管理员补配置。
- [ ] 图片注入只认 http(s)：部分适配器只给本地路径，可考虑调用 `Image.register_to_file_service()` 换成可访问 URL（需要 `callback_api_base`）。

## 开发流程

```powershell
# 1. 直接编辑本目录下的文件

# 2. 让改动生效（二选一）
docker restart astrbot
D:\workspace\catstail-project\update-astrbot-plugin.ps1 -NoRestart   # 只同步不重启

# 3. 群里发测试消息验证（见 README 与下方清单）

# 4. 发布
git -C "D:\docker\astrbot\data\plugins\astrbot_plugin_catstail_yunzai_bridge" add -A
git -C "D:\docker\astrbot\data\plugins\astrbot_plugin_catstail_yunzai_bridge" commit -m "feat: ..."
git -C "D:\docker\astrbot\data\plugins\astrbot_plugin_catstail_yunzai_bridge" push
# 或：update-astrbot-plugin.ps1 -Push
```

## 目录与关键文件

```text
main.py                  # 插件主体：MCP 配置同步、身份注入、/yz_mcp 指令
metadata.yaml            # AstrBot 插件元信息（name 必须与目录名一致）
_conf_schema.json        # WebUI 配置项（enabled/base_url/token/...）
README.md                # 安装、配置、排障
skills/game-data-advisor/SKILL.md   # 随插件分发的 Skill
```

## 约定与坑

- **身份注入**：`inject_identity` 只写入工具 schema 里声明过的参数；工具拿不到参数定义时退回只注入 `qq`。
- **@ 群友注入**（2026-12-03）：`qqs` 以消息段 `At` 为准（排除 `self_id` 与 `qq=all`），再与模型给的值合并去重，上限 10（对齐 Yunzai `groupProfile.maxMembers`）。只能覆盖本服务工具，别给其他插件的 `yz_*` 塞参数。
- **图片注入**（2026-12-03）：只注入 http/https（Yunzai 侧按 URL 下载），来源是本条消息 + `Reply.chain`（引用消息），上限 4（对齐 Yunzai `meme.maxImages`）。组件没有 http url 时走 AstrBot 文件服务转存；两者都失败就不下发，也不要让模型编造地址。
- **不要用 base64 传图**：Yunzai 的 `express.json()` 默认 100kb，data URI 会直接 413；跨服务传图只能给 URL（文件服务 `/api/file/<token>` 或平台 URL）。
- **文件服务**：`file_token_service.register_file(path, timeout=900, single_use=False)`，token 过期后链接失效，所以下载要趁早（注入即用，无需缓存图片）。
- **头像**：`qq`/`qqs` 注入后由 Yunzai 直接拉 `q1.qlogo.cn`，与本插件无关；不要在桥接侧下载头像再传。
- **图片投递**（2026-12-03 晚）：`yz_*_character_image`、`yz_meme_make`、`yz_sticker_send` 是 `kind: media`，**不注入 `group_id`**（`is_client_media_tool()`），让 Yunzai 把图片作为工具结果返回，再由 AstrBot 的 `send_message_to_user` 发出。谁收到消息就由谁发，多 bot 不会串号；注入的 `qq` 只用于限流/头像。`poke`/`reaction` 仍然由 Yunzai 执行（动作类没有可返回的内容）。
- **猫尾互动**（2026-12-03 晚）：`yz_cat_*` 由 Yunzai `features.cat` 整组注册（默认关）。`bot_id` = `get_self_id()`，强制注入：禁言/戳一戳/贴表情用该账号执行，`yz_cat_speak` 用它**排除自身**（缺 `bot_id` 会直接报 DISABLED，防止用自己的号冒充小号），`yz_cat_bots` / `yz_cat_group_info` / `yz_cat_member` / `yz_cat_admins` 也声明了 `bot_id`（查自己身份、调用对应适配器）。禁言还有前置：从 `manifest.cat.muteGroups` 判断当前群是否已开启，未开启就不注入 `group_id`（Yunzai 也会再校验一次）。限频都在 Yunzai 侧（禁言冷却、小号双计数器），本插件不重复限流。
- **自身身份不能猜**（2026-12-03）：`yz_cat_group_info` 的 `self.role` 是唯一依据；为空时让模型回答"查不到自己的群身份"，`CAT_RULES` 第 7 条已明确禁止"我只是普通群员/没有管理权限"这类臆断。
- **CK 提示话术**：体力/原石/剧诗未绑定时一律引导 `#扫码登陆`（Yunzai 侧 genshin 插件指令），不要说“请提供 UID”。
- **自更新**（2026-11-26）：`/yz_mcp update` = fetch → 对比 → `merge --ff-only` → `restart_process` 自动重启。容器镜像**没有 ssh 客户端**，而 origin 是 SSH 地址，所以必须能回退到 HTTPS（`_https_fallback`），否则 fetch 一定失败。插件目录是 bind mount，容器内 merge 等于改宿主机工作区。
- **注入优先级**（2026-12-25 修订）：一般工具 `qq` / `message_id` / `bot_id` 强制覆盖模型填的值（模型不可能知道，编造即串号或贴错消息）；`group_id` 仅在模型给的**不是纯数字**或缺失时覆盖，纯数字保留（允许显式操作其他群）。**例外 `yz_group_poke`**：`qq` 是目标，按“@ 的人（排除机器人）> 模型非发送者纯数字 > 发送者”注入；群聊强制当前群并注入 `scene=group`，私聊清空群号并注入 `scene=private`，缺群号由 Yunzai 报错而不是私聊戳。拿不到真实 `message_id` 时主动清空模型值，让服务端返回“缺少 message_id”，而不是让它贴到随机消息上。
- **`message_id` 在 Yunzai 侧 schema 必须是 optional**：声明为 required 时模型无法提供，会直接拒绝调用工具并回复“没有 message_id”，用户侧表现为贴表情不可用。
- **连接自愈**（2026-11-26）：AstrBot 核心只在 `anyio.ClosedResourceError` 时重连，而 Yunzai 侧会话 30 分钟 TTL 被回收后抛的是 `McpError("Session terminated")` / `404 Session not found`，导致“失败一次就一直失败”。插件补了兜底：调用前探针（`on_using_llm_tool`，15s TTL 缓存）+ 后台巡检（60s，先查 `/mcp/health` 再探会话）+ `client._reconnect()` 原地重连 + disable/enable 降级 + 10s 冷却；`/yz_mcp reconnect` 可手动强制。巡检同时刷新服务端 `lastSeen`，顺带保活。<br>**注意**：`_reconnect` 是 AstrBot 内部 API，升级要回归；`probe` 用 `session.list_tools()`，别改成不存在的 `send_ping`（本版本 SDK 没有）。
- **提示词追加不覆盖**：用 `PROMPT_MARKER` 去重，`system_prompt` 可能被其他插件/人格改写。
- **工具清单必须来自 manifest**：本地缓存只用于 Yunzai 未启动时的提示，不能写死工具名。
- **语料工具按数据注册**：Yunzai 侧没导入语料就不存在这些工具，提示里也不能提。
- **编码**：本目录中文文件统一 UTF-8；`.ps1` 必须带 BOM（Windows PowerShell 5.1 才能正确读中文）。
- **不要提交** `__pycache__/`、`.env`、Token。

## 验证清单

- [ ] `/yz_mcp status`：显示“连接: 已连接”，并分行显示 数据/语料/在线/表情/扩展 的工具数（未开的能力显示未注册原因）。
- [ ] `/yz_mcp tools`：能看到 `yz_gs_lore_search` / `yz_gs_voice_line` / `yz_lore_sources`，以及 `yz_gs_daily_note` / `yz_gs_abyss` / `yz_gs_character_image` / `yz_gs_group_rank`；开了 `features.meme` 还有 `yz_meme_search`。
- [ ] 群聊“胡桃的语音都有哪些？”→ 走 `voice_list`，返回标题而非编造台词。
- [ ] 群聊“可莉传说任务第三幕的逐句对白”→ 明确说没有该语料，不编造。
- [ ] 群聊给 `uid` 查群友面板可用；不填 `qq`/`uid` 查本人由插件注入。
- [ ] 群聊“@A @B 的面板”→ `yz_*_member_profile` 的 `qqs` 含两个 QQ（日志 debug: `注入 qqs(2)`）。
- [ ] 群聊“我还剩多少体力”→ 未绑 CK 时提示发 `#扫码登陆`；绑了则返回真实体力。
- [ ] 群聊“这期剧诗什么元素”→ 有 `elements` 才回答，`elements_source=none` 时说明无法获取。
- [ ] 群聊“看下群里的胡桃排行”→ 走 `yz_gs_group_rank`；无记录时提示 `#更新面板`。
- [ ] 群聊“来张胡桃的图”→ 走 `yz_gs_character_image`，工具结果里是图片（不带 `group_id`），图片由当前账号发出。
- [ ] 多 bot 账号同时在线：在 A 号发“来张胡桃的图”“发个表情包”→ 图片从 **A 号** 发出，不会从 B 号发出。
- [ ] 开了 `features.cat` 且配了 `cat.mute.groups`：在名单群里说“把 @某人 禁言 10 分钟”→ 走 `yz_cat_mute`，实际时长按配置截断；不在名单的群直接拒绝。
- [ ] 说“让小号说句话”→ 走 `yz_cat_speak`，发言账号**不是**当前号；连说几句会被双计数器拦住。
- [ ] 问“群公告/群文件/管理员”→ 走对应 `yz_cat_*`，读不到时如实说没有。
- [ ] 群聊“帮我做个xx表情”（引用图片）→ `yz_meme_make` 的 `images` 带上了 URL（`/api/file/...` 或平台 URL）；未开 `features.meme` 时说功能未开启。
- [ ] 群聊“@某人 射一下”→ `yz_meme_make` 参数含 `qqs`，返回 `avatars` 里有该 QQ，群里收到成品图。
- [ ] 群聊“用我的头像做个xx”→ `avatar_source=sender` 或 `auto` 兜底，返回 `avatars=[自己QQ]`。
- [ ] 群聊“戳一下 @某人”→ `yz_group_poke` 的 `qq` 是被 @ 的 QQ（不是发送者）、`group_id` 是当前群、`scene=group`、`bot_id` 是当前账号；实际在本群戳对方，不是私聊戳。
- [ ] 群聊多 bot 在线：让当前号戳人，执行账号是收到消息的当前号；若当前号不在群内才回退群内其它账号，不能默认串到 `Bot.uin` 第一个账号。
- [ ] 私聊“戳一下我”→ `scene=private` 且无 `group_id`，走 `friend_poke`，不会使用模型编造的群号。
- [ ] `/yz_mcp status` 的「图片回传」显示的地址，用浏览器或 `curl` 能取到一张图（token 未过期时）。
- [ ] 重启容器后 AstrBot 日志出现 `MCP 已连接: catstail-yunzai, tools=N`。
