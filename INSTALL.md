# Install SCI Studio 0.9.6 · Invite Preview

[SCI Studio at NotBot Labs](https://notbotlabs.com/products/sci-studio/) · [Downloads Center](https://notbotlabs.com/downloads/)

[SCI Studio 产品官网](https://notbotlabs.com/zh/products/sci-studio/) · [下载中心](https://notbotlabs.com/zh/downloads/)

Choose the desktop asset for your system. Source archives and Skill ZIPs cannot launch the desktop application. The packaged app requires no Node, Python or Git installation.

| System | Desktop asset | Start |
|---|---|---|
| Apple silicon Mac | `ai-pr-advisor-desktop-0.9.6-mac-arm64.zip` | Extract and open `SCI Studio.app` |
| Intel Mac | `ai-pr-advisor-desktop-0.9.6-mac-x64.zip` | Extract and open `SCI Studio.app` |
| Windows x64 | `ai-pr-advisor-desktop-0.9.6-win-x64.exe` | Run the portable app |
| Windows x64 archive | `ai-pr-advisor-desktop-0.9.6-win-x64.zip` | Extract the full folder and run SCI Studio |

For manual downloads, compare the file’s SHA-256 with [SHA256SUMS.txt](https://downloads.notbotlabs.com/sci-studio/releases/0.9.6/SHA256SUMS.txt) before opening it. Starting with 0.9.4, **Version & updates** verifies the NotBot Labs manifest’s Ed25519 signature before parsing. **Download & verify build** checks the size and SHA-256 before saving. To resume an interrupted download, select the same destination. Installation is manual. Manifest signing is separate from code signing and Apple notarization.

[GitHub Releases](https://github.com/ninghan-notbot/ai-pr-advisor/releases/tag/desktop-v0.9.6) remains the R&D backend and upgrade bridge for clients on 0.9.3 and earlier.

[GitHub Releases](https://github.com/ninghan-notbot/ai-pr-advisor/releases/tag/desktop-v0.9.6) 继续作为研发后端，并为 0.9.3 及更早版本的客户端提供升级通道。

## Activate your invite

Connect to the internet and enter your code. The 60-day trial starts on the first activation date (UTC) and binds to the displayed device ID. Trials need an online check at least every seven days. Permanent licenses need one every 365 days. Keep the code for future checks if OS encryption is unavailable. Choose **Browse history (read-only)** to view and export local records before activation or after expiry. Refresh an extension in **Models & Settings → License & Invite**. Activation is independent of optional telemetry.

首次联网激活后，试用期按 UTC 日期计算，共 60 天。试用授权每 7 天、永久授权每 365 天需联网核验一次。若系统加密不可用，请自行妥善保存邀请码。未激活或到期后，仍可只读查看和导出本地记录。延期后在「模型与设置 → 授权管理」中刷新。激活与可选遥测相互独立。

## Upgrade and rollback

When upgrading from **0.9.5**, **0.9.4**, **0.9.3**, **0.9.2**, **0.9.1**, **0.9.0** or **0.8.0-alpha.16**, quit the app and back up both `ai-pr-advisor` and `ai-pr-advisor-sentiment` if present. Keep the advisory and Media Intelligence folders intact and separate. Replace only the application. To roll back, quit 0.9.6, save a fresh copy of both folders and reopen the previous application. Keep the pre-upgrade copies available if the older version cannot read newer records.

从 0.9.4、0.9.3、0.9.2、0.9.1、0.9.0 或 0.8.0-alpha.16 升级或回退前，先退出应用，分别备份并完整保留上述两个数据目录，只替换应用程序。请勿合并或清空数据目录。

## First consultation

1. Open **Models & Settings**. Enter the provider endpoint, API key and a model available to your account. Review the effective output limit and approve usage. A consumer chat subscription may have separate API billing.
2. Start a Strategy Center project. The provider receives selected project data. For DeepSeek Flash or GPT-6 Luna, consider **Enable Claim Verifier self-check**. This opt-in sends user turns and the draft to the same provider for 1–2 extra requests under the existing approval. Verify all high-risk drafts manually, especially with DeepSeek V4 Pro.
3. Media Intelligence Phase 4 monitors accessible public and free sources while the app runs and accepts CSV/JSON imports. Approve model usage separately. Preview and confirm a brief to transfer it to Strategy Center. Commercial social APIs and off-device cloud monitoring are planned for later.

## Standalone Skill

Choose the generic, Codex or WorkBuddy layout of `ai-pr-advisor-skill-0.9.1-v10`. Preserve the complete `ai-pr-advisor/` directory, including references and licenses. Follow the [host installation instructions](docs/skill-distribution.md). Desktop features such as the local guard and Media Intelligence require the app.

See [Benchmark v10 and evaluation limits](README.md#benchmark-v10) or [中文评测说明](README.zh-CN.md#benchmark-v10-内部评测).
