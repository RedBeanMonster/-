## Master-Executor 双 Agent 架构
### 1. 装配层：共享 Executor，独立 Master
`AgentStack` 在进程级共享一个 `ExecutorAgent`（背后是编译好的 LangGraph），每个 NPC 创建独立的 `MasterAgent`：

```Python
        self._executor = ExecutorAgent(graph)

    def master_for(self, session: Session, npc_id: int) -> MasterAgent:
        return MasterAgent(
            session=session,
            npc_id=npc_id,
            small_llm=self.small_llm,
            executor=self._executor,
            classifier=self.classifier,
            knowledge=self.knowledge,
            profile_extractor=self.profile_extractor,
        )
```

双模型配置：`small_llm` 给 Master（意图、闲聊、摘要），`main_llm` 给 Executor 图（工具调用）。

### 2. MasterAgent：前台调度员