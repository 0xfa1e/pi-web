# 这个 Fork 带了什么补丁

本仓库是 [agegr/pi-web](https://github.com/agegr/pi-web) 的 fork，本地生产服务跑的就是本目录
checkout 的 `local` 分支。上游不收我们带的这几个补丁，所以它们不参与上游同步、由我们自己长期维护。

## 分支模型

| 分支 / 标签 | 作用 | 规则 |
| --- | --- | --- |
| `main` | 上游纯净镜像 | 只允许 fast-forward 到 `upstream/main`，**永远不要在这里提交** |
| `local` | 实际部署的分支 | `上游某个 release tag` + 我们的补丁集 |
| `local-base` | 标签，指向 `local` 当前所基于的上游提交 | 每次同步后 `git tag -f local-base <新 tag>` |

随时查看我们究竟改了什么：

```bash
git log --oneline local-base..local     # 补丁清单
git diff --stat local-base..local       # 补丁改动面
```

## 补丁清单

1. **`feat(schedules): run prompts on a cron schedule`** — 设置页新增「定时任务」：一条 prompt、
   一个工作目录、一个 5 段 cron 表达式或一次性时间。每次触发都走 `startRpcSession`，也就是
   `POST /api/agent/new` 的同一个入口，所以一次运行就是一个普通会话，会出现在会话列表里并正常
   推流。计时器挂在 `instrumentation-node.ts`，不依赖浏览器标签页。
   退役任务每天扫一次（`pruneRetiredTasks`，窗口写在 `lib/schedule-runner.ts`）：**已执行的一次性任务留 3 天**、
   **已暂停的周期任务留 10 天**（可能还会恢复，所以宽一点），过了就从 `schedules.json` 和列表里消失；
   **启用中的周期任务永远不扫**，没到点的未来一次性任务也不扫。窗口传 0 或负数表示「永久保留」。
   扫描挂在 tick 里、内存里记 `lastPrunedAt`，所以服务重启后第一个 tick（30 秒内）会立即扫一次。
2. **`fix(settings): make section tabs equal width below the cap`** — 设置页 7 个 tab 低于 128px
   上限时按各自内容宽度收缩导致宽度不一，改成 `flex: 1 1 0` 均分。
3. **`fix(chat): show every assistant message timestamp in 24-hour time`** — 一条 assistant 消息
   只显示最后一个时间戳、且用 `toLocaleTimeString` 输出 AM/PM；改成每条都显示、固定 24 小时制。
4. **`feat(chat): run the selected text as a prompt in a new session`** — 选中文字后的浮动按钮多一个
   「新建会话执行」：选中内容**原样当 prompt**，`POST /api/agent/new {cwd, type:"prompt", message}`
   一次请求建好新会话并跑起来，然后本窗口像点会话列表一样切到它（`handleSessionForked()`，和
   侧边栏新建、分支 fork 同一条路），侧边栏刷新出这一行。**不新开浏览器标签页**：它本质是「新建
   会话 + 自动提交」的快捷方式，界面表现和新建一致。
   和另外几个按钮的区别：不包引用块、不 fork（不需要 `sourceEntryId`）、不需要当前对话正在跑。
   同一个动作还有第二个入口：聊天里每个代码块的头部（`复制` 左边）。入口由
   `components/selection-actions.tsx` 的 context 提供，Provider 只挂在 AppShell 的 `<ChatWindow>` 外面，
   所以文件查看器里同样的 `CodeBlock` 不会长出这两个按钮。
   注意：v0.15.0 起上游删掉了自己的「Ask in new chat」（`onAskInNewChat` / `handleAskInNewChat`，
   改成引号按钮只是往输入框塞一段 blockquote），这条补丁的按钮因此排在「引用 / 在侧聊询问」之后。
   注意（v0.18.0）：工具栏本身搬进了 `components/QuoteSelectionPopover.tsx`，所以补丁 4/5/6 的按钮、
   状态和 callback 现在都在那个组件里，ChatWindow 只负责传 `cwd` / `onRunInNewSession` /
   `onNewScheduledTask`（详见下面坑 0）。
   代码块上的两个按钮点完后会短暂变成「已新建会话」/「已新建任务」（`DONE_FLASH_MS = 2000`，和
   「复制」→「已复制」同一套手感）；会话那个只在 `/api/agent/new` 真的返回 sessionId 之后才变，
   失败就保持原样并 `console.error`（没有弹层可以报错）。
5. **`feat(chat): start a scheduled task from the selected text`** — 选中文字后的浮动按钮再多一个
   「新建定时任务」：打开 设置 › 定时任务 并直接展开新建表单，提示词就是选中的文字，工作目录取当前
   会话的项目。数据流：`ChatWindow` → `AppShell.handleNewScheduledTask`（设 `schedulePrompt` 并切到
   `schedules` 章节）→ `SettingsPanel` → `SchedulesConfig.initialPrompt`（填进草稿后立刻消费掉）。
   它建立在补丁 1 上，上游既已婉拒定时任务，这个也不提。代码块头部的入口同上（同一个 context）。
6. **`feat(chat): copy the selected text from the selection toolbar`** — 浮动按钮行末尾加「复制」：
   把选中文字写进剪贴板，按钮短暂显示「已复制」，工具栏不关闭（其他按钮仍可点）。复用
   `lib/clipboard.ts` 的 `copyText`，i18n 复用 `i18n.copy` / `i18n.copied`。
7. **`feat(sidebar): mark a session whose last run failed`** — 侧边栏多一个状态：**上一次运行以 pi 自己的
   `error` 停止理由结束**的会话，在时间的位置显示红点（`#ef4444`，6px，不呼吸 —— 它是事实不是过程），
   鼠标悬停显示 pi 写的 `errorMessage`。之前这种会话和「跑完停下」长得一模一样：转圈消失，什么也没留下。
   状态优先级：等待输入 → 运行中 → 上次失败 → 未读 → 时间；折叠的分组/置顶标题用同一顺序汇总计数，
   和 running/unread 一样，窗口外的失败会话也会显示出来（标题上的计数不能没有对应的行）。
   数据全来自协议里已有的东西，纯展示层：扫描器顺手记下最新一条 assistant 消息的 `stopReason` /
   `errorMessage`（`INDEX_FORMAT_VERSION` 2），`SessionInfo.lastError` 带到侧边栏；**只有 `error` 算失败，
   `aborted`（用户自己按停）不算**；下一条用户消息就是下一轮，会把它清掉。
   改动面：`lib/session-list-scanner.ts`、`lib/session-reader.ts`、`lib/session-tree.ts`、`components/SessionTree.tsx`、
   `app/sidebar.css`、`lib/types.ts`（+ 三个 i18n 表里的 `sidebar.runFailed` / `sidebar.runFailedWith`）。

### 为什么上游不收（PR #1105，2026-10-09，agegr 亲答）

> Pi Web aims to stay a light web wrapper around pi, and a server-side scheduler (cron parser, tick
> loop, `schedules.json`, retention rules, a new Settings section) is a new subsystem with its own
> lifecycle that we'd have to own. Scheduling fits better outside Pi Web, for example a system cron
> job or a pi extension that runs `pi` on a timer. Closing as not planned.

这是**设计取向上的婉拒，不是代码质量问题** —— 不要反复重提。补丁 2、3 是纯 UI 修正，同理按本地
补丁维护。补丁 4 是上游没有的能力（它的「在新对话询问」只能 fork 出一条引用链），自用即可。

### 改动面

以 `v0.20.0` 为基准，**修改**了 22 个文件（其余都是新增）：

```
AGENTS.md                            app/settings.css
app/sidebar.css                      components/AppShell.tsx
components/ChatWindow.tsx            components/MermaidBlock.tsx
components/MessageView.tsx           components/QuoteSelectionPopover.tsx
components/SessionSidebar.test.mjs   components/SessionTree.tsx
components/SettingsPanel.tsx         instrumentation-node.ts
lib/i18n/messages/{en,zh-CN,zh-TW}.ts
lib/session-list-scanner.test.mjs    lib/session-list-scanner.ts
lib/session-reader.ts                lib/session-tree.test.mjs
lib/session-tree.ts                  lib/settings-navigation.ts
lib/types.ts
```

新增：`app/api/schedules/`、`components/SchedulesConfig.tsx`、`lib/schedule-{cron,runner,store}.ts`、
`components/selection-actions.tsx`、`components/ChatWindow.selection-actions.test.mjs`，外加本 fork
自己的 `scripts/local-deploy.sh` / `local-launchd-start.sh`。**冲突只会落在上面那 22 个文件里**，其中 `lib/settings-navigation.ts`、
`instrumentation-node.ts`、`AGENTS.md`、`components/selection-actions.tsx` 上游几乎不动。
（`components/QuoteSelectionPopover.tsx` 自 v0.18.0 起才进这份清单：上游把选中文字工具栏抽成了独立组件，
我们三个读选中文字的补丁从「改 ChatWindow」变成「改这个组件」，见坑 0。）

### 同步上游时已知的坑（每次 rebase 都看一遍）

0. **`components/QuoteSelectionPopover.tsx` → 选中文字工具栏已经不是 ChatWindow 的一部分**（v0.18.0 实测）。
   上游 `1e535737 perf(chat): keep text selection fast in long transcripts` 把整段工具栏连同它的状态
   （`quotedSelection` / `quoteInputOpen` / `quoteSubmitting` / `quoteError` / `quotePopoverRef` /
   `quoteChatInputRef` / `closeQuotedSelection`）搬进了新组件 `QuoteSelectionPopover`，ChatWindow 只剩
   `<QuoteSelectionPopover rootRef={…} chatInputRef={…} startSideChat={…} />`。
   我们的补丁 4 / 5 / 6 原来都是往 ChatWindow 里那段 JSX 加按钮 + 加 `useCallback`，rebase 时**三个提交
   各冲突一次，而且「我们那边」整块都是死代码**（引用的状态已不在 ChatWindow 作用域里）。正确解法：
   - ChatWindow 侧：取上游那三行，追加 `cwd={session?.cwd ?? newSessionCwd ?? undefined}`、
     `onRunInNewSession={…}`、`onNewScheduledTask={onNewScheduledTask}`；解锁音频那个副作用
     （`unlockAudio?.()`）用一层内联 async 包装留在 ChatWindow，不往组件里传回调。
   - `QuoteSelectionPopover.tsx` 侧：加 `cwd?` / `onRunInNewSession?` / `onNewScheduledTask?` 三个 props，
     把 `runSelectionInNewSession` / `scheduleSelection` / `copySelection` 三个 callback 和三个按钮搬进组件，
     `const cwd = session?.cwd ?? newSessionCwd` 换成直接用 `props.cwd`；`copyText` 的 import 也搬进来。
   - 测试跟着搬家：`components/ChatWindow.selection-actions.test.mjs` 里断言按钮 markup 的用例原来读
     `ChatWindow.tsx`，改成读 `QuoteSelectionPopover.tsx`，并**额外断言 ChatWindow 把 handler 传了进去**
     （否则「组件里有按钮、但没人接线」这种断链测试照样绿）。
   - 自查：`git grep -n "quotedSelection\|quoteCopied" components/ChatWindow.tsx` 应当**一条都没有**；
     有残留就是「我们那边」被抄回来了，`tsc` 会报那几个名字不存在。
   - 自查（同上，但看接手方）：`git grep -n "onRunInNewSession\|onNewScheduledTask" components/ChatWindow.tsx`
     必须既有 props 声明、又有传给组件的那几行 —— 只有声明没有传就是断链。
   v0.20.0 实测：三个补丁全是自动合并（上游这期间没动这个组件），上面两条自查都干净。
   v0.21.0 实测：仍是自动合并（`QuoteSelectionPopover.tsx` 上游只加了 `cwd` 相关无关改动）。

1. **`components/AppShell.tsx` → `handleOpenSession` 会被上游删掉**（实测于 v0.12.1）。上游
   `311a901 feat(agents): view sub-agent work in a right-panel tab` 把 `onOpenSession` 换成了
   `onOpenSubagent(sessionId, label)`，顺手删掉了「按 id 打开会话」的 `handleOpenSession`。
   我们的 `SchedulesConfig` 仍然要「打开这次运行产生的会话」，所以 rebase 后必须在 AppShell 里
   把这个 helper 重新加回来，并接到 SettingsPanel 的 `onOpenSession` 上。**这个断链不会产生冲突**
   —— 补丁能干净应用，然后 `tsc` 报 `Cannot find name 'handleOpenSession'`。所以 rebase 之后
   **必须跑一次 `tsc`**，不能只看「没有 conflict」。
   v0.20.0 实测（第二种形态，会真冲突）：上游的 `feat(files)` 系列在同一片 import 区把
   `./file-tab-state` 的名单加长了（`dropDeletedFileTabs` / `retargetFileTabId` / `retargetFileTabs`），
   而补丁 4/5/6 的提交要在这一行旁边插 `SelectionActionsContext` 的 import，于是**补丁 3
   （`offer the selection actions on a code block header`）在 import 块上冲突**。
   解法：**取上游那一行**（名单一个都不能少，否则 `tsc` 报名字不存在），把我们的
   `import { SelectionActionsContext, … } from "./selection-actions"` 单独留在下面一行。
   禁止图省事拿「我们那边」的短名单。
   v0.21.0 实测：同一片 import 区**又冲突一次**（补丁 3 遇到的是 `feat(chat): offer the selection
   actions on a code block header` 的插入点）。上游这边多的是 `LongLivedUiTab` / `LONG_LIVED_UI_TAB_PREFIX`
   / `movePanelTab, orderPanelTabs, panelTabAfterClosing` / `isAudioPath, isVideoPath` /
   `dropDeletedFileTabs, movedFilePath, …, updateKeptFileTabIds` / `dropFileDrafts, …`，我们的只有
   `SelectionActionsContext`。解法不变：**取上游整块，再追加我们那一行**。
   `components/MermaidBlock.tsx` 同时冲突（我们的 `useSelectionActions` import + 上游把
   `usePrismLanguage` 改名成 `usePrismLanguages`），同样是「上游整块 + 我们一行」。
2. **`components/ChatWindow.tsx` → `ChatWindow` 的 props 解构行会冲突，而且是两处**（v0.13.0 实测）。
   上游给 props 加了字段（v0.12.1→v0.12.2 是 `withNotices` 相关，v0.13.0 是
   `onDebugSnapshotReaderChange`），而我们的补丁 4 / 补丁 5 也在同一行插 `onRunInNewSession` /
   `onNewScheduledTask`，两边改的是**同一个整行**，git 无法自动合并。解决方式：取上游那一行，
   然后插进我们自己的字段（顺序保持上游原有字段不动，我们的字段追加在 `quoteSelectionEnabled` 前面）。
   校验：解构行里同时有 `onDebugSnapshotReaderChange`、`onRunInNewSession`、`onNewScheduledTask`，
   且不再有冲突标记。v0.15.0 实测：上游删掉了 `onAskInNewChat`，补丁 4 的提交里还带着它，冲突照旧，
   解的时候**别把 `onAskInNewChat` 抄回来**（它在上游已经不存在了）。
   v0.17.0 实测（新坑，两个补丁各撞一次）：上游在这期间给 props 加了 `onSessionEnded`（v0.15.0 还没有）。
   补丁 4 那次我按规矩取了上游行，是对的；补丁 5 那次图省事取了冲突里“我们那边”的整行（= 基于 v0.15.0
   的旧行），于是 `onSessionEnded` **被静默丢掉**，`tsc` 才报 `TS18004: No value exists in scope for the
   shorthand property 'onSessionEnded'`。规矩就一条：**每次都从上游那一行重抄一遍，再插我们两个字段**，
   不要拿“我们那边”的行当底稿；改完顺手 `git diff v0.18.0..local -- components/ChatWindow.tsx` 扫一眼
   props 行，注释字段一个都不能比上游少。
   v0.18.0 实测：这一行**自动合并通过了**（上游没在这期间改 props 签名，我们的 hunk 直接应用）。
   所以这条坑现在的判断方式是「看 tsc」，不是「看有没有冲突」。
   v0.20.0 实测：同样自动合并通过（上游这期间没碰 props 签名），`onSessionEnded` 还在。
   v0.21.0 实测（**大重构，两个补丁各撞一次**）：上游把六个回调 prop
   （`onBranchDataChange` / `onSystemPromptChange` / `onSystemToolsChange` / `onSystemInfoLoaderChange` /
   `onDebugSnapshotReaderChange` / `onSessionStatsChange` + `onContextUsageChange`）合并成了
   `onToolbarFeed` / `onLongLivedUiFeed` 两个 feed prop。所以「我们那边」的整行现在**全是上游已删的旧
   名字**，拿它当底稿会把它们抄回来（`tsc` 会报，但更隐蔽的是 `onContextUsageChange` 之类可能还能
   编译）。规矩照旧：**从上游那一行重抄，只插 `onRunInNewSession` / `onNewScheduledTask`**。
   自动化写法（可复用）：取 HEAD 侧整行 → 依次
   `replace('quoteSelectionEnabled = false,', '<我们的 prop>, quoteSelectionEnabled = false,')`，
   **白名单只放我们自己的两个 prop**，不要写成「我们独有的都加」——那正好把上游删掉的老 prop 全捞回来
   （本会话第一遍就是这么错的，靠 `git checkout -m` 重来一遍才修掉）。
3. **`components/ChatWindow.tsx` → 时间戳补丁会冲突，两块**（v0.12.2 实测冲突；v0.13.0 自动合并通过；
   v0.17.0 又回到冲突：上游那一版仍是老的「一条消息只显示最后一个时间戳 + `isStreaming` 判定」循环，
   取我们那两行即可，别把循环抄回来）。原因：
   上游把渲染 key 从 `entryIds[idx] ?? idx` 换成了 `messageKeys[idx]`（新增 `lib/message-keys.ts`），
   又给 `renderMessage` 的 options 加了 `withNotices`，两处都跟我们的补丁重叠。解决方式：
   - 第一块：`const messageKey = messageKeys[idx];` **取上游的**（别退回 `entryIds`），`showTimestamp`
     取我们的一行 `let showTimestamp = msg.role === "assistant";`（不再引用 `isStreaming`）。
   - 第二块（process-details 分组）：保留上游的 `withNotices,`，继续删掉我们删掉的 `showTimestamp: false`。
   校验：`git grep -n showTimestamp components/ChatWindow.tsx` 只剩「options 声明 / 我们的赋值 /
   options 覆盖 / 传给 MessageView」四处，且文件里不再有冲突标记。已开 rerere，第二次会自动重放——
   但**只用 rerere 自动结果不够，必须再跑 `tsc`**（2026-10 这次 rerere 记录的旧解只覆盖了第一块）。
   v0.18.0 实测：**自动合并通过，没有冲突**（`messageKeys` / `withNotices` 那两块上游没再动），跑完
   `git grep showTimestamp` 仍是 4 处。
   v0.20.0 实测：同样自动合并通过，仍是 4 处（上游这期间只动 `turnDurationMs` 这类 options）。
   v0.21.0 实测：自动合并通过，仍是 4 处。
4. **`instrumentation-node.ts` → import 区和函数体都可能冲突，两边都要保留**。上游往这里加
   `readHttpIdleTimeoutMs()`、v0.13.0 又加了 `applyCodemodeWorkerDefault()`（`@/lib/codemode-workers`）和
   预热 pi SDK 的 `import("@earendil-works/pi-coding-agent")`，我们加 `startScheduleRunner()` /
   `stopScheduleRunner()`。v0.13.0 实测：import 区直接冲突（上游的 codemode import 顶掉了我们的
   schedule import），解成两行并存。合并后必须是：`applyCodemodeWorkerDefault()` →
   `configureHttpDispatcher(readHttpIdleTimeoutMs())` → `startScheduleRunner()`、
   `shutdownStreams` 里先 `stopScheduleRunner()` 再关流、末尾保留 SDK 预热。
   v0.18.0 实测：**没有冲突**（上游这期间没碰这个文件）。
   v0.20.0 实测：**没有冲突**，顺序仍然是 codemode / dispatcher / `startScheduleRunner()`。
   v0.21.0 实测：**import 区冲突了**（上游把 `exitWithLauncher, ignoreClosedOutput` 从别处挪到了这里，
   顶上正好是我们的 `startScheduleRunner, stopScheduleRunner` 那行）。解成两行并存，函数体没冲突。
5. **`app/settings.css` / i18n / `SettingsPanel.tsx` 一般不冲突**，因为两边改的是同文件的不同行区
   （上游改 `GeneralSettings`、skill/mcp 样式；我们改 dialog 宽度、tab 布局、schedules 文案）。
   真冲突时按「两边都留」处理：schedules 那个 tab 是我们加的，不能为了省事丢掉。
   v0.15.0 具体实测：
   - `SettingsPanel.tsx` 的 import 行会冲突：上游加了 `ConfigDetailNavigationContext` /
     `ConfigDetailNavigation` + `useMemo`（手机端一层层进出设置用的），我们加 `SchedulesConfig`。
     解成一行同时有 `SchedulesConfig` 和上游那四个名字。同一文件末尾也会冲突：我们的
     `sectionHost("schedules", …)` 必须留在上游的 `</ConfigDetailNavigationContext.Provider>` **里面**。
   - `AppShell.tsx` 里相邻的两个 `useState` 会冲突（上游的 `settingsOpenAtHome` vs 我们的
     `schedulePrompt`），两边都要。
   - i18n 三个文件每次都冲突（新按钮要加 key）。解的时候**只取我们的地区文案 + 上游新增的那一个 key**，
     千万别把上游的整块 blockquote 文案（`chat.quoteIntro` / `chat.quoteQuestion` /
     `chat.quoteForkFailed`）也抄回来：里面有一条和我们重复的 `chat.newQuoteChat`，抄回来
     就是**重复 key**（后者静默覆盖，`tsc` 不报，构建也不报）。
   v0.18.0 实测：i18n 三个文件全是自动合并，`SettingsPanel.tsx` / `AppShell.tsx` / `settings.css`
   都没有冲突（上游主要在 chat / terminal / sessions 那边动）。合并后跑一遍重复 key 检查：
   `python3` 抓每份 messages 里的 `^\s*"key":` 找 count>1，三个文件都应 0 条。
   v0.20.0 实测：i18n 三个文件、`SettingsPanel.tsx`、`settings.css` 全自动合并，重复 key 0 条；
   **但 `app/sidebar.css` 冲突了**（新形态）：上游 `25425543 refactor(sidebar): two row sizes for the
   session list and the file tree` 在我们那片规则旁边加了一行注释，补丁 7 的
   `.session-tree-summary-dot.is-failed` 插在同一处。解法是**两边都留**：上游那行注释照抄，
   我们的红点规则放它前面。解完顺手 `git grep -n "is-failed" app/sidebar.css`，应当是
   pinned-dot / summary-dot 两处；行内那个红点用的是自己的 `.session-tree-failed`（它跟被隐藏的
   `.session-tree-unread` 同一个写法），`git grep -n "session-tree-failed" app/sidebar.css` 另有两处
   （一条用在上游那边、一条是我们的定义）。缺哪一处都算丢了一半补丁。
   另：`SessionTree.tsx` / `lib/session-tree.ts` / `lib/session-list-scanner.ts` 这些补丁 7 的主战场
   在 v0.20.0 的 sidebar 重构里仍是自动合并，不需要人工介入。
   v0.21.0 实测（新形态，**i18n 冲突的成因变了**）：上游把 `en.ts` 拆成了
   `export const enMessages = { … } satisfies Record<string, string>` + `messages: enMessages`，
   而 zh-CN / zh-TW / ko 仍是内联 `messages: { … }`。我们的补丁还在旧结构里往整对象插 key，于是
   `en.ts` 每次冲突、而且冲突区间长得离谱（1908–2895 行）。**正确解法不是「两边都留」**：
   1) 取上游那半边（`} satisfies …` 及其后的 `enLocale` 定义），让内联对象整块消失；
   2) 把我们的 key 追加到 `enMessages` 的收尾 `} satisfies Record<string, string>;` 之前；
   3) 用 `git show :3:lib/i18n/messages/en.ts` 抓「入站提交版」的 key 集合减去当前文件的 key 集合，
      差集就是要补的 key（`rebase` 时 `:2` 是上游、`:3` 是我们的提交）。
   zh-CN / zh-TW 这两次都自动合并，但**合并完必须重新比对一遍 key 数量**（上游新增了 4 个非 fork 的
   key，自动合并会把它们带进来，缺的只有我们的）。
   另外 `SessionTree.tsx` 的 `ActivitySummary` 这次冲突：上游把 `t` 的类型从内联
   `(key: string) => string` 换成了 `Translate`（`@/lib/i18n/types`），我们加了 `errored` 参数。
   解成 `{ running, awaiting = 0, errored = 0, unread, t }: { …; t: Translate }`，**别留两份定义**
   （先 `sed` 改 HEAD 半边再丢冲突块，很容易把两边都留下、或者把函数定义删掉）。

