[English](README.md) | [简体中文](README.zh-CN.md)

# SCI Studio · Strategic Communications Intelligence Studio

SCI Studio turns enterprise management, brand marketing, public relations and crisis experience into repeatable AI decision support: diagnose the real business root cause, separate verified facts from unapproved assumptions, pair operational remedies with phased execution, and deliver audience-ready internal and external communication materials. It ships as a local desktop app using your own model API and as a standalone Agent Skill for compatible hosts.

**Public alpha pre-release for personal and internal evaluation — not a stable or enterprise-verified commercial product.** Always verify facts, dates, progress and commitments before sending outgoing copy.

The repository remains **`ninghan-notbot/ai-pr-advisor`**. The Skill identifier, application data identifiers and release filenames retain `ai-pr-advisor` for upgrade compatibility.

## Download the latest pre-release (Alpha16)

| Download | Version and actual validation scope |
|---|---|
| [Mac · Apple silicon](https://github.com/ninghan-notbot/ai-pr-advisor/releases/download/desktop-v0.8.0-alpha.16/ai-pr-advisor-desktop-0.8.0-alpha.16-mac-arm64.zip) | Desktop **0.8.0-alpha.16** (ad-hoc signed, no Apple notarization). Verified on Apple-silicon Mac: `127/127` automated tests, live OpenAI (`gpt-6.3-astra`, `gpt-6-luna`, `gpt-4.1`) + live DeepSeek (`deepseek-v4-pro`) real API calls, PDF/DOCX/image vision, native web search & citations, and Alpha15 → Alpha16 upgrade preserving projects/receipts/key. **Third-party Mac internet-downloaded quarantine Gatekeeper opening remains unverified.** No Intel Mac build. |
| [Windows · x64 portable EXE](https://github.com/ninghan-notbot/ai-pr-advisor/releases/download/desktop-v0.8.0-alpha.16/ai-pr-advisor-desktop-0.8.0-alpha.16-win-x64.exe) · [ZIP](https://github.com/ninghan-notbot/ai-pr-advisor/releases/download/desktop-v0.8.0-alpha.16/ai-pr-advisor-desktop-0.8.0-alpha.16-win-x64.zip) | Desktop **0.8.0-alpha.16**; `app.asar` and `content/` aligned with Mac, **not yet run on native Windows hardware**. |
| [Complete Agent Skill ZIP](https://github.com/ninghan-notbot/ai-pr-advisor/releases/download/desktop-v0.8.0-alpha.16/ai-pr-advisor-skill-0.8.0-content.10-generic.zip) · [Codex](https://github.com/ninghan-notbot/ai-pr-advisor/releases/download/desktop-v0.8.0-alpha.16/ai-pr-advisor-skill-0.8.0-content.10-codex.zip) · [WorkBuddy](https://github.com/ninghan-notbot/ai-pr-advisor/releases/download/desktop-v0.8.0-alpha.16/ai-pr-advisor-skill-0.8.0-content.10-workbuddy-market.zip) | Professional content **0.8.0-content.10**, also bundled in Alpha16; **WorkBuddy live import and invocation remain unverified**. |

[Alpha16 release notes](https://github.com/ninghan-notbot/ai-pr-advisor/releases/tag/desktop-v0.8.0-alpha.16) · [Alpha16 SHA-256](https://github.com/ninghan-notbot/ai-pr-advisor/releases/download/desktop-v0.8.0-alpha.16/SHA256SUMS.txt) · [Mac installation guide](docs/mac-install.md) · [Previous Alpha15](https://github.com/ninghan-notbot/ai-pr-advisor/releases/tag/desktop-v0.8.0-alpha.15) · [Alpha14](https://github.com/ninghan-notbot/ai-pr-advisor/releases/tag/desktop-v0.8.0-alpha.14) · [Alpha13.1](https://github.com/ninghan-notbot/ai-pr-advisor/releases/tag/desktop-v0.7.0-alpha.13.1)

**Use these dedicated assets.** GitHub's automatic “Source code” archives are not desktop apps and contain the older repository Skill (`0.6.4-draft.2`). Cloning `main` or using its old manifest does **not** install `0.8.0-content.10`.

## What distinguishes SCI Studio from ordinary chat AI

- **Executive PR decision discipline (`0.8.0-content.10`)**: separates confirmed facts, unverified items, approved scope and redlines; scales execution clocks to incident urgency (≤2 non-duplicative tables); delivers genuinely send-ready drafts without `[待核实]` placeholder clutter or self-defeating internal deliberation.
- **Official OpenAI & DeepSeek Responses API + Native Web Search**: live-verified on OpenAI (`gpt-6.3-astra`, `gpt-6-luna`, `gpt-4.1`) and DeepSeek (`deepseek-v4-pro`) with native `web_search`, structured citations, tool calls, and model-gated reasoning effort.
- **Real document & image attachments + Organization Profile**: local parsing for text-based **PDF** (`unpdf`, MIT) and **Word `.docx`** (`mammoth`, BSD-2-Clause) with magic-byte checks and scanned-PDF warnings, clipboard/drag-drop **PNG/JPEG/WebP** vision payloads, plus a reusable Organization & Brand Profile with per-project opt-out.
- **Controlled SCI Benchmark v3 (Same-Model Comparisons, Independent `claude-opus-5-5` Blind Judge, Web Search Off)**:
  - **`codex-cli` (24 cases: 16 regression + 8 strictly untouched `N01–N08`)**:
    - Objective Hard Gate: **24/24 (100%, 0 critical)**.
    - **`0.8.0-content.10` vs Ordinary AI**: **87.5% (21/24)** (`87.5%` on untouched `N01–N08`).
    - **`0.8.0-content.10` vs Strong Senior PR Consultant Prompt**: **50.0% outright wins / 41.7% loss / 8.3% tie (`12–10–2`, 58.3% non-loss)** — untouched `N01–N08` jumped from `12.5%` (`content.9`) to **50.0% wins / 62.5% non-loss (`4–3–1`)**.
  - **Real OpenAI `gpt-6.3-astra` API (8 brand-new strictly untouched `heldout_v3` cases `P01–P08`)**:
    - Objective Hard Gate: **`content.10` 8/8 (100%, 0 crit)** vs Ordinary AI `6/8`, Strong PR Prompt `5/8`, `content.9` `6/8`.
    - **`0.8.0-content.10` vs Ordinary `gpt-6.3-astra`**: **100% (8/8)** blind win rate (`factual_discipline: 4.00 vs 3.00`, `decision_quality: 4.00 vs 3.38`).
    - **`0.8.0-content.10` vs Strong Senior PR Prompt on `gpt-6.3-astra`**: **75.0% (6/8)** blind win rate (`0` vs `1` blind hard-fail; beats Arm B on factual discipline, decision quality, and copy usability).
  - *Scope caveat*: Benchmarks reflect 32 synthetic/historical briefs under two controlled model setups and do not claim universal superiority across all models or live enterprise deployments.

## Start using it

**Desktop:** download the matching asset, extract the Mac ZIP or open the Windows portable EXE, then open **Models & Settings**. Choose from 13 alphabetically sorted cloud presets (including OpenAI and DeepSeek) or a custom compatible endpoint, enter your API key and model, and approve usage controls before sending.

**Mac Alpha16 is ad-hoc signed, without Developer ID signing or Apple notarization.** If macOS reports that Apple cannot verify a browser download, choose Done, then **System Settings → Privacy & Security → Open Anyway**, and authenticate with your **Mac login password**. Do not disable Gatekeeper or strip quarantine manually. **Upgrading from Alpha13.1/14/15:** macOS Keychain will prompt once (`"SCI Studio" wants to use "AI PR Advisor Safe Storage"`) on the first API call after upgrading — click **Always Allow** once to unlock your preserved encrypted API key. See the [installation guide](docs/mac-install.md).

**Skill:** download the **`0.8.0-content.10` ZIP above** and import it via your host's custom Skill import, keeping `SKILL.md` and all reference files together. WorkBuddy live import remains unverified.

## Versions, data and limitations

- Mac & Windows desktop: **0.8.0-alpha.16**; bundled professional content & Skill ZIPs: **0.8.0-content.10**.
- **Code / `main` remains Skill `0.6.4-draft.2`** as historical material, not the installation route for `0.8.0-content.10`.
- Desktop source code and private research cases are not published.
- **Unverified areas**: third-party Mac browser-downloaded quarantine Gatekeeper flow, native Windows x64 execution, WorkBuddy live host import, and cloud presets other than OpenAI & DeepSeek.
- **Data & optional feedback:** desktop projects and materials are saved locally as **unencrypted JSON** (with automatic backups and manual backup in Version & Updates). Relevant project records, attachments, recent conversation and professional guidance are sent to your chosen model provider. API keys use OS-encrypted storage (`safeStorage`) or session-only storage. **Optional feedback and usage telemetry are strictly OFF by default** (zero network requests while off); if explicitly enabled, only bounded non-text usage/friction signals or user-reviewed redacted feedback are sent, with one-click opt-out and remote purge.
- **Review outgoing copy:** the local static badge checks local phrasing rules only and does **not** verify external facts, dates or links.

## Licenses and attribution

- **Skill and original professional summaries:** [MIT License](LICENSE), also included in the `0.8.0-content.10` ZIPs.
- **Desktop binaries:** [Desktop Alpha Evaluation License](https://github.com/ninghan-notbot/ai-pr-advisor/releases/download/desktop-v0.8.0-alpha.16/DESKTOP_LICENSE.txt), allowing personal or internal evaluation of official unmodified binaries.
- Third-party runtime dependencies (`unpdf`, `mammoth` and transitive dependencies) retain their respective licenses as disclosed in the packaged `THIRD_PARTY_NOTICES.md`. [Project identifier guidance](TRADEMARKS.md) preserves ordinary attribution without implying endorsement. No private research library or consultation transcript is distributed.
