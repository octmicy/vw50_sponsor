# Changelog

## [2.2.1] - 2026-12-21

### 适配

- **适配 MaiBot 1.5.0 / Plugin SDK 2.24.0**：
  - `host_application.max_version` 从 `1.3.99` 提升到 `1.5.99`。原声明在 MaiBot 1.5.0 下不再是
    「次版本高 1」的兼容窗口（高出 2 个次版本），会被 `ManifestValidator` 判为
    `Host 版本不兼容` 并**阻止插件加载**；本次更新后在 1.5.0 上可正常通过校验。
  - `sdk.max_version` 从无实际版本对应的 `2.99.99` 收敛为实测版本 `2.24.99`（`sdk.min_version` 仍为 `2.5.0`）。
  - 兼容性核对结论：`maisaka.planner.before_request`、`maisaka.replyer.before_request`、
    `send_service.after_send` 三个 Hook 及其入参结构未变；Context Item 快照协议仍为
    `CONTEXT_ITEM_SCHEMA_VERSION = 1`；工具上下文的 `user_id`、命令上下文的
    `matched_groups` / `stream_id` / `group_id` 均保持原样；`ctx.send.*`、
    `ctx.maisaka.proactive.trigger`、`ctx.chat.get_stream_by_group_id`、`ctx.paths.data_dir`
    签名未变，插件无需改业务代码。

## [2.2.0] - 2026-10-25

### 新增

- **赞助查询工具 `query_sponsor_amount`**：向 planner 暴露一个工具，可查询赞助人的累计赞助金额。
  - **金额按敏感信息处理：只允许查询调用者本人**，查别人一律返回「该赞助人的赞助金额属于隐私信息，不方便透露」
  - `sponsor` 传自己的昵称或 QQ 号 → 返回本人的**累计次数、累计金额、最近一次时间、按金额排名**
  - 不传 `sponsor` → 只返回整体汇总（赞助人数 / 人次 / 总额）+ 调用者自己那一条，**不提供公开排行榜**
  - 调用者身份取自工具上下文的 `user_id`；拿不到时直接拒绝，不返回任何明细
  - 匹配顺序：QQ 号精确 → 昵称精确 → 昵称/QQ 号子串；命中多人时只列昵称、不列金额，也不泄露他人 QQ 号
  - 数据由 `vw50_sponsors.json` 的明细按 `user_id` 聚合，同一人多次赞助正确累加
  - 工具描述里写入隐私约束，模型被问到别人金额时会委婉拒绝而不是编造
  - 新增配置 `sponsor.query_tool_enabled`（默认 `true`）可关闭该工具

## [2.1.1] - 2026-10-19

### 修复

- **管理命令默认对所有人开放**：`admin_qq_ids` 默认为空时 `_is_admin()` 原先直接返回 `True`，
  导致 `/vw50_test`（可手动触发 vw50 自动流程，并让模型经 `send_payment_code` 发出收款码）
  与 `/vw50_status`（可读取 stream_id、attempt、赞助条数等内部状态）在开箱默认状态下对任意
  群成员/私聊用户可用。现统一改为 **fail-closed**：管理员列表为空时所有管理命令一律拒绝，
  并提示"插件未配置管理员"。`_is_admin_strict` 已合并进 `_is_admin`，不再存在两套判定。

### 变更

- **`config.toml` 不再纳入版本控制**：按官方文档
  「插件源码仓库以 `config_model` 为配置定义，`.gitignore` 应包含 `/config.toml`」，
  将 `/config.toml` 加入 `.gitignore` 并从版本控制中移除（`git rm --cached`）。
- 新增 **`config.example.toml`** 作为仓库内的配置模板，含字段含义与管理员必填说明；
  安装后实际生效的 `config.toml` 仍由 Runner 依据 `config_model` 自动生成与维护。

## [2.1.0] - 2026-10-18