6. **上游改名的 helper 不要自己承担**（v0.15.0 教训）。补丁 4 当年把 `handleSessionForked` 改名为
   `openCreatedSession`，结果每个提交（分支 fork、切会话、补丁 4/5/代码块入口）都要跟上游那一行
   撞一次。v0.15.0 已经改回用上游的 `handleSessionForked`，我们只多一个 `handleRunInNewSession`。
   **以后不要给上游的 helper 改名**，要新增就新增一个自己的。
   v0.18.0 实测（新增的第二种形态）：上游给 `handleSessionForked` **加了个参数**
   （`(newSessionId: string, session?: SessionInfo)`，来自 `029e5896 feat(sessions): fork a session whose
   folder is gone into another folder`），前半段多了一个「fork 进另一个目录」的分支。补丁 4 撞的
   是函数体，不是签名行。解法：**取上游的函数体（包括 `session` 参数和那个分支），只把我们的注释
   留在上面**，不要因为“我们的版本更短”就拿我们的 —— 拿了就等于把上游的新分支删掉。
7. **`components/SchedulesConfig.tsx` 的 i18n key 别用 `common.*`**（v0.15.0 自查发现的老 bug）。
   上游的 `common.*` 只有 `ok/language/models/skills/agents/plugins/settings`，`common.close`
   和 `common.cancel` **从上就没有**，所以我们那个关闭按钮和取消按钮一直直接把 key 当字面量渲染。
   已改成 `i18n.close` / `i18n.cancel`。教训：`useI18n().t` 的签名是 `(key: string)`，不受类型
   保护，写错 key 既不报错也不报 lint。所以自查清单里那一步 key 比对不是可选项。

