# Fork changes / 分支修改日志

## 2026-11-26 — 检测思考档可在页面设置（低/中/高），默认低

- 之前是把 `reasoningEffort` 硬写在 bridge 默认值（`DIC_REASONING_EFFORT`，默认 `low`），只能改环境变量。现在做成页面里可选的设置项。
- 主机侧：`plugin/bridge.mjs` 增加 `let preferredReasoningEffort`、`get reasoningEffort()`、`setReasoningEffort(value)`；取值优先级 `input.params.reasoning_effort` → `input.target.reasoningEffort` → `preferredReasoningEffort` → `DEFAULT_REASONING_EFFORT`。
- 主机侧：`plugin/index.mjs` 新增 `GET/HEAD/POST /dsh-intelligence-check/api/policy`（仅 owner peer）：GET 返回 `{reasoningEffort}`，POST 只接受 `'' / low / medium / high` 并写入 `$DSH_HOME/dsh-intelligence-check/policy.json`，启动时读回。**不走 Go 后台的 `/config`**，避免被后台 config 结构拒绝。
- 前端：`SettingsDialog` 增加「检测思考档」分组（低/中/高，默认低）；保存时先 `POST /policy` 再 `act('/config')`；`draft` 初始与打开设置时都用当前 policy 覆盖。
- 验证：本地测试脚本用假 llm 捕获 `llm.stream` 的 opts —— 默认=low、set 高→high、请求 params 覆盖=low、target 覆盖=medium、清空→low，全 PASS；maxTokens=32768 仍生效。

## 2026-11-26 — 检测记录显示用时、修「重新检测页面上下晃」、勾选模型一键检测

- 用时：后台没有 duration 字段，改为前端按「发起请求 → 出现新的完成记录」估算，存 `localStorage['dic-durations']`；记录行用量列显示「用量 · 用时 Xs」，表头改「用量 / 用时」，回答页 meta 也追加用时。运行中把轮询从 3000ms 加密到 800ms 以便及时捕捉完成时刻。
- 页面上下晃：根因是 `.dic-notices`（错误/提示横幅）是纵向 flex 的一项，重新检测时横幅出现、4 秒后消失会挤压 `.dic-main` 高度，滚动位置随之跳动。改法：`.dic-page` 加 `position: relative`，`.dic-notices` 改 `position: absolute; top:56px; right:20px; pointer-events:none`（悬浮层，不再占布局高度；内部控件 `pointer-events:auto`）。
- 勾选一键检测：模型监测表新增首列复选框 + 顶部「全选 / 检测勾选的 N 个模型」条；`runPicked()` 按勾选顺序逐个 `POST /action`，每个成功都记一次用时追踪。
- 事故记录：本次先用 PowerShell `Get-Content -Raw | -replace | Set-Content -Encoding UTF8` 改 `client.js`，PS5.1 以 ANSI/cp936 读 UTF-8 导致整份中文变 mojibake（且不可逆）。处置：从 release `v0.3.4` tarball 取回原始 `plugin/client.js`（120569B，SHA256 87A1C99C…，与安装基线一致）作为干净底稿，用 node 重放脚本重放全部补丁；损坏文件留存为 `client.js.bak-corrupt-20261126`。教训：**永不使用 PowerShell 文本管道处理带中文的 UTF-8 源码，一律 node fs 或 edit**。
- Validation: 安装副本 `plugin/client.js` `node --check` 通过（130133B），`fffd`（替换字符）计数 0；重挂插件后后端 `/health` 204、`/api/state` 200，实跑一条检测 `passed`（stop，正文 839 字）。前端视觉与交互仍需刷新页面后人工确认。

## 2026-11-26 — 空回答根因：推理 token 吃光输出预算，检测请求强制 reasoningEffort=low

- 复现证据（直连某镜像 `/v1/chat/completions`，同一 milk 题）：
  - 默认（不带 reasoning_effort）：`finish=length`，completion 8192，`reasoning_tokens=8192`，正文为 0；
  - 带 `reasoning_effort: "low"`：`finish=stop`，completion 7516（reasoning 7180），正文 1057 字。
  → 空回答不是「max_tokens 没有调大」，而是模型把 8192 输出预算全部花在思考上，正文还没开始就被截断。部分镜像会把输出硬顶 8192，请求 32768 也会被截断。
