# 调用链追踪

这里保存具体行为的端到端追踪。第一份追踪建议命名为 `first-agent-turn.md`，按下面的结构记录：

```text
用户输入
→ Agent inbox
→ turn/start
→ step/start
→ System Prompt 与历史组装
→ LLM stream
→ assistant/message
→ tool/call
→ Tool Pipeline
→ tool/result
→ 下一 Step 或 turn/end
```

每个节点记录事件名、实现文件、关键函数、输入输出以及验证证据。