8. **依赖版本跟着上游走**（v0.17.0 教训）。v0.15.0→v0.17.0 把 `@earendil-works/pi-*` 从 1.5.0 抬到 1.5.2，
   `package-lock.json` 也跟着动。`local-deploy.sh` 自己会 `npm install`，但**想先跑 `tsc`/`lint` 就必须
   先手动 `npm install`**：拿旧 `node_modules` 跑出来的报错（尤其是 eslint 规则变化、SDK 类型签名）会
   把你骗去改不相干的代码。顺序固定成：`npm install` → `tsc` → `lint` → 部署。
   v0.18.0 实测：pi 抬到 1.6.0、next 抬到 16.4.6（`next build` 的输出头会写版本号，可以顺手核对）。
   v0.20.0 实测：pi 抬到 1.7.0（`chore(deps): upgrade pi to 1.7.0`），next 仍是 16.4.6。
   v0.21.0 实测：pi 抬到 **1.8.0**，next 仍是 16.4.6。`npm install` 会报三条
   `install-scripts blocked`（`node-pty` 的 `node-gyp rebuild`、`protobufjs`、`unrs-resolver`）；
   `node-pty` 自带 `prebuilds/darwin-{arm64,x64}/pty.node`，**被拦不影响终端**，不用去 approve。