- 改动 `plugin/bridge.mjs`：新增 `DEFAULT_REASONING_EFFORT`（默认 `low`，可用环境变量 `DIC_REASONING_EFFORT` 覆盖）与 `reasoningEffortOf(input)`（优先 `input.params.reasoning_effort`，其次 `input.target.reasoningEffort`，否则默认）；`llm.stream({...})` 增加 `reasoningEffort`。
- 端到端验证（走后端 `/api/action` 实跑，插件重挂后新后端进程）：镜像 A `passed` 848 字 `stop`；镜像 B `passed` 1104 字（output 9314，说明该家认得更大的 max_tokens）；镜像 C `failed` 但已有 284 字正文、`stop`（属于答错，不再是空回答）。
- 注意：`low` 会让被测模型思考更少，评测口径随之变化；要恢复原样可设 `DIC_REASONING_EFFORT=` 空或删掉该字段。
- Go 后台 `internal/.../transport.go` 有硬编码 `DefaultMaxTokens=8192`，靠 `Math.max(请求值, 32768)` 兜住；未改 Go。

## 2026-11-26 — 检测记录的结果列显示具体失败原因

- 现象：检测记录只显示「未通过 / 空回答 / 检测不可用」，看不出具体原因。
- 改动：`plugin/client-core.mjs` 新增 `resultReason(record)` 与 `errorSummary(record)`：
  - 空回答且 `finish = max-tokens` → 「达到 max_tokens 上限（思考用尽预算）被截断」；
  - 空回答其它情况 → 「模型没有返回正文内容」；
  - 不可用/失败 → 错误码中文标签 + 原文（若原文是 HTTP 错误 JSON，抽出 `message（code）`，如「认证或余额错误：Insufficient account balance（INSUFFICIENT_BALANCE）」、TRANSPORT →「传输中断：Stream ended without finish_reason」）；
  - truncated → 「回答被截断，正文不完整」；failed → 「判定未通过最终答案校验」。
- 展示位置：检测记录列表的「结果」徽标下一行（单行省略 + title 悬浮全文）；详情区展开时的状态行；质量题库回答页的红色横幅（现在空回答也显示原因，之前对 empty 完全不显示）。
- 注意：部署副本的 `plugin/client.js` 与克隆仓库重建产物不一致（安装副本 120569B / 本地重建 131164B），说明安装副本不是由本仓库当前源码构建的；因此部署时直接改生成文件 `plugin/client.js`，同时把等价改动同步进 `client-core.mjs` / `client-panel.js` 以便 fork 构建。
- Validation: `node --check` 三个文件全过；`resultReason` 用 9 条样例（empty/max-tokens、empty/stop、AUTH 403 JSON、TRANSPORT、passed、failed、cancelled、truncated、普通错误原文）跑过输出符合预期；未做浏览器视觉验证。

## 2026-11-26 — 上限从 16384 抬到 32768，并强制下限

- 现象：11-26 07:52 一轮检测里镜像 A / B / C 三条仍是「空回答」，`output_tokens` 恰好 8192、`finish` = `max-tokens` —— 说明 8192 的上限又回来了（部署副本的 `bridge.mjs` 里 `DEFAULT_MAX_TOKENS = 8192`，且没有 `Math.max` 下限，之前的 16384 补丁只落在源码分支、没进部署副本）。
- 反证：同轮镜像 D `output_tokens` 14121（passed）、镜像 E 19798（流断），都超过了 8192 —— 有些厂商根本不理会 `max_tokens`，所以「抬上限」只对听话的镜像（A/B/C 这类）有效。
- 改动：`DEFAULT_MAX_TOKENS` 16384 → 32768，保持 `Math.max(请求值, DEFAULT_MAX_TOKENS)`；16384 仍不够（已出现 14121 / 19798 的通过样本）。
- 另注：`finish = max-tokens` 时现显示「空回答」不准确，应显示「预算耗尽」，但那是 Go 侧判词（需重编译 quality-check.exe），本次不改。
- Validation: `node --check` 通过；效果需重启 DSH 后由下一轮自动检测确认。

## 2026-11-24 — Grade the answer, not one literal token

- 误判根因：`internal/check/client.go` 只用一条正则 `(\d+\.?\d*)\s*(inches|inch|英寸)` 取**最后一个**匹配跟 `46.24` 比字面。模型答对时的常见写法 `\boxed{46.24\text{ inches}}` 中间隔着反斜杠，正则匹配不上；而答对后顺手补一句「约 3 英尺 10.24 英寸」，最后一个匹配就成了 `10.24`。实测 16 条记录里，9 条真写出了答案，其中 **5 条被判 failed 是误杀**。
- 判分改为按「最终答案」语义读，四级信号：
  1. 显式 `\boxed{…}` 里的值只要等于正确答案就通过——模型有时会把中间结果也框起来，所以框内不符时**不否决**，继续往下判；
  2. 最后一个「final answer / answer / 结论 / 答案 / 因此 / 所以 / thus / therefore」标记之后**第一个**数——模型在这里声明自己的结论，即使前文草稿里出现过 46.24，写了别的也照样判失败；
  3. 最后一个带英寸单位的数；
  4. 全文最后一个数。
