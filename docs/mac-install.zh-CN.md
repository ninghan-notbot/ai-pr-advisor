[English](mac-install.md) | [简体中文](mac-install.zh-CN.md)

# 在 Apple 芯片 Mac 安装 SCI Studio

请下载 [Mac Alpha13.1](https://github.com/ninghan-notbot/ai-pr-advisor/releases/download/desktop-v0.7.0-alpha.13.1/ai-pr-advisor-desktop-0.7.0-alpha.13.1-mac-arm64.zip)，对应 [SHA-256 校验清单](https://github.com/ninghan-notbot/ai-pr-advisor/releases/download/desktop-v0.7.0-alpha.13.1/SHA256SUMS.txt)。**不要继续使用原 Alpha13 Mac ZIP**：其签名不完整，旧附件仅作为历史保留。

## 首次打开

1. 从本项目 GitHub 发布页下载 ZIP，正常解压。Safari 可能自动解压；在 Finder 中打开 `SCI Studio.app`。不需要终端命令或开发工具。
2. 本版采用 **ad-hoc 签名**，没有经验证的 Apple Developer ID 身份，**尚未获得 Apple 公证**。若系统提示 Apple 无法验证，在确认下载确实来自本项目后，点击“完成”，进入“**系统设置 → 隐私与安全 → 仍要打开**”，核对对象是 SCI Studio。
3. 使用有效的 **Mac 用户登录密码**完成系统认证，再按提示选择“打开”。这不是 Apple 账户密码，也不是 API Key。只点击“仍要打开”或“Modify Settings”，不代表认证已成功；若无法完成认证，请停止，由本人或 Apple 支持处理 Mac 登录问题，不绕过安全检查。
4. 程序打开后再进入“模型与设置”配置模型。服务商费用和应用用量授权依然适用。替换旧版前先退出旧程序；保留应用数据，不要为了安装而清空历史。

以上仅适用于上方本项目未经修改的安装包。不关闭 Gatekeeper、不删除隔离属性、不关闭系统安全防护。若新包仍提示“已损坏”，或没有可用的放行入口，请保留准确报错与 macOS 版本排查，不反复强行放行。[Apple 官方操作说明](https://support.apple.com/zh-cn/102445)。

## 实际验证范围

2026 年 11 月 28 日，已在维护者自己的 Apple 芯片 Mac（macOS 27.2.1，构建号 26B131）完成：Safari 带隔离标记下载、正常解压、Finder 打开、系统密码认证、关闭重开，以及隔离项目记录和加密虚拟凭据的持久化检查。安装验收使用由本机下载页提供的冻结 ZIP；公开 GitHub 下载完整性在发布时另行核对。**朋友的 M2 环境尚待验证**，不代表所有 macOS 版本或受管理设备均通过。

没有改动专业内容或咨询行为，没有新增收费模型测试。这仍是预发布版本；ad-hoc 签名不具备 Apple 开发者身份认证或公证保障。

## 其他下载与许可

- [Windows Alpha13 x64](https://github.com/ninghan-notbot/ai-pr-advisor/releases/download/desktop-v0.7.0-alpha.13/ai-pr-advisor-desktop-0.7.0-alpha.13-win-x64.exe)：原包不变；本版尚无 Windows 原生验证。
- [Skill content.7](https://github.com/ninghan-notbot/ai-pr-advisor/releases/download/desktop-v0.7.0-alpha.13/ai-pr-advisor-skill-0.7.0-content.7-generic.zip)：原包不变；WorkBuddy 安装尚未验证。使用完整 ZIP，不使用仓库 main 或自动生成的 Source code 包。
- [桌面 Alpha 评估许可](https://github.com/ninghan-notbot/ai-pr-advisor/releases/download/desktop-v0.7.0-alpha.13/DESKTOP_LICENSE.txt)不变。独立 Skill 继续使用 MIT 许可。
