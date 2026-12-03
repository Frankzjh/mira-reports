# MIRA 第一阶段：可用贾维斯 — 任务索引（R2 · Muse 审查修订版）

**决策日期：2026-12-03。范围：仅第一阶段。**

最高产品需求以随包原样附带的《MIRA 最终需求总纲.md》为准。本 R2 落实 Muse 审查及男声/速度补丁，替代旧第一阶段任务包。总纲中的路线 B 不变；第一阶段只实现语音贾维斯核心，视觉、工具、跨会话记忆等仍保留为后续能力。本包不授予后续阶段施工权限。

## 使命与技术路线
唯一入口为既有 MIRA 桌面助手/控制台。说 Hi MIRA 唤醒，直接中文自由交流，连续对话，随时打断，成熟低沉男声，响应稳定且无需打开 Codex。先交付可用体验，再进入 Supervisor；视觉、电脑控制、智能办公室、政经情报、商业和技能进化仍属长期需求，不在本阶段实施。

选用 Pipecat + 现有 MIRA 控制台；优先利用官方本地音频 transport、轮次检测、打断、流式管线，复用已经工作的 Ollama Qwen 4B、现有唤醒、Sherpa-ONNX、Kokoro v1.1-zh（已有男声 ID 60/72/101，默认 60，以真实现有映射为准）。前台日常交流直连现有 Ollama 的本地接口，不经过完整 OpenClaw 工作流；不重新实现后台双脑路由、长期记忆或任务管理。保留已有 OpenClaw、STRATA、SQLite、共享记忆、异步队列以及全部业务成果。仅用同一语音会话的短期上下文完成第一阶段；已有跨会话记忆功能不拆除、不迁移。

Windows / RTX 2070 SUPER 8GB / 32GB 内存，已知 MIRA 127.0.0.1:18761、STRATA 127.0.0.1:18862；实际端口及模型 ID 先检查，不改动。既有软件状态来自所有者及 Codex 报告，非本文件作者实机核验。

## 优先级与旧指令处理
本包替代此前 OpenLive/VTuber 交互改造任务包与总纲中冲突的技术选型及施工顺序。原有产品使命和非冲突安全约束继续有效。旧 18 项施工包暂停，不执行其余任务。Pipecat 是当前选型，不重新开展框架海选。若存在明确兼容性障碍，报阻塞并保留现有系统，由负责人另行决策。

## 任务顺序（每次只授权一个）
| 文件 | 单项交付 | 前置 |
|---|---|---|
| 01_BASELINE.md | 只读盘点、真实模型速度、唤醒与麦克风归属证据 | 无 |
| 02_LOCAL_AUDIO.md | 隔离 Pipecat、本机音频、回声和唤醒交接可行性门槛 | 01 |
| 03_ASR.md | 复用真实中文识别 | 02 |
| 04_LOCAL_LLM.md | 真实本地流式对话与短期上下文 | 01、02 |
| 05_KOKORO_TTS.md | 既有 v1.1-zh 自定义适配、音色试听、分句播放 | 03、04 |
| 06_CONTINUOUS_BARGE_IN.md | 连续交互、打断、已播放上下文及延迟复测 | 05 |
| 07_WAKE_MIRA_ENTRY.md | 复用已验证唤醒接线、唯一入口、独立运行 | 06 |
| 08_ACCEPTANCE.md | 集中验收，不追加功能 | 07 |

所有任务结束必须留 PASS/FAIL/BLOCKED 结果、变更清单与回滚方法。只有经负责人明确授权才做下一项。R2 先提交 Muse 审查；通过后只授权 01。02 是硬门槛：未证明回声处理及唤醒交接，禁止进入 03–05。05 只安排一次三音色集中试听选定；08 再进行完整真人验收，不要求用户参与每项工程测试。不要把索引当作八项一次性施工授权。

## 真实产品验收目标
真人从唯一 MIRA 入口进入；待机唤醒、中文自由问答、上下文连续至少十轮、播放时自然打断、真实低沉男性声音、返回待机后再次唤醒、关闭 Codex 后正常使用。目标：常驻热模型普通问题从用户结束说话到首段实质回答中位数 ≤3秒、P95 ≤5秒（至少20轮；不把确认音计为回答），打断后停止旧声音目标 ≤500ms（至少5次）。P95 采用 nearest-rank（20轮排序第19个；更多样本取 ceil(0.95×n)），保留全部原始数值。声音质量为硬指标。此处延迟是产品验收预算，不是保证；实测不达标须报告瓶颈，不擅自降低标准。至少30分钟本机实测与一段集中真人验收，不以后台接口成功冒充产品可用；24小时可靠性未实测则不得声称已验证。

## 官方资料（核对所选固定版本，不照抄 main 的 API）
- https://github.com/pipecat-ai/pipecat/blob/main/examples/getting-started/06a-voice-agent-local.py — 本地音频示例，示例供应商可能需云端密钥，禁止原样启用。
- https://reference-server.pipecat.ai/en/stable/api/pipecat.transports.local.audio.html — LocalAudioTransport / 参数。
- https://docs.pipecat.ai/api-reference/server/services/llm/ollama — Ollama 本地适配。
- https://github.com/pipecat-ai/docs/blob/main/api-reference/server/utilities/turn-management/user-turn-strategies.mdx — 轮次与打断。
- https://github.com/pipecat-ai/pipecat/blob/main/examples/multi-worker/README.md — OpenClaw 双层后台工作示例；第二阶段参考，第一阶段禁止部署整套示例。

本包为施工规格，不是已实施代码或实机验证结果；实际版本、源文件路径、音频兼容性及性能仍待确认。