- 比较按**三位有效数字**：`46.2`、`46.24`、`46.2426` 视为同一答案，`46.236` 也算对；判分前先剥离 `**`、`$`、反引号与 `\text{…}` 一类的 LaTeX 包装，并去掉千位分隔符。
- `cmd/quality-check/main_test.go` 原本假设 POSIX：产物名不带 `.exe`、断言 `0o600` 权限位、用 `SIGTERM` 关进程。改为按平台分支，Windows 上跳过只在 POSIX 成立的那三处。
- 新增 `internal/check/client_test.go`，15 条用例里 4 条是真实存下的答案原文（含被误杀的 `\boxed{46.24\text{ inches}}` 加「约 3 英尺 10.24 英寸」那条）。
- Validation: 旧判分下新用例红（6 条失败），换新判分后绿；`go vet ./...` 干净，`go test ./...` 全过（`cmd/quality-check` 与 `internal/check` 两个包）；重编译的 `bin/quality-check.exe` 通过 `/health` 与 `/api/state` 冒烟；端到端实跑一轮牛奶题（deepseek-v4.1-flash-1017 类模型），答案正是 `\boxed{46.24\text{ inches}}` + 「约 3 ft 10.24 in」的写法，判定 **passed**。需要 Go 1.27.4 工具链（本地安装，未进 PATH）。

## 2026-11-24 — Stop the empty answers and the "switch does nothing" feeling

- 空回答根因：后台 Go 端 `transport.go` 的 `DefaultMaxTokens = 8192` 是硬编码，且 `service.go:536`／`modeltrace.go:107` 每次调用都显式送 `max_tokens`，所以桥接层的「默认值」根本不会被用到。推理模型光思考就能吃掉 8192，回答还没开始就被截断，记录因此是「空回答」。桥接层改为取**下限**：`Math.max(请求值, 16384)`，调用方自己要求更大预算时仍以调用方为准。
- 打开监测开关或全局自动检测时，立刻补跑一轮首轮检测并给出提示。原来只会在下一个间隔整点生效，而且每次改设置都会重新计时，看起来就是「勾了没反应」。纯函数 `core.autoKickTargets(state, change)` 决定该补跑哪些目标（关掉开关、或全局自动检测关着时不补跑）。
- 检测设置弹窗增加未保存守卫：有未保存改动时按 Esc、点遮罩或点关闭，先提示「有未保存的修改。再次点击关闭将放弃这些修改。」，避免改了预算/间隔却没保存。
- 测试套件适配新版 DSH 与 Windows：`requestRejection` 存根换成 handler 第三参 `peer`（缺失 peer 用 `null` 模拟，`undefined` 会被默认参数兜住），POSIX 专供用例在 win32 跳过。
- Validation: 插件测试 36 项 → 28 通过、8 跳过（均为 POSIX 进程观测/直接 spawn shebang 的用例）、0 失败，含新增的 5 项 `autoKickTargets` 用例与 4 项桥接预算用例；`scripts/build-client.mjs` 重建 `plugin/client.js`。上限改动的端到端效果需重启 DSH 后由下一轮自动检测确认（部署环境无可用 node 运行时，未能在部署后再跑一次测试）。

## 2026-11-24 — Follow the current conversation model

- 主灯仅匹配当前对话的 provider/model；订阅 DSH 会话 mainView 及官方模型选择目录，切换会话或模型即时更新，Auto effort 不影响匹配。未测灰色，无法确定模型明确显示未知，不借用其他模型的结果。
- 悬停列出所有检测模型各自的最近状态（运行优先），保留复测通过、调用异常与待人工评审说明；断联清除旧绿灯。只读现有状态，不触发模型调用。
- Use the same per-session model directory as the composer, including resolved default routes; subscribe to session and model switches and dispose subscriptions on unmount. Focused tests cover strict route matching, unknown/untested, switches, cleanup and the rendered tooltip.

## 2026-11-24 — Persistent sidebar quality indicator