9. **v0.21.0 新增语言包 `lib/i18n/messages/ko.ts`：每个补丁的新 key 都要补韩文**（新坑）。
   `LocalePlugin.messages` 的类型是 `Record<MessageKey, string>`（`MessageKey` 由 `en.ts` 导出），
   所以**少一个 key 就是 `tsc` 报错**，不是「回退英文」那么温柔。rebase 完 `tsc` 只会报第一层
   （「is missing the following properties … and 45 more」），实际差 49 个：41 个 `schedules.*` +
   `settings.schedules` / `chat.runInNewSession` / `chat.createdSession` / `chat.newScheduledTask` /
   `chat.createdScheduledTask` / `sidebar.runFailed` / `sidebar.runFailedWith`。
   做法：`python3` 从 `en.ts` 取 key→英文，逐个写韩文，插到 `ko.ts` 的 `messages: { … }` 收尾之前；
   再用 `tsc` 兜底。自查（四份都应为 0）：
   `python3 - <<'PY'` 比对 `en.ts` 与每份 locale 的 key 差集，`missing` / `extra` 都要空。
   **别用「ko 缺 key 就跳过」蒙混**：`Record` 是全量类型，跳不过去。
### rebase 之后的自查清单（不看 conflict，看结果）

```bash
npm install                                                      # 先对齐依赖，否则下面两步报的错是假的
node_modules/.bin/tsc --noEmit                                   # 断链 + 重复 JSX 属性只有它抓得住
git grep -n "<<<<<<<\|>>>>>>>" -- '*.ts' '*.tsx' '*.css'          # 别把冲突标记带进构建
git grep -n showTimestamp components/ChatWindow.tsx             # 应为 4 处
git grep -n "is-failed" app/sidebar.css                           # 补丁 7：应为 2 处（pinned / summary）
git grep -n "session-tree-failed" app/sidebar.css                 # 还有 2 处：行内红点 .session-tree-failed 及其规则
npm run lint                                                     # react-hooks/purity 等
bash scripts/local-deploy.sh --with-tests                        # 全量测试 + 构建 + 重启
```