### 新增
- **赞助录入指令** `/vw50 金额 @成员`（仅插件管理员）：录入一次群友赞助，并让麦麦在当前会话公开感谢。
  - @ 目标自动从消息的 at 段解析（`data.target_user_id`，显示名按 群名片 → 昵称 → QQ号 兜底），无需手打名字。
  - 金额校验：`0 < 金额 ≤ sponsor.max_amount`（默认 100000），支持两位小数。
  - 命令拦截消息（`intercept_message_level=2`），不进入 AI 处理链。
  - 同一人多次赞助**按明细累加**，话术里会带上「累计第 N 次 / 共 X 元」。
  - 同一人 `sponsor.repeat_trigger_interval_sec`（默认 60s）内重复录入只记明细、不再触发发言。
  - 感谢要求注入 **replyer** 的 `extra_prompt`（真正生成文案的组件），并通过
    `maisaka.proactive.trigger` 把这一轮推到 planner 发言；待感谢状态在发送成功或
    `sponsor.thanks_ttl_sec`（默认 120s）到期后清理，replyer 重试期间仍保留要求。
  - 管理员列表为空时赞助录入一律拒绝（fail-closed）。

### 移除
- **删除历史语录功能**：不再通过 `chat.receive.before_process` 采集群友文案，不再在触发时概率性参考语录。
  连带移除 `quotes` 配置节、`vw50_quotes.json`、`/vw50_quotes` / `/vw50_quote_add` / `/vw50_quote_edit` / `/vw50_quote_del` 四条命令。
  插件从此不再读取任何群聊正文。

### 变更
- 运行数据改存统一持久化目录 `<模块根>/data/plugins/com.octmicy.vw50/`（`ctx.paths.data_dir`），
  旧版放在插件目录的 `vw50_state.json` 会在首次读写时自动复制过去；拿不到 `ctx.paths` 时回落插件目录。
- `.gitignore` 排除 `vw50_state.json` / `vw50_sponsors.json` / `vw50_quotes.json`，避免群友 QQ 号与聊天原文误提交。

### 说明
- 感谢话术不要求模型写 `@`：replyer 的输出会被主程序整体当作纯文本发送，写 `@` 不会变成真实提及。
- 周四自动流程与赞助感谢互不干扰：前者走一次性 `_replyer_armed`，后者走独立的待感谢队列。

## [2.0.2] - 2026-09-16

### 修复
- 适配 MaiBot 1.2.0 的 Item-first 上下文契约：`maisaka.planner.before_request` 的入参已由 `messages` 改为 `items`（Context Item 列表）+ `item_schema_version`，插件原先按 `messages` 前置 system 消息的注入方式会静默失效（只打一条 warning，提示词永远进不去，导致周四定时任务里 planner/replyer 收不到「网络抽象文案大师」指令）。
- planner 提示词改为注入 Context Items：优先并入最后一条 `SystemMessageItem` 的最后一个文本片段（不新增 system 消息、不把字符串 content 变成多段 content 列表）；没有 system item 时在列表最前面插入一条新的 `SystemMessageItem`。
- 保留旧版 `messages` 回退分支，按 kwargs 里实际存在的键判断走哪条路，新旧主程序双兼容。
- 注入失败（既无 `items` 也无 `messages`）时不消费 Hook 武装，保留到下一次 planner 请求，避免白白错过一次注入机会。

### 说明
- 除 planner 注入外，其余 Hook 与能力经核对在新版主程序/SDK 下契约未变：`maisaka.replyer.before_request` 仍有 `extra_prompt`；`send_service.after_send`（`message` + `sent`）、`chat.receive.before_process`（`message`）不变；`send.text/image/hybrid`、`maisaka.proactive.trigger`、`chat.get_stream_by_group_id`、`@Tool` 返回值（`{content}`）与 `@Command` 三元组均不变。
- SDK 2.8.0 → 2.8.1 为版本号变更，源码内容一致，不构成破坏性变更。

## [2.0.1] - 2026-07-11

### 修复
- 修复 SDK 2.7 已自动拆包 `chat.get_stream_by_group_id` 返回值，而插件仍按旧版 `{success, stream}` 外层结构解析，导致明明存在的目标群始终被误判为“暂无聊天流”、定时任务永远无法触发的问题。
- 群号解析同时兼容 SDK 2.7 的直接 stream 字典和旧 SDK 的包装结构，并在解析成功时记录明确日志。
- 配置热更新时重新读取持久化状态，确保手动修复或重置 `vw50_state.json` 后无需重启整个 MaiBot。

