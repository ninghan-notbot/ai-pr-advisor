[English](mac-install.md) | [简体中文](mac-install.zh-CN.md)

# Install SCI Studio on an Apple-silicon Mac

Use [Mac Alpha13.1](https://github.com/ninghan-notbot/ai-pr-advisor/releases/download/desktop-v0.7.0-alpha.13.1/ai-pr-advisor-desktop-0.7.0-alpha.13.1-mac-arm64.zip) and its [SHA-256 checklist](https://github.com/ninghan-notbot/ai-pr-advisor/releases/download/desktop-v0.7.0-alpha.13.1/SHA256SUMS.txt). **Do not use the original Alpha13 Mac ZIP:** its signature is incomplete. That older attachment is retained only for history.

## First opening

1. Download the ZIP from this project’s GitHub release and extract it normally. Safari may extract it automatically. Open `SCI Studio.app` in Finder. No terminal command or developer tool is required.
2. This build is **ad-hoc signed**, without a verified Apple Developer ID or Apple notarization. If macOS says Apple cannot verify the app, choose **Done**, then open **System Settings → Privacy & Security → Open Anyway** for SCI Studio, after checking that the download came from this project.
3. Complete the system confirmation using a **valid Mac user login password** and choose **Open** when prompted. This is your Mac login password, not an Apple Account password or API key. A click on “Open Anyway” or “Modify Settings” without successful authentication is not approval. If authentication is unavailable, stop and resolve your Mac login access yourself or with Apple Support; do not bypass the security checks.
4. Open **Models & Settings** and configure your model only after the application starts. Your model provider’s fees and the app’s usage approval still apply. If replacing an older version, quit it first. Keep your application data; do not erase it to install this update.

These instructions apply only to the unmodified package linked above. Do not disable Gatekeeper, remove quarantine, or turn off system security. If the new package still says “damaged”, or no approval control appears, retain the exact error and macOS version for troubleshooting instead of repeating overrides. [Apple’s official opening instructions](https://support.apple.com/en-us/102445).

## What was actually checked

On 28 November 2026, the maintainer’s own Apple-silicon Mac (macOS 27.2.1, build 26B131) passed Safari download with quarantine, normal extraction, Finder opening, native password confirmation, closing and reopening, and isolated project-record and encrypted dummy-credential persistence. The installation check used the frozen ZIP served from a local download page; public GitHub download integrity is checked separately at publication. The friend’s M2 environment has **not** yet been validated. This is not a promise of compatibility with every macOS version or managed device.

No professional content or consulting behavior changed. No new paid model test was run. The package remains a pre-release; ad-hoc signing does not provide Apple’s developer identity or notarization assurance.

## Other downloads and license

- [Windows Alpha13 x64](https://github.com/ninghan-notbot/ai-pr-advisor/releases/download/desktop-v0.7.0-alpha.13/ai-pr-advisor-desktop-0.7.0-alpha.13-win-x64.exe): unchanged; this build has not had native Windows validation.
- [Skill content.7](https://github.com/ninghan-notbot/ai-pr-advisor/releases/download/desktop-v0.7.0-alpha.13/ai-pr-advisor-skill-0.7.0-content.7-generic.zip): unchanged; WorkBuddy installation remains unverified. Use this complete ZIP, not repository main or automatic Source code archives.
- [Desktop Alpha Evaluation License](https://github.com/ninghan-notbot/ai-pr-advisor/releases/download/desktop-v0.7.0-alpha.13/DESKTOP_LICENSE.txt), unchanged. The separate Skill remains MIT licensed.
