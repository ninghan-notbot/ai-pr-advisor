[English](README.md) · [简体中文](README.zh-CN.md)

# SCI Studio 0.9.6 · Invite Preview

**Strategic Communications Intelligence Studio** helps communications teams turn a brief into a plan, assign responsibilities and draft messages for different audiences. The desktop app combines Strategy Center with Media Intelligence Phase 4.

[SCI Studio at NotBot Labs](https://notbotlabs.com/products/sci-studio/) · [Downloads Center](https://notbotlabs.com/downloads/) · [Install or roll back](INSTALL.md) · [Release status](release-status.json)

In 0.9.6, Media Intelligence adds 9 zero-key domestic Chinese public sources (Bilibili video search, 36Kr, The Paper, Weibo/Douyin/Toutiao/Baidu public hot boards, sspai, and ifanr — 32 sources total, 17 Mainland China defaults), social share-link & plain-text/document/screenshot import with graceful login-wall fallback, evidence category filters, and opt-in grounded model web-clue search, while preserving Strategy Core `0.9.1-v10` and signed NotBot Labs updates. [GitHub Releases](https://github.com/ninghan-notbot/ai-pr-advisor/releases/tag/desktop-v0.9.6) remains the R&D backend and upgrade bridge for clients on 0.9.3 and earlier.

Enter your invite code on first launch to start a **60-day trial**. The activation check sends your code, an installation ID and the app version. Optional telemetry has its own consent and starts off. After expiry you can still view and export your local history. Open **License & Invite** in Settings to activate or refresh.

## From a brief to a reviewed draft

1. In **Models & Settings**, connect a provider or compatible local service, choose a model and approve usage limits. Review the effective token limit before approval. API billing depends on your provider.
2. In **Strategy Center**, describe the audience, confirmed facts, approvals and open questions. Specify an output language to override the brief’s language. The local fact guard flags issues such as unsupported execution claims, callback promises and contract guarantees.
3. Optionally enable **Claim Verifier self-check** for DeepSeek Flash or economy models such as GPT-6 Luna. It sends the project’s user turns and completed draft to the same model for an audit and, if needed, a focused repair. These 1–2 extra requests use approved limits with tools and search disabled. An unavailable check leaves the draft intact. Review facts, dates, citations and authority before publishing.

**DeepSeek V4 Pro requires manual verification.** In strict high-risk PR tasks it showed limits in distinguishing plans, facts and approvals. We recommend GPT-6 Luna, DeepSeek Flash with self-check or GPT-6.3 Astra. SCI keeps your selected model.

## Media Intelligence Phase 4

Monitor topics while the app runs, review trends and alerts, then preview and confirm a brief before adding it to a strategy project. Coverage depends on accessible public and free sources and your CSV/JSON imports. Missing results do not rule out activity. Commercial social APIs and off-device cloud monitoring are future milestones. Monitoring stops when you quit. AI analysis requires separate approval and allows at most 4,096 output tokens per request.

## Benchmark v10

Internal evaluation on 100 unseen cases, December 20, 2026. Blind wins list SCI first and the comparator second. Arrows show the change from the comparator to SCI.

| SCI configuration | Comparator | Cases | Blind wins | Other outcomes |
|---|---|---:|---|---|
| GPT-6.3 Astra + SCI | General AI, same model | 100 | 82.0% vs 8.0% | Qualified 55% → 80%, unauthorized promises 17 → 0 |
| GPT-6 Luna + SCI | General AI, same model | 100 | 68.0% vs 13.0% | Qualified 34% → 66%, English briefs answered in Chinese 5/20 → 0/20 |
| GPT-6 Luna + SCI | GPT-6.3 Astra direct | 100 | 42.0% vs 39.0% | Serious errors 61 → 26 (−57.4%) |
| DeepSeek Flash + SCI (+Self-Check) | General AI, same model | S18, 18 | 72.2% vs 0.0% | 13–0, 5 both-fail. Serious error rate 88.9% → 33.3% |

Against **Anthropic’s public open-source skills**, SCI’s blind win rates were **60.0%–83.3%** for Marketing (n=20 / 20 / 6) and **66.7%–80.0%** for Internal Comms (n=15 / 15 / 3). Sample sizes follow Astra, Luna and DeepSeek Flash in that order. These same-model comparisons excluded DeepSeek V4 Pro and commercial SaaS products.

GPT-6.3 Astra was both a competitor and the primary judge. Judges saw unlabeled answers. Claude Opus independently cross-checked only the S18 subset (n=18). Cases where both answers failed stayed in the denominator. These internal results carry no third-party certification.

## Data, upgrades and licensing

Projects and backups are stored locally as unencrypted JSON. Consultations send guidance, selected project records, attachments and recent conversation to your chosen provider. Its retention terms apply. Keys use OS-protected or session-only storage. Optional telemetry starts off.

Upgrading from **0.9.4**, **0.9.3**, **0.9.2**, **0.9.1**, **0.9.0** or **0.8.0-alpha.16** keeps `ai-pr-advisor` and `ai-pr-advisor-sentiment` in place. Back up both before upgrading and preserve both during rollback.

Desktop binaries use the [desktop license](DESKTOP_LICENSE.txt). See [third-party notices](THIRD_PARTY_NOTICES.md) and [trademarks](TRADEMARKS.md).
