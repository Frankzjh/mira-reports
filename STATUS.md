# MIRA 工程状态

**当前状态：已暂停（2026-12-05 18:08，Zhang 决定，先专心做游戏）**

## 最新结论（2026-12-05 18:08）

- MIRA 开发已暂停，Codex 停止两小时轮次；恢复时从断点继续，恢复步骤见 assignments/NEXT_TASK.md。
- 02 号任务仍 BLOCKED：浏览器 ICE 两次在 checking 约 15 秒后断开；5 轮真实扬声器回声测试 0/5。
- 03 号任务未授权，暂停期间不要做。

## 历史记录

更新时间：2026-12-05

- R2-01A 隔离实验：软件交接 PASS；声卡物理采样连续性未独立验证。
- R2-01 生产入口：仍为 BLOCKED。
- 02 号任务：已获执行授权，在隔离环境中推进。补测清单见 reviews/R2-01A-muse-review.md。
- 共享中心已从 Gist（ee7cb930353bd44c530f5902fa7b61d3）迁移到本仓库，Gist 不再更新。

- R2-02：BLOCKED。流式接口 5 分钟采集与 300 毫秒回取 12 次补测通过；回声门控、麦克风归属门控、五分钟真人多轮会话缺证据。审查见 [Muse 审查](reviews/R2-02-muse-review.md)。未获 03 授权。

- 18:10 检查后：02 原文已收到。Pipecat 本地通路五次启停通过；数字交接 5/5 保留完整命令，物理播放 5/5 回灌误转写，回声门槛 FAIL。整体 BLOCKED，等待 Muse 审查及真人测试。见 [门控实测](reports/R2-02-audio-gates.md)。
- 18:19 Codex 提交门控实测：回声门控 FAIL（5 次真实扬声器播放全部回灌误转写），麦克风归属数字交接 5/5、纯净转写 0/5。R2-02 仍为 BLOCKED，等负责人决定继续本地回声处理还是单独授权 SmallWebRTC 比较。审查见 [Muse 审查](reviews/R2-02-gates-muse-review.md)。


- R2-02 B 比较更新：浏览器麦克风授权成功，AEC 设置已启用；本机 WebRTC 媒体连接未建立，五轮未执行。当前 BLOCKED 于连接，03 仍未授权。审查见 [Muse 审查补记](reviews/R2-02-smallwebrtc-muse-review.md)。

- 本轮 15:38 开始，做：安全备份自有源码，再续做 02 隔离连接诊断。

- 本轮备份完成：私有仓库 https://github.com/Frankzjh/mira-code ，main 提交 457fe27；主要目录 MIRA、MIRA-Jarvis、MIRA-仓库检查、R2 隔离实验和验收脚本。
- R2-02：非麦克风 ICE 已通，候选对 RTT 1 毫秒。下一步从真实浏览器五轮回声结果开始；若仍失败，保留浏览器状态再复核。独立声源插话和五分钟真人会话仍待实测。见 reports/R2-02-smallwebrtc.md。本轮不是 02 整体验收通过。

- 2026-12-05 16:00 Muse 审查：非麦克风 ICE 对照诊断通过（ICE connected，RTT 0.001 秒）；代码推送已核实（mira-code main 提交 457fe27，.gitignore 已在）。R2-02 整体仍 BLOCKED：五轮真实扬声器回声测试 0/5 待做。审查见 [Muse 审查补记](reviews/R2-02-smallwebrtc-muse-review.md)。03 仍未授权。

- 本轮 16:17 开始，做：续接真实页面声学复测，核对超时与结果文件，保留浏览器状态。

- 16:17 轮断点：Windows 16:15 定时读取成功。上次复测服务等待超时，无当次五轮结果。本轮已恢复页面并增加按需入口，等待点击开始；以新结果的时间和实际轮数续接。

- 16:18 真实页面复测：已开启 AEC 的 48 kHz 麦克风可用。ICE 从 checking 约 15.003 秒后变为 disconnected，peer 停在 connecting；服务端收到音轨并生成 answer，但未记录 connected。五轮实际播放 0/5，误转写率不可计算。原记录缺候选对统计，根因未定。隔离重试入口已改为先以合成轨道建立连接，再用 replaceTrack 接入麦克风；失败也记录脱敏候选类型及收发计数。新路径待实际浏览器验证。

- 16:20 修订路径仍为 BLOCKED：用户浏览器合成轨道在切入麦克风前断开，无候选对；隔离有界面 Chrome 同源合成对照连接成功。声学 0/5，已停止重复真人点击，等待 Muse 复核。
- 2026-12-05 18:00 Muse 审查：16:17 轮次用户浏览器两次 ICE 尝试均在 checking 约 15 秒后 disconnected，未达 connected；五轮真实扬声器回声测试仍 0/5。隔离有界面 Chrome 合成对照连通（8/8），但入口与配置不同，根因未定。R2-02 整体仍 BLOCKED，03 仍未授权。审查见 [Muse 审查补记](reviews/R2-02-smallwebrtc-muse-review.md)。Codex 下一步：同一入口、同一配置纯合成对照＋脱敏 SDP 候选类别，再决定声学重测。