**`tsc` 和 `lint` 都不能省。** 它们各自挺住了一类 git 看不见、测试也测不出来的错：

- v0.15.0 这次 `tsc` 报 `TS17001: JSX elements cannot have multiple attributes with the same name`
  —— `onOpenSubagent` 被两边各加了一遍，git **自动合并掉了、没有冲突标记**。
- v0.17.0 这次 `tsc` 报 `TS18004: No value exists in scope for the shorthand property 'onSessionEnded'`
  —— 解 props 行时取了旧行，把上游新加的 `onSessionEnded` 丢了（见坑 2）。
- v0.13.0 那次 `tsc` 抓的是 `Cannot find name 'handleOpenSession'`（同样的无标记断链）。
- v0.15.0 这次 `lint` 报 `react-hooks/purity`：上游新版的 eslint 配置把渲染期调 `Date.now()`
  当 error，撞了我们 `SchedulesConfig` 里的 `useMemo(() => new Date(Date.now() + 10*60*1000))`。
  已改成在点击「一次性」按钮时才算（语义也更对：默认值是「打开表单后 10 分钟」）。
  **注意：这条只在 `npm install` 拉到新依赖之后才会出现**，先跑 lint 再动手改别的不相干代码。
- v0.18.0 这次没有 tsc / lint 报错，但 `git grep` 这条自查抓到了东西：解完三个补丁后 ChatWindow 里
  应该**一条 `quotedSelection` 都没有**（见坑 0）。
