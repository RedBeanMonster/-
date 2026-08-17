
这个 400 错误是因为聊天被抢占时，检查点里留下了带 `tool_calls` 的 AI 消息，但没有对应的 `ToolMessage`。下次说「过来」时，LangGraph 把这段不完整历史合并进请求，OpenAI 兼容 API 就会拒绝。

修复：在每次 LLM 调用前，用 `repair_tool_call_pairs()` 补全缺失的 `ToolMessage`（内容为「被新指令打断了」）。

让npc把东西存进箱子时候他说他背包里没有东西。问他背包里有什么的时候他回复正常