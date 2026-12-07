# 搭建工作记录（Build Log）

为 make.fun「最佳足球游戏」比赛（best-soccer-game-20261207-1600）制作参赛游戏的工作记录。
本文件是人工整理的记录，供制作正式 transcript bundle 时参考，不能替代 kit CLI 打包的 bundle。

## 时间

- 2026-12-07 23:39 CST 开始搭建；比赛 2026-12-08 00:00 开赛，截止 2026-12-09 00:00（北京时间）。
- 2026-12-08 00:00 后打开比赛页核对了完整简报与提交要求。

## 做了什么

1. 按简报要求（球场、两个球门、两支队、球、记分牌、时钟、比赛能结束、离线运行、键盘+鼠标操作、原创）手工编写了单文件游戏 `game/index.html`（HTML + CSS + JS 全部内联，约 22 KB，无外部资源）。
2. 游戏内容：5v5（每队 1 门将 + 4 外场），蓝队玩家控制 vs 红队 AI，比赛 2 分钟倒计时，进球庆祝、失球方重开、终场比分与胜负；球有摩擦与反弹物理，AI 含追球、回防、射门、门将封堵。
3. 搭建无头浏览器验证环境：本机无 Chrome，`npx playwright install chromium` 两次下载失败（CDN 在 90% 处断连；另有一个并行任务也在装同一浏览器，疑似锁冲突）；改用 curl 直连 CDN 下载 Chrome for Testing 159.0.8154.6 的 zip（199 MB，24 秒下完，zip 校验通过），解压到家目录使用（/tmp 只有 512 MB tmpfs，解压时磁盘满过一次，改放家目录解决）。
4. 用 Playwright + 上述 Chrome 跑自动化验证脚本（`/tmp/soccer-shots/shots.js`）：加载、开始、键盘移动+射门、进球、拨时钟到终场，全程无 JS 报错。
5. 发现并修复两个 bug：
   - 进球重复计分：进球后球停在门线外，每帧重复触发 doGoal，一度打出 41:0；修复为仅在比赛中判进球 + 进球后立即停球拉回场内，复测进球只计 1 分。
   - 记分牌文字重叠：左右两侧小字与「蓝队/红队」大字同行重叠；改到第二行，复测已分开。
6. 复测通过：加载 menu → 开始 playing → 时钟从 02:00 倒计时 → 进球 1:0 → 时钟到 00:00 显示终场，可按 R 重开。
7. 按比赛要求的提交结构整理目录：`game/`、`screenshots/`（4 张）、`README.md`、`transcripts/`。
8. 00:00 后核对比赛页：游戏内容符合简报全部要求；提交包还缺 main.ts、vendor/makefun-game.ts、用户 GitHub 仓库、transcript bundle、Solana 钱包（见 README「提交前还缺什么」）。

## 未做的事

- 没有在 make.fun 注册账号、没有提交、没有付费。
- 没有创建 GitHub 仓库（需用户自己的账号）。
- 没有下载 make.fun kit、没有生成 main.ts / vendor/makefun-game.ts。
- 没有制作正式 transcript bundle（需 kit CLI）。
