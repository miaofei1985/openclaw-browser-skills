# openclaw-browser-skills

中文 | [English](#english)

## 中文

`openclaw-browser-skills` 是一组面向 OpenClaw 的浏览器接管与当前页读取技能集合。

它的核心目标不是“接管后乱点”，而是：

- 连接用户**已经打开且已登录**的真实 Chrome 会话
- 先识别当前页面，再决定能安全做什么
- 以**读取、提取、总结、低风险交互**为优先
- 把可复用的网站工作流沉淀成独立 Skill

### 适用场景

适合这些类型的任务：

- 读取当前网页内容
- 判断当前 tab 是什么页面
- 提取结构化信息
- 展开说明区、切换非破坏面板、读取可见元数据
- 为某个站点建立专用 reader / inspector skill

不适合默认直接做这些高风险动作：

- 发帖、评论、回复、分享
- 修改账号设置
- 购买、支付、下单
- 上传文件、下载敏感内容
- 删除、关闭、提交、合并等不可逆动作

### 当前包含的 Skills

#### 1. attach-chrome-workflow
用于连接当前已经运行的 Chrome 会话，并验证浏览器控制链路是否健康。

适合：
- attach 健康检查
- tab 列表读取
- snapshot-first 工作流
- 低风险浏览器冒烟验证

#### 2. current-tab-inspector
用于检查当前 tab 的页面类型、风险等级、可安全执行的下一步动作。

适合：
- 页面识别
- 风险分类
- 下一步操作建议
- 当前页结构化总结

#### 3. youtube-attach-reader
用于读取当前已打开的 YouTube 视频页面。

适合：
- 提取标题 / 频道 / 播放量 / 发布时间
- 展开简介
- 提取时间轴章节
- 收集可见外链
- 总结教程视频内容

#### 4. github-attach-reader
用于读取当前已打开的 GitHub 页面。

适合：
- 仓库 / README / Issue / PR / Release 页面识别
- 提取可见仓库信息
- 区分只读动作与会改状态的动作
- 生成当前 GitHub 页摘要

### 设计原则

这些 skill 共享以下原则：

- 连接真实浏览器会话，而不是重新登录一个新浏览器
- 浏览器链路不稳定时，优先串行调用
- **先 snapshot，再操作**
- 每次关键 UI 动作后重新 snapshot 验证页面变化
- 默认以只读、低风险交互为主
- 遇到对外发送或会改状态的动作，先征求确认

### 推荐使用顺序

一个比较稳的使用顺序是：

1. `attach-chrome-workflow`
2. `current-tab-inspector`
3. 根据站点切换到专用 reader，例如：
   - `youtube-attach-reader`
   - `github-attach-reader`

### 仓库结构

- `attach-chrome-workflow/`
- `current-tab-inspector/`
- `youtube-attach-reader/`
- `github-attach-reader/`

每个 skill 都包含：

- `SKILL.md`
- 小型 `references/` 文档

### 适合继续扩展的方向

后续可以继续往这个仓库里加入：

- `cloudflare-dashboard-inspector`
- `current-tab-operator`
- `x-post-reader`
- `dashboard-safe-reader`
- 更多站点专用 attach-reader / inspector skills

---

## English

`openclaw-browser-skills` is a small collection of OpenClaw browser-attach and current-tab reading skills.

The goal is **not** to attach to a real browser and click around recklessly. The goal is to:

- attach to the user's **already running and already logged-in** real Chrome session
- identify the current page before acting
- prioritize **reading, extraction, summarization, and low-risk interaction**
- turn repeatable site workflows into reusable skills

### Good fit for

This repository is useful for tasks like:

- reading the current page
- identifying what kind of tab is open
- extracting structured visible information
- expanding descriptions or non-destructive panels
- building site-specific reader / inspector skills

It is **not** meant to silently perform high-risk actions by default, such as:

- posting, commenting, replying, or sharing
- changing account settings
- purchasing or placing orders
- uploading files or downloading sensitive content
- deleting, closing, merging, or otherwise performing irreversible actions

### Included skills

#### 1. attach-chrome-workflow
Attach to the user's already running Chrome session and verify that browser control is healthy enough for safe work.

Good for:
- attach health checks
- tab listing
- snapshot-first workflows
- low-risk browser smoke tests

#### 2. current-tab-inspector
Inspect the current attached tab and classify the page, the risk level, and the safest useful next step.

Good for:
- page identification
- risk classification
- next-step planning
- structured page summaries

#### 3. youtube-attach-reader
Read a currently open YouTube video page in the attached browser session.

Good for:
- extracting title / channel / views / publish date
- expanding the description
- collecting timestamp chapters
- collecting visible external links
- summarizing tutorial videos

#### 4. github-attach-reader
Read a currently open GitHub page in the attached browser session.

Good for:
- repository / README / issue / PR / release page inspection
- extracting visible repository metadata
- separating read-safe actions from state-changing actions
- summarizing the current GitHub page

### Design principles

These skills share a few common rules:

- attach to the real browser session instead of opening a fresh login flow
- prefer serial calls if the browser bridge is unstable
- **snapshot before acting**
- re-snapshot after every meaningful UI change
- default to read-first, low-risk interaction
- ask before any state-changing or external action

### Suggested usage order

A stable default sequence is:

1. `attach-chrome-workflow`
2. `current-tab-inspector`
3. then a site-specific reader, such as:
   - `youtube-attach-reader`
   - `github-attach-reader`

### Repository structure

- `attach-chrome-workflow/`
- `current-tab-inspector/`
- `youtube-attach-reader/`
- `github-attach-reader/`

Each skill contains:

- `SKILL.md`
- small `references/` documents

### Future extensions

This repository can naturally grow into a larger browser skill pack with things like:

- `cloudflare-dashboard-inspector`
- `current-tab-operator`
- `x-post-reader`
- `dashboard-safe-reader`
- more site-specific attach-reader / inspector skills
