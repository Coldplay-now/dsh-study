# 学习路线

## 第一阶段：建立产品直觉

- 从源码构建并运行 Web UI。
- 使用 headless profile 完成一次简单任务。
- 记录 Profile、Bundle、Plugin 和 Service 的初步关系。

完成标准：能够说明 Harness 与模型 API、普通 Agent SDK 和固定编程助手的区别。

## 第二阶段：掌握 Cordis

- 阅读 `docs/cordis-primer.md`。
- 完成 `docs/cordis-tutorial/` 中的无密钥练习。
- 验证插件加载、依赖注入、事件和可逆 effect。

完成标准：能够独立编写插件、声明依赖，并解释插件卸载时资源如何清理。

## 第三阶段：追踪一次 Agent Turn

- 阅读 `docs/architecture.md` 和 `docs/agent-lifecycle.md`。
- 从用户输入追踪到 `turn/start`、`step/start` 和模型请求。
- 追踪模型工具调用直到 `tool/result` 写入 Session Event Log。

完成标准：完成 `traces/first-agent-turn.md`，并回答以下问题：

1. 用户消息在哪里进入 Agent inbox？
2. 谁创建 turn 和 step？
3. 模型历史如何从 Session Event Log 恢复？
4. 工具调用如何找到对应实现？
5. 工具结果如何进入下一次模型请求？

## 第四阶段：完成首个 Harness 插件

- 完成官方 first-plugin 教程。
- 在 `labs/repo-stats-tool/` 实现 `repo_stats` 工具。
- 为工具补充配置、权限行为和自动化测试。

完成标准：模型能调用该工具，Web UI 能展示结果，卸载插件后相关注册被清理。

## 推荐节奏

- 第 1 天：安装依赖，运行 Web 与 headless。
- 第 2 天：Cordis Primer 与教程前四章。
- 第 3 天：总体架构与 `agent-spine-demo`。
- 第 4 天：追踪一次完整 Agent turn。
- 第 5 天：Session Event Log 与 Tool Pipeline。
- 第 6 天：实现 `repo_stats` 插件。
- 第 7 天：补充配置、审批和测试，总结第一阶段。
