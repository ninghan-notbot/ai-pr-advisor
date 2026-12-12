[English](README.md) | [简体中文](README.zh-CN.md)

# SCI Studio · Strategic Communications Intelligence Studio

SCI Studio helps you work through public relations, communication and brand decisions: clarify the goal, compare options and risks, and prepare practical actions and communication materials. It comes as a local desktop app using your chosen model API, and as an Agent Skill using a compatible host's model and tools.

**Public alpha pre-release for personal and internal evaluation, not a stable or enterprise-verified product.** Always verify facts, dates, progress and commitments before using outgoing text.

The repository remains **`ninghan-notbot/ai-pr-advisor`**. The Skill identifier, application data identifiers and frozen filenames retain `ai-pr-advisor` for compatibility.

## Download the latest pre-release (Alpha14)

| Download | Version and actual validation scope |
|---|---|
| [Mac · Apple silicon](https://github.com/ninghan-notbot/ai-pr-advisor/releases/download/desktop-v0.8.0-alpha.14/ai-pr-advisor-desktop-0.8.0-alpha.14-mac-arm64.zip) | Desktop **0.8.0-alpha.14** (ad-hoc signed, no Apple notarization). Local codesign, isolated packaged GUI test and local upgrade from Alpha13.1 verified on the maintainer’s Apple-silicon Mac. **Internet-downloaded quarantine Gatekeeper opening has not yet been re-run on Alpha14** (same ad-hoc signing setup as Alpha13.1). Friend’s M2 remains unverified. No Intel Mac build. |
| [Windows · x64 portable EXE](https://github.com/ninghan-notbot/ai-pr-advisor/releases/download/desktop-v0.8.0-alpha.14/ai-pr-advisor-desktop-0.8.0-alpha.14-win-x64.exe) · [ZIP](https://github.com/ninghan-notbot/ai-pr-advisor/releases/download/desktop-v0.8.0-alpha.14/ai-pr-advisor-desktop-0.8.0-alpha.14-win-x64.zip) | Desktop **0.8.0-alpha.14**; `app.asar` and `content/` are byte-identical to Mac, **not yet run on native Windows**. |
| [Complete Agent Skill ZIP](https://github.com/ninghan-notbot/ai-pr-advisor/releases/download/desktop-v0.8.0-alpha.14/ai-pr-advisor-skill-0.8.0-content.8-generic.zip) · [Codex](https://github.com/ninghan-notbot/ai-pr-advisor/releases/download/desktop-v0.8.0-alpha.14/ai-pr-advisor-skill-0.8.0-content.8-codex.zip) · [WorkBuddy](https://github.com/ninghan-notbot/ai-pr-advisor/releases/download/desktop-v0.8.0-alpha.14/ai-pr-advisor-skill-0.8.0-content.8-workbuddy-market.zip) | Professional content **0.8.0-content.8**, also bundled in Alpha14; **WorkBuddy live import and invocation remain unverified**. |

[Alpha14 release notes](https://github.com/ninghan-notbot/ai-pr-advisor/releases/tag/desktop-v0.8.0-alpha.14) · [Alpha14 SHA-256](https://github.com/ninghan-notbot/ai-pr-advisor/releases/download/desktop-v0.8.0-alpha.14/SHA256SUMS.txt) · [Mac installation guide](docs/mac-install.md) · [Previous Alpha13.1 release](https://github.com/ninghan-notbot/ai-pr-advisor/releases/tag/desktop-v0.7.0-alpha.13.1)

**Use these dedicated assets.** GitHub's automatic “Source code” archives are not desktop apps and contain the older repository Skill (`0.6.4-draft.2`). Cloning `main` or using its old installation manifest does **not** install `0.8.0-content.8`. Previous Alpha13.1 and Alpha13 attachments remain archived in GitHub Releases (original Alpha13 Mac had an incomplete signature and is not recommended).

## Start using it

**Desktop:** download the matching asset, extract the Mac ZIP or open the Windows portable EXE, then open **Models & Settings**. Select your provider, enter your own API key and model, and review the usage limits before approving requests. Press `Enter` to send (`Shift+Enter` for a new line; IME-safe). TXT, Markdown and CSV materials are supported; images, PDF and Word are not.

The app includes 13 provider presets and a custom compatible endpoint. Earlier live API testing covered Apple-silicon Mac with official DeepSeek `deepseek-v4-pro` (web search off). **Alpha14 added a 16-case internal benchmark (`0.8.0-content.8` vs ordinary AI blind win rate 81.3%, vs `0.7.0-content.7` 87.5%, vs a strong PR prompt 37.5% overall / 75% holdout, under a single pinned model with web search off), deterministic local phrasing checks, and isolated packaged GUI verification.** Other presets, native Windows execution, and live external web search remain unverified. Provider API charges apply; the app does not top up balances or automatically retry failures.

**Mac Alpha14 is ad-hoc signed, without Developer ID signing or Apple notarization.** If macOS reports that Apple cannot verify a browser download, choose Done, then System Settings → Privacy & Security → Open Anyway, and complete authentication with a valid **Mac login password**. Do not disable security protections or remove quarantine. See the [installation guide](docs/mac-install.md).

**Skill:** download the **0.8.0-content.8 ZIP above** and import it via your host's custom Skill import, keeping `SKILL.md` and all reference files together. WorkBuddy live import remains unverified. Host eligibility, tools, model and charges apply.

## Versions, data and limitations

- Mac & Windows desktop: **0.8.0-alpha.14**; bundled professional content & Skill ZIPs: **0.8.0-content.8** (adds Capital Markets `K41–K44`, Reputation/Restructuring/Stress-Test `K45–K48`, scenario-based routing, cleaner copy blocks without inline check-line clutter, and one-click draft copying).
- **Code / `main` remains Skill 0.6.4-draft.2** as historical material, not the installation route for `0.8.0-content.8`.
- Desktop source code and private research cases are not published.
- **Data & optional feedback:** desktop projects and materials are saved locally in **unencrypted JSON** (with automatic backups before upgrades, usage approvals, archiving and material removal, plus manual backup in Version & Updates). Relevant project records, recent conversation and professional guidance are sent to your chosen model provider. API keys use OS-encrypted storage or session-only storage. **Optional feedback and usage telemetry are strictly OFF by default** (zero network requests while off); if explicitly enabled, only bounded non-text usage/friction signals or user-reviewed redacted feedback are sent, with one-click opt-out and remote purge.
- **Review outgoing copy:** the local static check badge (`No local rule flags · verify external facts`) checks local phrasing rules only and does **not** verify external facts, dates or links.

## Licenses and attribution

- **Skill and original professional summaries:** [MIT License](LICENSE), also included in the `0.8.0-content.8` ZIPs.
- **Desktop binaries:** [Desktop Alpha Evaluation License](https://github.com/ninghan-notbot/ai-pr-advisor/releases/download/desktop-v0.8.0-alpha.14/DESKTOP_LICENSE.txt), allowing personal or internal evaluation of official unmodified binaries. This does not publish or open-source the desktop source.
- Third-party publications retain their rights and are linked in the package's source notes. [Project identifier guidance](TRADEMARKS.md) preserves ordinary attribution without implying endorsement. No private research library or consultation transcript is distributed.