- v0.20.0 这次 tsc / lint 也都干净（两处冲突都是纯增行，按坑 1 / 坑 5 的规矩解），`git grep` 那几条
  自查（`showTimestamp` 4 处、ChatWindow 里无 `quotedSelection`、`sidebar.css` 的失败红点规则在位）全过。
- v0.21.0 这次 `tsc` 在 `ko.ts` 上报 `TS2740`（缺 49 个 key，见坑 9），补完韩文即过；lint 干净。
  另外还多了两条断言 v0.21.0 才出现的：
  1) **`ActivitySummary` 千万别解出两份定义**：先用 `sed` 改 HEAD 半边、再用脚本丢冲突块的做法
     很容易把上涂那一行也改掉，结果文件里既能编译（同名重定义会报，但先改后丢可能刚好丢掉一个）
     又难看。解完 `grep -c "export function ActivitySummary" components/SessionTree.tsx` 必为 1。
  2) `ChatWindow` destructuring 行里 v0.21.0 已没有 `onBranchDataChange` / `onContextUsageChange` /
     `onSystemPromptChange` / `onSystemToolsChange` / `onSystemInfoLoaderChange` /
     `onDebugSnapshotReaderChange` / `onSessionStatsChange`（换成了 `onToolbarFeed` /
     `onLongLivedUiFeed`），而 `onBranchDataChange` 仍出现在**函数体**里的 `onToolbarFeed` 参数对象中。
     `grep -c onBranchDataChange components/ChatWindow.tsx` 应为 1（函数体里那个），大于 1 就是把旧 props 抄回来了。

`npm test` 的偶发超时（都是整包并行跑才出，单独跑就过）：

- `lib/session-membership.integration.test.mjs` 的两个 `independent SDK writes refresh cached lists`
  （15s 超时，单独跑 3~6s 通过；v0.13.0 实测）。
- `lib/mcp-host.integration.test.mjs` 的 `a stdio server that cannot start is failed with what it
  wrote to stderr`（断言拿到 `connecting` 而不是 `failed`，单独跑 275ms 通过；v0.15.0 实测）。
- `lib/mcp-test.test.mjs` 的 `a server that never answers is stopped at the deadline, and the answer
  does not wait for it to exit`（断言拿到 `undefined` 而不是 `hang fixture waiting`，整包并行时 906ms
  就失败，单独跑 21 个用例全过、连跑两次都过；v0.18.0 实测）。
- `lib/plugin-updates.test.mjs` 的 `a project .npmrc cannot send the web password to the registry it
  names`（子进程 npm 冷启动 7s，最后报的却是去 `registry.npmjs.org` 查 `pi-web-update-probe` 得到
  E404、state 成了 `error` 而不是 `update-available`；单独跑 3 次都 1.4s 通过。这条要**真连 npm
  子进程**，机器忙/网络冷的时候会跑偏；v0.18.0 实测）。