## [2.0.0] - 2026-07-11

### 新增
- 收款码配置改为 WebUI 多选平台、默认平台下拉框和各平台文件名输入框；保留旧版 `[[payments.codes]]` 回退兼容。
- 调度、触发时间、语录概率和数量配置增加有效范围校验，避免非法值导致插件静默失效。

### 修复
- 调度循环遇到单次异常后会等待 5 秒继续运行，不再永久退出。
- 主动任务入队失败时清理 Hook 武装和检测窗口，并撤销本次重试时间，允许后续尽快重试。
- replyer 提示改为 planner 注入后的单次短窗口，不再污染同一群后续两小时的普通聊天。
- 文案完成判定改用 `send_service.after_send` 且要求 `sent=true`，不再把“消息构建成功但实际发送失败”误判为完成。
- 配置不可用时管理员校验改为拒绝执行，避免管理命令意外失去权限保护。
- 修复语录关键词大小写匹配、损坏状态字段容错和收款码冷却倒计时显示 0 秒的问题。
- 工具平台参数改为 `payment_platform`，避免与 Host 自动注入的聊天平台 `platform="qq"` 冲突；微信/支付宝等旧参数仍兼容。

## [1.9.0] - 2026-07-09

### 新增
- **插件管理员**：`[plugin].admin_qq_ids` 配置管理员 QQ 号列表。
  - 管理命令（`/vw50_test` `/vw50_status` `/vw50_quotes` `/vw50_quote_add` `/vw50_quote_edit` `/vw50_quote_del`）仅管理员可执行。
  - 非管理员调用会提示「你不是插件管理员，无权使用此命令」。
  - `admin_qq_ids` 留空时不校验（兼容旧配置，不推荐生产使用）。
  - 从 Command kwargs 的 `user_id` 取调用者 QQ 号做校验。

## [1.8.0] - 2026-07-09

### 新增
- **语录库管理命令**：可在群里直接查看/添加/修改/删除从群友收集的 vw50 文案。
  - `/vw50_quotes [页码]` — 分页展示语录（每页 10 条，带序号）
  - `/vw50_quote_add <文案>` — 手动添加（自动去重）
  - `/vw50_quote_edit <序号> <新文案>` — 修改指定序号
  - `/vw50_quote_del <序号>` — 删除指定序号
- `/vw50_status` 增加语录库条数展示。
- 抽出 `_save_quotes` / `_format_quotes_list`，方便命令与自动收录共用落盘逻辑。

## [1.7.0] - 2026-07-09

### 变更
- **统一收款码配置**：删除原 `[payment]` 单一收款码节（与 `[[payments.codes]]` 冲突），只保留 `[[payments.codes]]` 分平台列表。旧 `[payment]` 配置需迁移到 `[[payments.codes]]` 条目。
- **默认收款码标记**：`PaymentCode` 新增 `is_default` 字段，列表里某条设 `is_default = true` 即为默认码（工具不传 `platform` 时发这条）。没有标记默认的则用列表第一条。
- **提示词可见平台列表**：planner 提示词新增 `{platforms}` 占位符，运行时替换成已配置的平台列表（如「wechat、alipay」）；replyer Hook 同步把可用平台告诉模型，群友指定某平台时模型可在工具调用里传对应 `platform` 参数。
- 重构收款码查找：抽出 `_find_code(settings, platform)`（按 platform 匹配，空则取 is_default 或第一条）+ `_available_platforms(settings)`；`_load_payment_code_base64` 与 `_caption_for` 都基于它。

### 迁移指南（从 1.6）
- 把原 `[payment]` 节的内容迁到一条 `[[payments.codes]]`，给它加 `platform = "wechat"`（或其他名）和 `is_default = true`。
- 删除 `[payment]` 整节。

## [1.6.0] - 2026-07-09

