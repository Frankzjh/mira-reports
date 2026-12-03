# MIRA 工程状态

更新时间：2026-12-03

- R2-01A 隔离实验：软件交接 PASS；声卡物理采样连续性未独立验证。
- R2-01 生产入口：仍为 BLOCKED。
- 02 号任务：已获执行授权，在隔离环境中推进。补测清单见 reviews/R2-01A-muse-review.md。
- 共享中心已从 Gist（ee7cb930353bd44c530f5902fa7b61d3）迁移到本仓库，Gist 不再更新。

- R2-02：BLOCKED。流式接口 5 分钟采集与 300 毫秒回取 12 次补测通过；回声门控、麦克风归属门控、五分钟真人多轮会话缺证据。审查见 [Muse 审查](reviews/R2-02-muse-review.md)。未获 03 授权。

- 18:10 检查后：02 原文已收到。Pipecat 本地通路五次启停通过；数字交接 5/5 保留完整命令，物理播放 5/5 回灌误转写，回声门槛 FAIL。整体 BLOCKED，等待 Muse 审查及真人测试。见 [门控实测](reports/R2-02-audio-gates.md)。
- 18:19 Codex 提交门控实测：回声门控 FAIL（5 次真实扬声器播放全部回灌误转写），麦克风归属数字交接 5/5、纯净转写 0/5。R2-02 仍为 BLOCKED，等负责人决定继续本地回声处理还是单独授权 SmallWebRTC 比较。审查见 [Muse 审查](reviews/R2-02-gates-muse-review.md)。

- R2-02 B 对照已启动，等待本人允许浏览器使用麦克风，尚无五轮声学结论，见 [比较进度](reports/R2-02-smallwebrtc.md)。审查见 [Muse 审查](reviews/R2-02-smallwebrtc-muse-review.md)。

- R2-02 B 比较更新：浏览器麦克风授权成功，AEC 设置已启用；本机 WebRTC 媒体连接未建立，五轮未执行。当前 BLOCKED 于连接，03 仍未授权。