四条都先单独 `node --test <文件>` 复跑确认，别当成回归；确认是偶发就继续往下走（v0.15.0 第二次 3306
通过 / 0 失败，v0.18.0 全量 3687 用例只剩上面四条、逐条单跑全过）。注意 `set -e` 会让测试失败中断部署，
这一步挂了就还没构建、没重启，线上仍是旧版本。

**v0.20.0 新增一类「跟本机环境绑定、不是偶发」的失败：`lib/subagent-package-scope.integration.test.mjs`
的 9 个 `package scope (…) on spawn, reload, live resume and RPC reopen`。** 断言期望 5 个 skill
（`ask-user` / `plain-skill` / `project-notes` / `reference-only` / `user-notes`），实际拿到 100 个。

**机制（v0.21.0 查清，以前写的「仍并进了用户级目录」是含糊的）**：pi 1.8.0 起 skill 有**两个**用户级
自动发现根，测试只隔离了其中一个：

| 根 | 受谁控制 | 测试隔离了吗 |
|---|---|---|
| `<agentDir>/skills`（= `~/.pi/agent/skills`） | `PI_CODING_AGENT_DIR` | 是，指向临时目录即生效 |
| **`~/.agents/skills`** | `getHomeDir()` 硬算 | **否**，与 `PI_CODING_AGENT_DIR` 无关 |

SDK 里就是这两行（`node_modules/@earendil-works/pi-coding-agent/dist/bundle/chunks/*.js`，
`addAutoDiscoveredResources`）：

```js
userDirs = { skills: join(globalBaseDir, "skills"), … }            // globalBaseDir = agentDir
… addResources("skills", collectAutoSkillEntries(userDirs.skills, "pi"), …)
let userAgentsSkillsDir = join(getHomeDir(), ".agents", "skills");  // ← 隔离不到的那个
… addResources("skills", collectAutoSkillEntries(userAgentsSkillsDir, "agents"), …)
```

`getHomeDir()` 读 `HOME`，**不读** `PI_CODING_AGENT_DIR`。所以本机 `~/.agents/skills` 里 100 个装好的
skill 全被灌进子代理，`assert.deepEqual(names, 5 个)` 必定红。

**本机实测数据（可复现）**：失败时 `actual` 恰好 100 条 = `~/.agents/skills` 的 94 条 +
测试自建的 6 条（5 个期望值 + `shanyin-director-master` 目录名与 `name: director-master` 不一致）；
而 `~/.pi/agent/skills` 的 56 条**一个都没漏进去** —— 证明隔离对 agentDir 有效，只有 `.agents` 这条路
没被测试覆盖。决定性实验：

```bash
FAKE=$(mktemp -d); HOME=$FAKE node --experimental-strip-types \
  --test lib/subagent-package-scope.integration.test.mjs   # → 10 pass / 0 fail
```

干净 `v0.21.0` worktree 里同样 9 红，也是因为差异在 `HOME` 而不在代码。

**结论：不是我们 skill 目录「坏了」，是它放在了 pi 的第二个用户级根上。** `~/.agents/skills` 现况：
104 个目录 / 65MB / 每个都有 `SKILL.md` 且 `name`/`description` 齐全（无损坏），只是
`~/.pi/agent/skills` 与它**有 36 个同名重装**（`lark-*` 全家、`huashu-*`、`glasser`、`darwin-skill`、
`money-keywords`、`scrapling-official`、`viral-video-analyzer`），两份各占 prompt 与维护成本。

**处理办法（不要改测试、不要搬走用户的 skill）**：这类「断言集合恰好等于 N」的用例单跑时套隔离 HOME：
`HOME=$(mktemp -d) node --test <file>`；全量 `npm test` / `--with-tests` 仍会红，就按上面的流程
（全量留清单 → 偶发单跑确认 → 干净 worktree 证明）然后不带 `--with-tests` 部署。
`HOME=$(mktemp -d)` 不能套在整个 `npm test` / `local-deploy.sh` 上：`npm install` 与
`plugin-updates` 那些用例要真 npm cache，冷 HOME 会换一批假失败。

因此 v0.20.0 起 `scripts/local-deploy.sh --with-tests` 在本机必然红。v0.21.0 实测全量
4115 用例 = 4105 过、10 失败（9 条 package scope + 0 条偶发；另 1 条 `app/status-color-contrast.test.mjs`
报 `QuoteSelectionPopover.tsx` 用了字面 `#dc2626`，那是**真问题**，已改成 `var(--danger)`）。做法是**先跑一遍全量看清失败清单**，把偶发那两条单跑
确认能过，9 条 package scope 用干净 worktree 证明是上游/环境问题，然后不带 `--with-tests` 正式部署
（脚本自己仍会跑 tsc / eslint）。不要为了让它变绿去改测试，也不要长期把 `--with-tests` 摘掉。

## 同步上游新版本（runbook）

```bash
cd /Users/mac/dev-project/pi-web

# 1) 拉上游
git fetch upstream --tags

# 2) 镜像 main（只会 fast-forward，不会有冲突）
#    main 跟的是 upstream/main，通常已经跑到最新 release tag 前面几个未发版提交：
#    镜像的是「上游现状」，而 local 只给自己发过版的 tag 打补丁。
git checkout main && git merge --ff-only upstream/main && git push origin main

# 3) 把补丁搬到新版本上（换成你要跑的上游 release tag）
#    动手前先确保 local 工作区是干净的：有未提交的 fork 改动就先 commit，不然会跟着 rebase 跑
git status --short
git checkout local
git rebase v0.21.0
#   冲突：改完 → git add <file> → git rebase --continue
#   已开启 rerere，以前解决过的冲突会自动重放
#   想放弃：git rebase --abort
#   解决完先按上面「已知的坑」自查一遍，尤其要跑 tsc / lint：没有 conflict 不等于能编译
node_modules/.bin/tsc --noEmit
npm run lint

# 4) 校验 + 构建 + 重启，一条命令
#    它自己会跑 tsc / eslint，--with-tests 再加 npm test；
#    健康检查 60 秒拿不到 200 会报错退出。
scripts/local-deploy.sh --with-tests

# 5) 更新基准标签并推送
#    这步必须真做：v0.19.0 那次 rebase 完忘了动标签，`local-base` 在 v0.17.0 上挂了两个版本，
#    期间 `git log local-base..local` 会把上游提交当成我们的补丁列出来（v0.20.0 已纠正）。
#    推之前先对一下：`git log --oneline main..local` 应该只剩我们的补丁（v0.21.0 是 27 条：
#    23 条老补丁 + 失败红点「读过后消失」的两条 + 两条 docs）。
git tag -f local-base v0.21.0
git push --force-with-lease origin local
git push --force origin local-base   # 基准标签是移动的，必须 force
```