### 新增
- **多平台收款码**：新增 `[[payments.codes]]` 列表配置，每条对应一个平台（微信/支付宝/自定义），含 `platform`/`source`/`file_path`/`base64_file`/`caption` 五个字段。
- `send_payment_code` 工具新增可选 `platform` 参数（如 `wechat`/`alipay`）：指定时从 `[[payments.codes]]` 匹配对应平台收款码；不传则发 `[payment]` 默认收款码。
- 平台专属 `caption` 留空时自动回退到 `[payment].caption`。

### 变更
- 重构收款码读取：抽出 `_read_code_from_config(code)` 统一处理单个收款码配置；`_load_payment_code_base64(settings, platform)` 按 platform 选配置；新增 `_caption_for(settings, platform)` 取对应文案。
- 工具日志带 platform 标识，便于排查。
- config.toml 加 `[[payments.codes]]` 微信/支付宝示例条目（取消注释配置文件后启用）。

## [1.5.0] - 2026-07-09

### 修复
- **WebUI 加载失败**：把 base64 字符串直接填到 config 或 webui 会撑爆 toml/JSON 并导致 webui 渲染崩溃。改用新方案 `source="base64_file"`：base64 内容存到独立 .txt 文件（如 `payment/code.txt`），config 字段只填短文件名，从根本上避免大字符串进 toml/webui。

### 变更
- 新增 `source="base64_file"` 模式 + 配置项 `[payment].base64_file`（默认 `code.txt`），插件从 `payment/<base64_file>` 读出 base64 内容（自动清洗空白/换行/data URI 前缀）。
- **删除** 原 `[payment].base64` 字段（`input_type: textarea` 是 webui 渲染崩溃的元凶）。已有 base64 内容请改存到 `payment/code.txt`。
- 默认 `source` 改为 `"base64_file"`，新用户开箱即用安全方式。
- `payment/说明.txt` 更新使用指引。
- 未知 source 改为直接返回空串+警告，不再做危险回退。

## [1.4.0] - 2026-07-09

### 变更
- **收款码附带文案改为通用版**：`[payment].caption` 默认值从 `"V我50，请我吃肯德基疯狂星期四~🍔"` 改为 `"这是麦麦的赞助/收款码，感谢你的支持~"`。原因：收款码不只在 vw50 场景发送（群友主动索要、打赏等都可能），文案应保持中性，不绑死 V我50/疯狂星期四 等特定场景。`hint` 也同步调整。

## [1.3.0] - 2026-07-09

### 变更
- **文案与收款码解耦**：用户需求：周四 11 点后只要发过一次「V我50/疯狂星期四」相关文案即视为当天 vw50 完成；收款码由模型/群友通过 `send_payment_code` 工具完全自由调用，**不再受窗口/标记影响**，不会抑制周四自动触发。
- **新增文案检测 hook**：`send_service.after_build_message` Hook(OBSERVE)，在触发后 2h 窗口内，检测该流命中 `prompt.detect_keywords` 关键词的消息，命中即标记 `copy_sent` → 调度循环停止重试。窗口限制避免别人/麦麦普通聊天误判。
- **send_payment_code 工具重构**：移除 `in_flow` 概念与 `copy_sent/code_sent` 联动，改为纯全局节流（`_TOOL_COOLDOWN_SEC` 默认 60s）防刷屏；任何时候调用都直接发收款码，不标记 vw50 自动流程完成。
- **scheduler 判定**：只查 `copy_sent`（文案已发）；不再因 `code_sent` 跳过。
- **新增 `prompt.detect_keywords` 配置项**（默认 9 个关键词，含 V我50/疯狂星期四 等），可在 config 自行调整。
- **planner_prompt 提示词措辞微调**：从「收款码会由系统自动附上」恢复为「调用 send_payment_code 工具发收款码」，回到 v1.2 表述（与用户最新指示一致）。

## [1.2.0] - 2026-07-09