- Replace the existing sidebar entry's static icon with a persistent colored status lamp and accessible tooltip (target, prompt, timestamp). The existing entry still opens the quality page.
- Read existing state sequentially every three seconds; no model requests or automatic-check settings are changed. Dispose polling on unmount and clear old success on connection failure.
- Running checks take priority across targets; otherwise summarize the latest quality record. Distinguish passed, same-target/prompt failed-then-passed, failed, call/connection error, manual review and untested/cancelled. Exclude fingerprint challenges from quality verdicts.
- Validation: focused indicator state tests and client component tests; rebuild generated client artifact. Browser visual verification requires a refresh after deployment.

## 2026-11-23 — Current DSH compatibility and catalog recovery

Based on upstream v0.3.4 (29801b2).

- Replace removed `connection.requestRejection` with the authenticated WebServer handler's owner peer check. Required route authentication remains enabled.
- Report provider catalog errors; preserve the previous catalog when every provider fails.
- Refresh the owner's catalog on state reads to recover missed startup synchronization. Coalesce concurrent refreshes, cache successful synchronization for 30 seconds, and retain errors during a 10-second failure cooldown.
- Catch initialization/event synchronization errors and return state-request errors through the existing 503 response. Write a credential-free catalog diagnostic (time, PID, owner status, model count).

中文：修复新版 DSH 删除认证接口导致的 HTTP400；为模型目录同步补错误诊断、页面读取兜底、并发合并、成功缓存与失败冷却；全部提供方失败时保留旧目录。未改变题库和评分规则，未开启自动检测。

Validation: syntax check and focused checks for provider error reporting, all-provider failure, concurrent refresh/cache, owner access and missing-peer 403. Live desktop host returned six models. A manually added DeepSeek target completed milk: first answer 48.00 failed; its automatic independent retest answered 46.24 and passed. Browser visual confirmation remains pending. The original startup desynchronization trigger has not been conclusively identified. No claim is made that one question establishes model identity or overall intelligence.

## 2026-11-26 — Record selection, deletion, and model ranking

Installed bundle UI changes (pluginclient.js):

- Each detection record row gained a checkbox; the history toolbar gained "全选当前页" and "删除选中的 N 条". Deletion reuses the existing backend route `POST /results/clear` with an id array (the backend still has no per-id delete route: `/api/results/<id>` answers 404/405).
- New "模型排位" panel on the 模型监测 page: groups finished records by provider/model, and ranks them by combined score = 0.5 × pass rate + 0.25 × speed score (1/(1+avgSeconds/60)) + 0.25 × token score (1/(1+avgTokens/20000)). Records without timing or usage data are excluded from those averages instead of counting as zero.
- Record grid gained a 34px checkbox column; the container-query layout now places the checkbox in its own area instead of overflowing.

中文：检测记录每行加了勾选框，历史区加了「全选当前页」「删除选中的 N 条」（复用后端 `/results/clear` 的 ids 批量删除，后端没有按 id 单删路由）；模型监测页新增「模型排位」，按通过率、平均用时、平均用量综合打分排序，缺用时或缺用量样本不按 0 计入。

Validation: `node --check` passes; UI strings present in the served bundle (135048 bytes); plugin remounted (disable/enable twice, both applied); backend /health 204 after remount. No browser visual confirmation yet, and the delete path was not exercised against real records to avoid destroying user data.


## 2026-11-26 - Vision capability probe (phase one)

New "Vision probe" tab on the model-quality page, plus host-side plumbing:

- `plugin/vision.mjs` (new): `createVision({ llm, attachments })` exposes `listModels(force)` and `run({ provider, model, samples, reasoningEffort })`. Images travel through `attachments.admitPromptContent()` and the admitted blocks go straight into `llm.stream()` messages, so the provider sees a real image part rather than text.
- `plugin/index.mjs`: two routes, `GET /api/vision/models` and `POST /api/vision/run`. Failure replies are plain text so the panel can show the provider's own message.
- `plugin/client.js`: canvas-generated probes. Group A draws one random two-character Chinese phrase (checks the image actually reached the model); group E writes a false count on the card but draws the true number of dots (checks whether the model reads the pixels or the text). Three images per run, no persistence, manual model selection.
- Verdict matrix: unsupported image input / all calls failed / image never reached the model / real vision / suspected OCR proxy / off-topic (suspected fake vision) / partially capable / unstable.
- Group B/C/D/F probes, sample archiving and ranking integration are out of scope for phase one.

Validation: `node --check` on all three files passes; 27 front-end assertions and 15 host assertions pass against fake canvas / fake llm / fake attachments; plugin remounted and reports active; routes cannot be curled because owner auth answers 401 outside the page. Browser confirmation pending.
