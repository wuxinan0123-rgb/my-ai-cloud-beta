# MY AI — Product risk controls and public launch checklist

## Product promise
MY AI is a personal AI secretary that builds a user-controlled working memory, helps organize ideas and projects, and turns goals into tasks. It must never claim to know everything about a person or silently change its understanding of them.

## Core risks and required controls

| Risk | Example | Product control before public beta |
|---|---|---|
| Privacy leakage | One user's memories appear in another user's account | Authentication, per-user database isolation, authorization tests, encrypted backups; no public multi-user release before these exist |
| Over-collection | Assistant stores sensitive or irrelevant conversation details | Opt-in memory extraction, sensitive-data exclusions, review-before-save, visible source and category |
| Incorrect memory | AI turns an inference into a claimed fact | Separate facts from hypotheses, confidence/source display, user correction, version history and rollback |
| Unwanted action | AI sends a message or changes an account without permission | Least-privilege permissions, preview-before-action, explicit confirmation for high-impact actions, audit log, revoke controls |
| Hallucinated planning | AI invents deadlines, progress or commitments | Label suggestions as proposals, show source data, never fabricate dates/status, require approval for external commitments |
| Model/API exposure | API key leaks through browser or repository | Server-side secrets only, environment variables/secret manager, rotate leaked keys, never ship .env |
| Abuse and cost | Automated requests exhaust model budget | Rate limits, quotas, abuse monitoring, request-size limits and budget alerts |
| Data loss | Device failure destroys local memory | Tested encrypted backup/restore, export, account deletion and recovery process |
| Legal/compliance | Personal data processing without clear notices or lawful basis | Privacy notice, terms, retention/deletion policy, consent records, data-processing review, UK GDPR assessment before UK public launch |

## Existing V0.5 cloud-beta candidate boundaries
- Invite-only account registration, login, logout and server-side password hashing are implemented.
- Personal data is stored in a separate SQLite database file per account; automated tests cover cross-account memory isolation and unauthenticated access.
- The deployment template uses a persistent disk and one service instance. This is not a horizontally scalable architecture.
- HTTPS/secure-cookie settings and baseline origin/security headers are included in the deployment template, but a real domain and hosted deployment still need configuration and verification.
- Memory proposals and growth-model updates require user review. Action permissions default to disabled; the audit system records decisions but does not execute external actions.
- Project management, task decomposition and daily briefing are included.
- Application-level encryption, email verification, password reset, account deletion workflow, tested backups/restore, central monitoring, quotas and independent security review are not yet complete.

**Do not invite external testers until the cloud beta checklist passes on the actual hosted service.** This is a cloud-beta candidate, not a production-hardened public service.

## Gate checklist before inviting public users
1. Deploy the invite-only service and verify HTTPS, persistent storage and secure cookies.
2. Repeat tenant-isolation and authorization tests against the hosted domain.
3. Add email verification, password reset and account deletion.
4. Configure encrypted backups and complete a restore drill.
5. Finalize privacy notice, terms, retention/deletion policy and consent flow.
6. Add monitoring, error reporting, abuse controls, quotas and budget alerts.
7. Run dependency, API authorization and independent security tests.
8. Invite a small closed group only after the above checks pass.
9. Migrate to PostgreSQL before multi-instance scaling.
10. Only then consider public registration and paid plans.

## Suggested staged launch
- Stage 1: personal local testing.
- Stage 2: closed beta with a small invited group after security gates 1–8 are completed.
- Stage 3: public waitlist and product hunt/community launch after onboarding, privacy documentation, support and billing are ready.

## Marketing copy (draft)

### One-line positioning
**MY AI — 不只是回答你，而是逐渐理解你、帮你把想法变成行动的私人 AI 秘书。**

### Landing-page hero
**让 AI 真正了解你。**

把想法、目标、项目和日常事务交给一个持续学习你工作方式的私人 AI。MY AI 帮你整理思路、建立个人记忆、拆解目标、跟进任务；重要记忆和关键操作始终由你掌控。

CTA draft: **申请 MY AI 内测**

### Social launch post
我们每天都在和 AI 对话，但很多时候，每次对话都像重新认识一次。

我们正在开发 MY AI：一款围绕“一个人”持续成长的私人 AI 秘书。

它不追求什么都替你回答，而是专注于理解你的想法、记住你确认过的重要信息、整理个人知识、管理项目与任务，并把模糊目标拆成下一步行动。

你可以查看、修改和删除记忆；AI 的长期学习需要你的确认；重要操作必须经过授权。

我们正在打磨早期版本，准备邀请首批体验者。关注后续进展，一起探索私人 AI 的下一种形态。

**MY AI — Your Personal AI. Your Second Mind.**

### Short video script (30 seconds)
- 0–5s: “你是否也觉得，每次打开 AI，都要重新解释自己？”
- 5–12s: Show scattered notes and unfinished projects. “想法很多，目标很多，却很难持续推进。”
- 12–22s: Show MY AI memory, project list and task breakdown. “MY AI 逐渐理解你的工作方式，整理想法、管理项目、拆解行动。”
- 22–27s: Show memory approval and permission settings. “记忆由你确认，关键操作由你授权。”
- 27–30s: “MY AI。让 AI 真正了解你。申请内测。”

### Claims to avoid until proven
- “完全了解你 / 读懂你的一切”
- “像你本人一样思考”
- “绝对安全 / 永不泄露”
- “完全自主替你处理所有事务”
- Any unverified performance, user-count, accuracy or productivity statistics.