### 变更
- **恢复模型自己调用 send_payment_code 工具发收款码**：上版用插件自动附码绕开弱模型 `[send_payment_code]` 文本 bug，但用户希望模型自己调工具。改回：提示词明确「调用工具而不是把工具名当文本打出来」，由模型在 vw50 流程窗口内自己调 `send_payment_code` 发码。弱模型若调不动需自行升级模型/换强模型，插件不再做兜底附码。
- **planner 提示词换成用户自定义的「角色与任务」模板**：扮演「网络抽象文案大师」生成疯狂星期四整活文案；要求越抽象越好；结尾必须出现「V我50」等类似转账50的核心诉求，转折要极其生硬（反差越大越好）；字数不超过 100 字。`{campaign}` 与 `{attempt}` 占位符仍支持。
- replyer 同步注入「角色与任务」模板 + 工具调用提醒，确保最终输出文案符合规范。
- 移除 `[prompt].auto_attach_code` 字段（不再使用自动附码）；[prompt] 段只剩 `campaign` 与 `planner_prompt` 两项。
- 移除 `send_service.after_build_message` Hook 与附码相关代码（`_ATTACH_AFTER_SPEAK_SEC` / `_FALLBACK_DELAY_SEC` / `_bot_spoke` / `_attach_tasks` / `_schedule_attach` / `_delayed_attach` / `_do_attach`）。
- 调度循环判定条件改为「copy_sent 或 code_sent」任一命中即跳过（`code_sent` 命中通常由群友主动索引起，不影响周四触发）。
- 修复 codex 改坏的中文注释（多处被替换为 `?`）。

## [1.1.0] - 2026-07-08

### 修复
- **严重 bug**：弱模型（如 sensenova-flash-lite）把 `[send_payment_code]` 当文本输出到消息里。根因是 MaiBot 工具为 deferred tool，弱模型调不动。改为：自动流程提示词完全不提工具名（并明确禁工具名/方括号、收款码由系统自动附上），由插件自己发码，不再依赖模型调工具。
- 文案质量：提示词 + replyer 双重要求不少于 50 字、抽象无厘头（先讲离奇段子再反转到 V我50）、不乞讨语气。

### 新增
- 自动附收款码：`send_service.after_build_message` Hook 检测到麦麦发出文案后 3 秒自动附收款码图片；90 秒没说话则兜底发完整「caption+收款码」。
- 历史语录：`chat.receive.before_process` Hook 自动收集群友的疯狂星期四文案到 `vw50_quotes.json`；触发时按 `quotes.use_probability` 概率取一条作为参考给模型（可借鉴改写或原样发出）。新增 `[quotes]` 配置节。
- 收款码专用文件夹 `payment/`（`source="file"` 时 `file_path` 留空自动找第一张图）。

### 变更
- 发送检测信号改为「收款码已发出」（插件附码/工具调用/兜底），彻底移除关键词检测，不会被别人/普通聊天误判。
- `send_payment_code` Tool 保留供群友主动索要（需模型支持工具调用），自动流程不再依赖它。

## [1.0.0] - 2026-07-05

### 新增
- 首个版本：麦麦 vw50 赞助插件（「vw50」= 肯德基疯狂星期四「V我50」梗）。
- 每周四（可配置 `schedule.target_weekday`）11:00 后自动触发 planner 生成「疯狂星期四 V我50」文案并附上收款码。
- 上下文注入双 Hook：`planner.before_request` 向 messages 前置 system 提示词；`replyer.before_request` 向 extra_prompt 追加要求。
- 目标群只需填 QQ 群号（`target.group_ids`），插件用 `chat.get_stream_by_group_id` 自动解析成内部 stream_id，带缓存。
- 收款码双来源：本地文件或 config 内联 base64。
- 未发送重试：每 30 分钟（可配置）重试一次，直至发送成功。
- 上下文感知：每次提醒注入「第 N 次」上下文，状态持久化到 `vw50_state.json`，跨重启不丢失。
- 非目标日静默：每天约两次低频巡检是否到了目标日，非目标日不发消息。
- `send_payment_code` 工具：群友想赞助时可经 AI 调用发送收款码。
- 调试命令：`/vw50_test` 手动触发、`/vw50_status` 查看当日状态。
