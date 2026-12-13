![Hi, I'm Fan · AI Agents & Java Backend](./fan.svg)

你好，我是 **Fan**，中南财经政法大学信息安全专业 2028 届本科生。正在寻找 **AI Agent 开发** 和 **Java 后端开发** 实习机会。

我用 Python 做语音助手，用 Java 写判题系统。两个项目都遇到了同一个问题，**迟到的结果还能用吗？**

## [Aemeory · 星忆](https://github.com/Xiangyfff/Aememory) ｜ 实时多模态陪伴 Agent

`Python` `FastAPI` `asyncio` `WebSocket` `RAG` `Electron`

![语音输入 → 语音识别 → Agent → 语音播报](./voice.svg)

玩家问「刚才打开的是什么界面？」星忆刚答到一半，玩家又切换画面，追问「那现在呢？」

- **插话与记忆**　插话时立即停播，用轮次 ID 拦截迟到的回答。Agent 可按需读屏、查攻略或回忆上次对话。
- **混合检索**　在开发版的 46 道正例上，融合全文与向量检索并重排后，Recall@5 从关键词基线的 **70.7% 提升至 83.7%**。

[实机截图](https://github.com/Xiangyfff/Aememory#项目预览) · [轮次取消源码](https://github.com/Xiangyfff/Aememory/blob/main/engine/src/companion_engine/runtime/core/cancel.py) · [工具调用源码](https://github.com/Xiangyfff/Aememory/blob/main/engine/src/companion_engine/providers/chat.py) · [检索评测](https://github.com/Xiangyfff/Aememory#性能与评测)

## [JudgeX](https://github.com/Xiangyfff/JudgeX) ｜ 分布式在线判题系统

`Java 17` `Spring Boot` `MySQL` `Redis` `RocketMQ` `Docker`

![节点掉线 → 租约到期 → 任务接管 → 结果校验](./handoff.svg)

判题节点中途掉线，另一台机器接手了任务。这时原节点恢复了，谁能写入最终结果？

- **故障接管**　Worker 定期续租，租约到期后其他节点可接管。写回时校验执行轮次，拒绝旧节点的迟到结果。
- **并发测试**　本机进程模式下关闭 MQ，3 个用户并发，每组提交 24 次。Worker 从 1 个增至 2 个后，排队时间 P50 从 **2.95 秒降至 0.99 秒**。

[故障接管演练](https://github.com/Xiangyfff/JudgeX/blob/main/docs/MULTI-NODE-TEST.md) · [沙箱测试](https://github.com/Xiangyfff/JudgeX/blob/main/docs/SANDBOX-TESTS.md) · [性能报告](https://github.com/Xiangyfff/JudgeX/blob/main/docs/PERFORMANCE-TEST.md) · [复跑脚本](https://github.com/Xiangyfff/JudgeX/blob/main/scripts/performance/README.md)
