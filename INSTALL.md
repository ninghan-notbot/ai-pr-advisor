# Install SCI Studio 0.9.1

[Download desktop-v0.9.1](https://github.com/ninghan-notbot/ai-pr-advisor/releases/tag/desktop-v0.9.1) and choose the desktop asset for your system. Source archives and Skill ZIPs cannot launch the desktop application. The packaged app requires no Node, Python or Git installation.

| System | Desktop asset | Start |
|---|---|---|
| Apple silicon Mac | `ai-pr-advisor-desktop-0.9.1-mac-arm64.zip` | Extract and open `SCI Studio.app` |
| Intel Mac | `ai-pr-advisor-desktop-0.9.1-mac-x64.zip` | Extract and open `SCI Studio.app` |
| Windows x64 | `ai-pr-advisor-desktop-0.9.1-win-x64.exe` | Run the portable app |

## Upgrade and rollback

When upgrading from **0.9.0** or **0.8.0-alpha.16**, quit the app and back up both `ai-pr-advisor` and `ai-pr-advisor-sentiment` if present. Keep the advisory and Media Intelligence folders intact and separate. Replace only the application. To roll back, quit 0.9.1, save a fresh copy of both folders and reopen the previous application. Keep the pre-upgrade copies available if the older version cannot read newer records.

从 0.9.0 或 0.8.0-alpha.16 升级或回退前，先退出应用，分别备份并完整保留上述两个数据目录，只替换应用程序。请勿合并或清空数据目录。

## First consultation

1. Open **Models & Settings**. Enter the provider endpoint, API key and a model available to your account. Review the effective output limit and approve usage. A consumer chat subscription may have separate API billing.
2. Start a Strategy Center project. The provider receives selected project data. For DeepSeek Flash or GPT-6 Luna, consider **Enable Claim Verifier self-check**. This opt-in sends user turns and the draft to the same provider for 1–2 extra requests under the existing approval. Verify all high-risk drafts manually, especially with DeepSeek V4 Pro.
3. Media Intelligence Phase 4 monitors accessible public and free sources while the app runs and accepts CSV/JSON imports. Approve model usage separately. Preview and confirm a brief to transfer it to Strategy Center. Commercial social APIs and off-device cloud monitoring are planned for later.

## Standalone Skill

Choose the generic, Codex or WorkBuddy layout of `ai-pr-advisor-skill-0.9.1-v10`. Preserve the complete `ai-pr-advisor/` directory, including references and licenses. Follow the [host installation instructions](docs/skill-distribution.md). Desktop features such as the local guard and Media Intelligence require the app.

See [Benchmark v10 and evaluation limits](README.md#benchmark-v10) or [中文评测说明](README.zh-CN.md#benchmark-v10-内部评测).
