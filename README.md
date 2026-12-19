# DS 助手（自托管 PWA）

官方 [chat-demo](https://github.com/deepseek-ai/chat-demo)（MIT）的二次封装。当前 **增强 v4.2.3**：在 v4.1.1 的上下文压缩 / 普通·DSH 聊天模式之上，新增「被 API `refusal` 撤回的流式草稿本地保留」。v4.1.1 之前的历史见 git log。

## v4.2 被撤回草稿保留（refusal rescue）

DeepSeek API 有时先流式吐出完整正文，最后在 `message_delta` 里以 `stop_reason: "refusal"` + `safety_tokens` 把整楼撤掉；官方前端会清空 `blocks` 并把消息显示成固定拒答。v4.2 在 `compact.js` 的 fetch 返回端用 `response.clone()` **只旁路观察 SSE**（不改请求、不改原响应、不重试）：

- 从 `content_block_delta` 的 `text_delta` 拼回正文；只在最终 `stop_reason === "refusal"` 且文字非空时写入 `localStorage['dsc-drafts:v1']`。
- 只存在本机，最多 12 篇，相同正文去重；原文仍保持官方拒答状态，草稿是单独的本地资料，不伪造 API 结果。
- v4.2.1 起左下原有徽标在存在草稿时变成橙色「草稿N · 模式」，不再额外叠一个会挡输入按钮的药丸，也不压到居中提示语；有草稿时点徽标会直接滚到面板底部「被平台撤回的草稿」卡：显示文字、时间、模式、safety_tokens，可复制、翻更早/更新、清空。
- 一检测到 refusal，会保存后自动拉开该面板滚到草稿卡，避免用户看到拒答时以为字全丢了。
- 调试 API：`window.__dsc.drafts()`、`lastDraft()`、`clearDrafts()`；`info().drafts` 是数量。
- 本机 Node 测试 `G:\\ds\\pwa\\test-compact-v4.mjs` 现 **14 项全过**（原 11 + 草稿捕获 / 正常回包不保存 / 空 refused 不保存+去重+清空）。

## 当前模型

App 请求模型名固定为 `deepseek-flash`。DeepSeek 官方在 2026-12-14 把这个别名指向 **DeepSeek-V4.1-Flash-1214**（[更新日志](https://api-docs.deepseek.com/zh-cn/updates/)、[模型与价格](https://api-docs.deepseek.com/zh-cn/quick_start/pricing)）。所以现在实际用的是 1214；以后官方把别名升级到新版，App 会自动跟着走，不能在 App 里钉死旧 checkpoint。

- 模型上下文：1M token；最大输出 384K token；默认开启思考模式。
- 页面左下角的小徽标显示当前模式：`DSH 聊天 · 1214` 或 `普通 · 1214`，点开可以切换模式和查看压缩状态。

## 会话模式：普通 / DSH 聊天（v4.1）

面板里的「会话模式」现在是两个按钮，点击即时切换并保存到 `dsc-enh:settings.mode`：

| | 普通模式 | DSH 聊天模式 |
|---|---|---|
| 深度思考 | 关闭（可手动开原生按钮） | 打开 |
| 智能搜索 | 关闭（可手动开原生按钮） | 打开 |
| 自动上下文压缩 | 关（可手动在面板打开） | 开 |
| 人格/日期提醒/联网读链接 | 官方 chat-demo 原样 | 同 DSH 0.3.0-rc.2 的 chat preset |

切换时脚本会点原生的「深度思考」「智能搜索」按钮，让它们和本地设置、面板显示同步；如果当前视图找不到按钮，至少把 `chat-demo:thinking`/`chat-demo:search` 持久值写对，下次打开生效。切换后你仍可手动动原生按钮和面板里的自动压缩，不会强行扳回去；再点一次模式按钮可恢复该模式默认值。徽标跟着变 `普通 · 1214` / `DSH 聊天 · 1214`。

仅新增「普通对话」和「DSH 聊天」；DSH 的「标准模式」能读写文件、跑命令，依赖本机宿主，PWA 里没有，所以没塞假的。

## DSH 聊天模式

对齐 DeepSeek Harness `0.3.0-rc.2` 的内置 `chat` preset（`dsh-web-app/presets/chat.patch.yml`）：

- 人格前缀：`该助手为DeepSeek，由深度求索公司创造。`
- 每轮的日期、星期、平台、语言提醒（原 App 已带）
- 只做对话 + 联网搜索 + 阅读链接；不加载文件、计划、终端、Skill 等工具
- 自动上下文压缩（本次重做，见下）

App 原生的「深度思考」「智能搜索」按钮照旧可用。DSH 的「标准模式」依赖本机文件/终端工具，浏览器 PWA 没有这层执行环境，所以没有假装挂载。

## 上下文压缩 v4（compact.js）

旧 v2 的问题：摘要请求没设置 `thinking`，`deepseek-flash` 默认思考把 `max_tokens: 900` 用掉，只存下 19 个字的残句；而且 60k 字符阈值相对 1M 上下文偏低，覆盖一前进就每轮重复摘要，大历史还会一次塞爆摘要请求。

v4 的改法：

| 项目 | v4 |
|---|---|
| 摘要请求 | `thinking: {type: "disabled"}`、`temperature: 0`、`max_tokens: 3200`；不再沿用对话人格，改用专用压缩器 system prompt |
| 阈值 | 默认 20 万字符（可选 6 万 / 20 万 / 35 万），至少保留最近 10 条（按轮开头对齐；太大时自动少留） |
| 摘要格式 | 四段式中文检查点：用户目标与偏好 / 关键事实与结论 / 重要细节 / 未完成事项与下一步，≤1500 字；增量合并已有检查点 |
| 分批 | 每批 ≤12 万字符、≤80 条消息，单条超长保留头尾；单次主请求最多 12 批，进度显示在徽标 |
| 只压一次 | 记忆卡记 `covered` 索引，下次只发送「记忆卡 + covered 之后的原文」，不会每轮重复摘要 |
| 可靠性 | `stop_reason=max_tokens`、过短/空摘要、HTTP 错误都不写坏卡并回落原文；120s 超时；记录可见错误；主请求不会被重发 |
| 索引 | 键改为首条用户消息全文的 64-bit 风格哈希，避免前 48 字相同撞卡；`covered` 前缀指纹校验，编辑旧会话后旧卡自动作废 |
| 旧卡 | 脚本加载时自动清掉 v2 的 `dsc-mem:*` 坏卡；面板里也有手动清理按钮 |
| 附件 | 带图片/文件等非文本块的旧消息暂不折叠，只压它前面的纯文本部分 |

本地设置（localStorage）：`dsc-enh:settings`（auto/threshold/mode）、`dsc-enh:status`（最近压缩结果）、`dsc-mem:v4:<hash>`（记忆卡）。聊天记录仍只存在官方前端的 IndexedDB `chat-demo` 里，压缩只在发送时改请求体，不改本地记录。

## 文件

| 文件 | 说明 |
|---|---|
| `index.html` | 入口；引 `compact.js?v=4.2.3`，service worker 以 `updateViaCache: none` 注册 |
| `manifest.json` | PWA 清单 |
| `sw.js` | v4.2.3：导航与 `compact.js`/`manifest.json` 网络优先，带 hash 静态资源缓存优先；清旧 cache |
| `compact.js` | 增强 v4.2.3：普通/DSH 聊天模式切换 + 状态面板 + 压缩 + refusal 草稿保留 |
| `icon-192.png` / `icon-512.png` | 图标 |
| `static/` | 官方前端构建产物（未改） |
| `LICENSE` | 官方 MIT 许可证 |

测试脚本在仓库外：`G:\ds\pwa\test-compact-v4.mjs`（`node G:\ds\pwa\test-compact-v4.mjs`，11 项 fixture 全过）。

## 更新说明

Service worker 旧 v3 对 `compact.js` 是缓存优先，第一次升级可能需刷新一次；新 SW 接管后 `compact.js` 已网络优先，所以后续更新重新打开或刷新即生效。面板打开后若看到 `增强 v4.2.3` 即已生效。