回滚：

```bash
git reflog                        # 找回 rebase 之前的 local
git reset --hard local@{1}
git tag -f local-base <旧 tag>
scripts/local-deploy.sh --force-build
```

## 部署

仓库根的 `AGENTS.md` 开头写了一条硬规则，指向 `scripts/local-deploy.sh` —— 那是 Pi / Codex 等
agent 进这个仓库时一定会读到的位置，所以「重启一下」不会退化成只跑 `launchctl kickstart`。
（本机 `~/.pi/agent/AGENTS.md` 和 `~/.codex/AGENTS.md` 也各有一份简版，覆盖从别的目录提问的情况。）

```bash
scripts/local-deploy.sh                # 体检 → npm install → tsc/eslint → 构建 → 重启 → 健康检查
scripts/local-deploy.sh --check        # 只体检：看 .next 是否对得上当前源码，不做任何改动
scripts/local-deploy.sh --with-tests   # 额外跑 npm test
scripts/local-deploy.sh --skip-checks  # 跳过 tsc / eslint
scripts/local-deploy.sh --force-build  # 即使 .next 已对应当前提交也重新构建
scripts/local-deploy.sh --stop-during-build   # 构建期间先停服务（不抢 CPU，代价是停机）
```

`.next/.source-rev` 记录构建来源的 commit，脚本和启动入口都靠它判断产物是否过期。`docs/`、
`scripts/`、`.github/` 和 `*.md` 不参与 `next build`，改动到这些路径不算过期（别为 `FORK.md`
白烧半小时 CPU）。

### 构建为什么不放进 launchd

`pi-web-local` 是 `KeepAlive: true` 的 job，语义是「进程死了就再起」。如果把构建塞进这个 job：

- 一次崩溃 → 一次 20~40 分钟的 webpack 重建，这段时间服务完全不提供
- 构建失败 → 每 `ThrottleInterval`（10 秒）重试一次构建，变成崩溃循环
- `RunAtLoad: true` → 每次开机都先等一轮构建才能用

所以职责分开：**launchd 只跑已构建好的产物**（入口是 `scripts/local-launchd-start.sh`），
**构建由 `scripts/local-deploy.sh` 负责**。启动入口只会在源码与 `.next` 不一致时往日志里写一行告警，
绝不构建 —— 这样你按习惯直接 `launchctl kickstart -k` 时不会静默跑旧版本。

## 部署注意

- `~/Library/LaunchAgents/pi-web-local.plist` 跑的是 **`next start`（生产模式）**，读的是工作目录里
  checkout 的分支 + `.next` 构建产物。**改了源码必须 `npm run build`，光重启没用。**
- `next build --webpack` 会覆盖 `.next`，正在运行的旧进程的静态 chunk 会 404，直到重启为止。
  构建和线上服务抢 CPU，几十分钟是正常量级。
- `kickstart` **不会重新读 plist**，只按 launchd 内存里的定义重启；改 plist 必须 `bootout` + `bootstrap`。
- `npm run dev`（Turbopack）和 `npm run build`（webpack）不要共用同一个 `.next`。
- 已开启 `rerere.enabled` / `rerere.autoupdate`：补丁队列反复 rebase 的冲突只解一次。

### 远程（Linux）服务器：`scripts/local-deploy.sh` 只能借用前半段

`booklist-server`（101.47.18.174，源码 `/root/pi-web`，systemd `pi-web.service`，`127.0.0.1:30141`
由 Caddy 443 反代到 `https://101-47-18-174.sslip.io`）上，脚本的重启段用的是 `launchctl`，跑不了。
照它的顺序手动做：

```bash
ssh booklist-server 'cd /root/pi-web
  git branch -f backup/local-pre-vX local            # 先留回滚点
  git fetch origin --tags && git reset --hard origin/local
  git tag -f local-base vX                           # fetch 会因标签移动被拒，必须 force
  npm install
  systemctl stop pi-web && rm -rf .next             # ← 关键，见下
  node_modules/.bin/tsc --noEmit && npm run lint
  npm run build
  systemctl start pi-web && sleep 8 && systemctl is-active pi-web'
# 健康检查：/ 回 307（跳 /login）、/login 200；外网 https://101-47-18-174.sslip.io 也是 307
```

**`rm -rf .next` 这步不能省（v0.21.0 实测踩到）**：旧 `.next` 里有上一版生成的 route 类型
（`.next/types/app/api/<route>/route.ts`）。上游删掉某个 API 路由（这次是 `cache-miss-notices`）之后，
`tsc --noEmit` 会报一串 `TS2307: Cannot find module '../../../app/api/cache-miss-notices/route.js'`
——**源码是干净的，是构建产物在报旧路由**。先删 `.next` 再跑 tsc，报错就没了；别去改 tsconfig 的
`exclude` 把它盖住。

停服窗口 ≈ 构建时间（这台 4 核机器 v0.17.0→v0.21.0 约 3 分 47 秒），**先看一眼有没有人在用**
（`journalctl -u pi-web --since "10 minutes ago"` + `ps -o pcpu -p <MainPID>`）再动手。
