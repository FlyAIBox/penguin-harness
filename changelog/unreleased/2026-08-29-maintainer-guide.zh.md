# 新增代码事实优先的 Maintainer 手册

- **Date:** 2026-08-29
- **Type:** process
- **Scope:** `docs`

[English](2026-08-29-maintainer-guide.md)

新增覆盖 Core、Server 与 Web 产品主链路的双语 Maintainer 手册，并使公开架构文档与实现中的数据所有权和 LLM outcome 契约保持一致。

## 细节

- 记录包边界、运行时组装、持久与短暂数据、Task 与恢复流程、能力归属、改动影响检查和分级维护风险表。
- 澄清 SQLite 对身份、授权和 Server 控制态具有权威性，而 Trace 仍是重建对话上下文的来源。
- 把 LLM outcome 文档更新为四值 `completed | aborted | retryable | fatal` 协议。
