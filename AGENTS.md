# AgentGate — Agent 行为入口

> AI 代码治理工具包（GitLab/GitHub 桥）。本文件是本仓 agent 行为规则的**单一来源**；
> `CLAUDE.md` 只是指向这里的薄指针。本仓自身的 agent workflow 细节在 `agent-instructions/AGENTS.md`。

## 权威文档（按需读，不进强制链）

| 场景 | 文档 |
|---|---|
| agent workflow / MR 入口 | `agent-instructions/AGENTS.md` |
| 开发者工作流与配置 | `USER_GUIDE.md`、`docs/04-ai-agent-workflow.md` |
| 风险模式 | `risk-types.md` |
| CI 结构 | `docs/05-ci-reference.md` |
| GitHub 接入 | `docs/08-github-rollout-kit.md` |

## 治理原则（高优先级）

1. **AgentGate 优先**：业务仓库被治理脚本/模板/CI 片段/rollout 阻塞或误导时，先修 AgentGate 源头并向本仓提 PR，再把相同修复同步到业务仓库。
2. **PR/MR 元数据门禁**：声明 PR/MR 就绪前必须过 `validate_mr.py` / `mr-validate`；**不能仅凭代码测试通过就声明完成**。
3. **稳定线保护**：`github-stable` 是被业务仓库引用的稳定分支，禁止删除、强制推送或重写历史，除非用户明确授权并已评估影响。
4. **启用顺序**：`github-stable` 先带上新能力，再合并业务仓库的 config；否则 `required_check_missing` 会阻断该仓库所有 PR。

## GitHub Workflow

- 不直接推 `main`；每次变更建分支 + PR。
- 合并后清理 Orca worktree：`orca worktree rm --worktree path:<abs> --delete-branch --json`
  （默认不用 `--force`），用 `orca worktree list --json` 复核已消失。
- Orca 派工、Task spec 五项与收工判据：见全局 `C:\Users\kevin\AGENTS.md` 及记忆
  `orca-orchestration-reference.md`。

## 提交自检（本仓历史坑）

- 改 `governance.config.yml` / 治理脚本后，同步更新测试里的 evidence 键（#129）。
- `git revert` 默认提交信息不带 AI-Usage trailer，会被 mr-validate 硬门拦；补空提交带 trailer。
- `risk:untested` 的 `reviewed:` 日期按 **UTC** 判定，本地时区早于 UTC 时写"明天"会直接 fail。
- 闸门必须挂在合并 step 的 `if` 上（step 内 `exit 0` 挡不住后续 step，#134/#135）。
