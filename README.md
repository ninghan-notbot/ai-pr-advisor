[English](README.md) | [简体中文](README.zh-CN.md)

# SCI Studio · Strategic Communications Intelligence Studio

SCI Studio turns enterprise management, brand marketing, public relations and crisis experience into repeatable AI decision support: diagnose the real business root cause, separate verified facts from unapproved assumptions, pair operational remedies with phased execution, and deliver audience-ready internal and external communication materials. It ships as a local desktop app using your own model API and as a standalone Agent Skill for compatible hosts.

**Public alpha pre-release for personal and internal evaluation — not a stable or enterprise-verified commercial product.** Always verify facts, dates, progress and commitments before sending outgoing copy.

The repository remains **`ninghan-notbot/ai-pr-advisor`**. The Skill identifier, application data identifiers and release filenames retain `ai-pr-advisor` for upgrade compatibility.

## Download the latest pre-release (Alpha15)

| Download | Version and actual validation scope |
|---|---|
| [Mac · Apple silicon](https://github.com/ninghan-notbot/ai-pr-advisor/releases/download/desktop-v0.8.0-alpha.15/ai-pr-advisor-desktop-0.8.0-alpha.15-mac-arm64.zip) | Desktop **0.8.0-alpha.15** (ad-hoc signed, no Apple notarization). Local codesign, 7-persona packaged GUI audit, 122/122 automated tests, and Alpha14 → Alpha15 data/settings/key migration verified on Apple-silicon Mac. **Internet-downloaded quarantine Gatekeeper opening has not yet been re-run on Alpha15**; third-party Macs remain unverified. No Intel Mac build. |
| [Windows · x64 portable EXE](https://github.com/ninghan-notbot/ai-pr-advisor/releases/download/desktop-v0.8.0-alpha.15/ai-pr-advisor-desktop-0.8.0-alpha.15-win-x64.exe) · [ZIP](https://github.com/ninghan-notbot/ai-pr-advisor/releases/download/desktop-v0.8.0-alpha.15/ai-pr-advisor-desktop-0.8.0-alpha.15-win-x64.zip) | Desktop **0.8.0-alpha.15**; `app.asar` and `content/` are aligned with Mac, **not yet run on native Windows hardware**. |
| [Complete Agent Skill ZIP](https://github.com/ninghan-notbot/ai-pr-advisor/releases/download/desktop-v0.8.0-alpha.15/ai-pr-advisor-skill-0.8.0-content.9-generic.zip) · [Codex](https://github.com/ninghan-notbot/ai-pr-advisor/releases/download/desktop-v0.8.0-alpha.15/ai-pr-advisor-skill-0.8.0-content.9-codex.zip) · [WorkBuddy](https://github.com/ninghan-notbot/ai-pr-advisor/releases/download/desktop-v0.8.0-alpha.15/ai-pr-advisor-skill-0.8.0-content.9-workbuddy-market.zip) | Professional content **0.8.0-content.9**, also bundled in Alpha15; **WorkBuddy live import and invocation remain unverified**. |

[Alpha15 release notes](https://github.com/ninghan-notbot/ai-pr-advisor/releases/tag/desktop-v0.8.0-alpha.15) · [Alpha15 SHA-256](https://github.com/ninghan-notbot/ai-pr-advisor/releases/download/desktop-v0.8.0-alpha.15/SHA256SUMS.txt) · [Mac installation guide](docs/mac-install.md) · [Previous Alpha14 release](https://github.com/ninghan-notbot/ai-pr-advisor/releases/tag/desktop-v0.8.0-alpha.14) · [Alpha13.1 release](https://github.com/ninghan-notbot/ai-pr-advisor/releases/tag/desktop-v0.7.0-alpha.13.1)

**Use these dedicated assets.** GitHub's automatic “Source code” archives are not desktop apps and contain the older repository Skill (`0.6.4-draft.2`). Cloning `main` or using its old manifest does **not** install `0.8.0-content.9`. Historical Alpha14, Alpha13.1 and Alpha13 assets remain archived in GitHub Releases (original Alpha13 Mac had an incomplete signature and is not recommended).

## What distinguishes SCI Studio from ordinary chat AI

- **Structured PR decision discipline (`0.8.0-content.9`)**: separates confirmed facts, unverified items, approved scope and hard redlines; pairs operational remedies with 0–72h phased ownership, causal escalation triggers, and gated audience-ready drafts.
- **Real document & image attachments**: local parsing for text-based **PDF** (`unpdf`, MIT) and **Word `.docx`** (`mammoth`, BSD-2-Clause) with magic-byte checks and scanned-PDF warnings, plus clipboard/drag-and-drop **PNG/JPEG/WebP** multimodal payloads (in addition to TXT, Markdown and CSV). Legacy `.doc` is not supported.
- **Reusable Organization & Brand Profile**: define baseline positioning, audiences, voice and redlines once in **Models & Settings** with per-project opt-out in **Project & sources** (never overrides project-specific facts or approvals).
- **Controlled SCI Benchmark v2 (24 enterprise briefs: 16 regression + 8 strictly untouched held-out `N01–N08`, pinned model, independent `claude-opus-5-5` blind pairwise judge, web search off)**:
  - **Objective Hard Gate**: **24/24 (100%)**, `0` critical errors, `0` warnings, `100%` execution skeleton, `0` internal check-line leaks.
  - **`0.8.0-content.9` vs Ordinary AI**: **87.5% (21/24)** blind win rate (`93.8%` on 16 regression; `75.0%` on 8 untouched held-out) — up from `0.8.0-content.8` (`81.3%`) and `0.7.0-content.7` (`18.8%`).
  - **`0.8.0-content.9` vs `0.8.0-content.8`**: **70.8% (17/24)** blind win rate (`75.0%` regression; `62.5%` untouched held-out).
  - **`0.8.0-content.9` vs Strong Senior PR Consultant Prompt**: **29.2% (7/24)** (`37.5%` regression; `12.5%` untouched). `content.9` beats the strong prompt on **factual discipline (`3.83` vs `3.75`)** and **execution completeness (`3.88` vs `3.38`)**, while honestly trailing on **copy conciseness/clarity (`2.88` vs `3.79`)** due to denser executive scaffolding — targeted in the next content iteration.
  - *Scope caveat*: Benchmarks reflect 24 synthetic/historical briefs under one controlled model/judge configuration and do not claim universal superiority across all models or live enterprise deployments.

## Start using it

**Desktop:** download the matching asset, extract the Mac ZIP or open the Windows portable EXE, then open **Models & Settings**. Select from 13 alphabetically sorted cloud provider presets or a custom compatible endpoint, enter your own API key and model, and approve usage controls before sending. Press `Enter` to send (`Shift+Enter` for a new line; IME-safe), drag-drop files or paste screenshots directly into the composer, and copy individual messages or drafts with one click.

**Mac Alpha15 is ad-hoc signed, without Developer ID signing or Apple notarization.** If macOS reports that Apple cannot verify a browser download, choose Done, then **System Settings → Privacy & Security → Open Anyway**, and authenticate with your **Mac login password**. Do not disable Gatekeeper or strip quarantine manually. **Upgrading from Alpha13.1/Alpha14:** because ad-hoc builds have a new code hash on each release, macOS Keychain will prompt once (`"SCI Studio" wants to use "SCI Studio Safe Storage"`) on the first API request after upgrading — click **Always Allow** once to unlock your preserved encrypted API key. See the [installation guide](docs/mac-install.md).

**Skill:** download the **`0.8.0-content.9` ZIP above** and import it via your host's custom Skill import, keeping `SKILL.md` and all reference files together. WorkBuddy live import remains unverified.

## Versions, data and limitations

- Mac & Windows desktop: **0.8.0-alpha.15**; bundled professional content & Skill ZIPs: **0.8.0-content.9**.
- **Code / `main` remains Skill `0.6.4-draft.2`** as historical material, not the installation route for `0.8.0-content.9`.
- Desktop source code and private research cases are not published.
- **Unverified areas**: internet-downloaded macOS Gatekeeper quarantine on third-party Macs, native Windows x64 execution, WorkBuddy live host import, non-DeepSeek live cloud presets, and live paid external API/web-search runs after ad-hoc Keychain unlock.
- **Data & optional feedback:** desktop projects and materials are stored locally as **unencrypted JSON** (with automatic backups before upgrades, usage approvals, archiving and material removal, plus manual backup in Version & Updates). Relevant project records, attachments, recent conversation and professional guidance are sent to your chosen model provider. API keys use OS-encrypted storage (`safeStorage`) or session-only storage. **Optional feedback and usage telemetry are strictly OFF by default** (zero network requests while off); if explicitly enabled, only bounded non-text usage/friction signals or user-reviewed redacted feedback are sent, with one-click opt-out and remote purge.
- **Review outgoing copy:** the local static badge (`No local rule flags · verify external facts`) checks local phrasing rules only and does **not** verify external facts, dates or links.

## Licenses and attribution

- **Skill and original professional summaries:** [MIT License](LICENSE), also included in the `0.8.0-content.9` ZIPs.
- **Desktop binaries:** [Desktop Alpha Evaluation License](https://github.com/ninghan-notbot/ai-pr-advisor/releases/download/desktop-v0.8.0-alpha.15/DESKTOP_LICENSE.txt), allowing personal or internal evaluation of official unmodified binaries. This does not publish or open-source the desktop source.
- Third-party runtime dependencies (`unpdf`, `mammoth` and their transitive dependencies) retain their respective licenses as disclosed in the packaged `THIRD_PARTY_NOTICES.md`. [Project identifier guidance](TRADEMARKS.md) preserves ordinary attribution without implying endorsement. No private research library or consultation transcript is distributed.
