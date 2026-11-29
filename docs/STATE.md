> **现行治理更新（v2.5，源提交 `736892859afad88fe66d9498af9d857762c61acb`）**：单主 Agent 全流程自主交付为默认，按 [现行路由](ROUTING.md) 实施；旧版状态和源提交仅供历史追溯。新任务以 GitHub 当前授权为准，不启用自动派发。

> **当前 Project Orchestrator 版本：v2.5**（`manual-pr`，`e753fa739a4b2c8940735c4788518c76625d73b1`）。支持单主 Codex（`agent:codex`）或 Google Antigravity（`agent:antigravity`）+ `max_supported` 并发子 Agent，由 ChatGPT 独立 exact-HEAD 终审；阶段边界：`STAGE_ACCEPTED_READ_ONLY_MANUAL_HANDOFF / AUTONOMOUS_DISPATCH_BLOCKED`（文档/评论不自动派发，未启用自动合并或本地调度器）。以下原有状态与历史记录保持不变，实时任务以 GitHub Issue/PR 为准。

# SmsCodeHelper — Project Orchestrator v2 协作状态

本仓库已引入 Orchestrator v2 协作约定，**不表示软件进行了版本更新、功能开发或部署**。当前代码与产品来源、许可及历史不因协作契约改变；最新任务与真实进展按本仓库 GitHub Issue/PR 认定。

仅在某项任务实际使用 CI，或 CI 属于其验收/合并的必要条件时才检查可用性及 CircleCI 备选；首次引入无需预检或配置 CI。
