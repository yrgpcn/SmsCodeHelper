> **Project Orchestrator v2.5｜单主 Agent 全流程自主交付（默认）**（源提交 `736892859afad88fe66d9498af9d857762c61acb`）
>
> ChatGPT 启动前一次性编排可形成完整成果的全部已授权剩余任务，明确范围、依赖、验收与审批边界；完整要求先存 GitHub Issue/PR，用户只需复制简短执行入口。未授权 backlog 不自动纳入。
>
> 单主 Codex 或 Antigravity 负责完整工作包，按工具、账号和额度实际支持的最大有用并发（`max_supported`）自行分工、隔离工作区、协调依赖并集成；额度不足则降低并发，不重复劳动。自主完成开发、适用测试、诊断整改、必要构建/打包、集成、文档及与实现者职责隔离的内部独立复审；普通发现自行整改并定向复测，简单任务如实记录不适用，不伪造正式 Review。
>
> 默认不安排阶段性 ChatGPT 审核或逐阶段指令。全部已授权未阻塞工作及内部复审整改完成后，一次性回写 GitHub 最新 HEAD、真实验证与残余问题，由 ChatGPT 最终独立终审及合并判断。仅重大需求/架构冲突、安全/隐私风险、权限/费用/生产等保留审批、超授权、真实外部/额度阻塞或整改预算耗尽等例外提前升级；只暂停受影响部分，其他独立安全任务继续。
>
> 保留既定每个失败签名默认最多三轮有实质变化的整改预算、低概率非关键问题暂缓、按需 CI/CircleCI、正式独立 Review、exact-HEAD、原生分支保护和用户审批；项目更严格规则优先。下文旧版阶段性审核或可选自主交付表述仅作历史，现行以本条为准。仅规范迁移，不授权自动派发、跨机自动执行、自动合并、定时器、通知、部署或扩大权限。

> **当前有效路由：Project Orchestrator v2.5**（`e753fa739a4b2c8940735c4788518c76625d73b1`）。新任务由 `agent:chat`（ChatGPT）负责规划、边界决策与 exact-HEAD 独立终审；执行由单主 `agent:codex` 或 `agent:antigravity`（`task-lease/v1` 互斥）按 `max_supported` 并发协调隔离子 Agent 完成，并自主整改 Tier 1 普通工程问题（不得自我批准）。已停用的 WorkBuddy 仅保留历史归档；Runner/CI 仅在任务实际使用或门禁需要时验证（Actions 外部阻塞时可评估已授权 CircleCI，不绕过 required checks）。完整要求存 GitHub 仓库、用户仅用简短入口、结果回写仓库；Tier 2 自动合并默认关闭，Tier 3 高风险/生产/权限/数据变更须用户明确授权；当前阶段边界为 `STAGE_ACCEPTED_READ_ONLY_MANUAL_HANDOFF / AUTONOMOUS_DISPATCH_BLOCKED`。

# SmsCodeHelper — Project Orchestrator v2 路由

- ChatGPT 负责需求、授权、独立审核与合并决策；单主 Codex 在已授权工作包内负责完整交付、普通问题自主整改，可以协调隔离的子 Agent。
- 不再启用 WorkBuddy 新任务路由；Runner/CI 仅在项目真实需要 CI 时提供独立验证。
- 必需 CI 无法使用 GitHub Actions 时，可评估已授权的 CircleCI；不得跳过当前 GitHub required checks 或扩展第三方权限。
- GitHub Issue/PR/最新 HEAD 是真实进度依据。原有上游版权/许可证、数据、平台和软件功能全部保持；引入契约不自动部署、启用服务或要求新增开发。

上游 v2 规范：https://github.com/yrgpcn/project-orchestrator/commit/c1838a3e67b01ff5e1fc756fdd594270391af5d5
