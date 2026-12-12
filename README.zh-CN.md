[English](README.md) | [简体中文](README.zh-CN.md)

# SCI Studio · 战略传播智能工作台

SCI Studio 帮助你处理公关、传播与品牌决策：明确目标，比较选择与风险，形成实际行动和沟通材料。它既可作为本地桌面应用连接你选择的模型 API，也可作为 Agent Skill 使用兼容宿主的模型与工具。

**公开 Alpha 预发布，可供个人及企业内部评估，不是稳定版或已获企业级验证的商业产品。** 对外使用文字前，请务必核对事实、日期、进度与承诺。

仓库保持为 **`ninghan-notbot/ai-pr-advisor`**。Skill 标识、应用数据标识及冻结附件名称继续保留 `ai-pr-advisor`，以兼容已有安装。

## 下载最新预发布（Alpha14）

| 下载入口 | 版本与实际验证范围 |
|---|---|
| [Mac · Apple 芯片](https://github.com/ninghan-notbot/ai-pr-advisor/releases/download/desktop-v0.8.0-alpha.14/ai-pr-advisor-desktop-0.8.0-alpha.14-mac-arm64.zip) | 桌面 **0.8.0-alpha.14**（ad-hoc 签名，尚无 Apple 公证）。已在维护者 Apple 芯片 Mac 完成签名校验、隔离打包应用交互实测与从 Alpha13.1 升级保留历史数据/加密 Key 验收。**本版尚未在浏览器下载隔离属性（quarantine）下重跑 Gatekeeper 首次放行**（沿用 Alpha13.1 相同签名机制）；朋友 M2 环境待验。没有 Intel Mac 包。 |
| [Windows · x64 便携 EXE](https://github.com/ninghan-notbot/ai-pr-advisor/releases/download/desktop-v0.8.0-alpha.14/ai-pr-advisor-desktop-0.8.0-alpha.14-win-x64.exe) · [ZIP](https://github.com/ninghan-notbot/ai-pr-advisor/releases/download/desktop-v0.8.0-alpha.14/ai-pr-advisor-desktop-0.8.0-alpha.14-win-x64.zip) | 桌面 **0.8.0-alpha.14**；包内 `app.asar` 与 `content/` 与 Mac 字节一致，**本版未在 Windows 实机运行**。 |
| [完整 Agent Skill ZIP（通用）](https://github.com/ninghan-notbot/ai-pr-advisor/releases/download/desktop-v0.8.0-alpha.14/ai-pr-advisor-skill-0.8.0-content.8-generic.zip) · [Codex 版](https://github.com/ninghan-notbot/ai-pr-advisor/releases/download/desktop-v0.8.0-alpha.14/ai-pr-advisor-skill-0.8.0-content.8-codex.zip) · [WorkBuddy 版](https://github.com/ninghan-notbot/ai-pr-advisor/releases/download/desktop-v0.8.0-alpha.14/ai-pr-advisor-skill-0.8.0-content.8-workbuddy-market.zip) | 专业内容 **0.8.0-content.8**，与 Alpha14 内置内容同源；**WorkBuddy 实机导入与调用尚待验证**。 |

[Alpha14 发布说明](https://github.com/ninghan-notbot/ai-pr-advisor/releases/tag/desktop-v0.8.0-alpha.14) · [Alpha14 SHA-256 校验清单](https://github.com/ninghan-notbot/ai-pr-advisor/releases/download/desktop-v0.8.0-alpha.14/SHA256SUMS.txt) · [Mac 安装说明](docs/mac-install.zh-CN.md) · [上一版本 Alpha13.1](https://github.com/ninghan-notbot/ai-pr-advisor/releases/tag/desktop-v0.7.0-alpha.13.1)

**请使用上述专用附件。** GitHub 自动生成的 “Source code” 压缩包不是桌面应用，包含的是仓库旧版 Skill（`0.6.4-draft.2`）。克隆 `main` 或使用旧安装清单，**都不能安装 `0.8.0-content.8`**。历史 Alpha13.1 与 Alpha13 附件继续保留（原 Alpha13 Mac 签名不完整，不推荐使用）。

## 开始使用

**桌面版：** 下载对应附件，解压 Mac ZIP 或打开 Windows 便携 EXE，进入“**模型与设置**”。选择服务商，填写自己的 API Key 与模型，确认用量上限后即可咨询。支持 `Enter` 直接发送、`Shift+Enter` 换行（兼容中文输入法），并支持文稿一键复制与升级前手动备份。当前支持 TXT、Markdown、CSV 与粘贴文本；暂不支持解析 PDF、Word 与图片。

应用提供 13 家服务商预设及自定义兼容接口。历史外部真机实盘主要验证过 Apple 芯片 Mac 上的官方 DeepSeek `deepseek-v4-pro`（关闭联网搜索）。**Alpha14 补充了 16 案例内部 Benchmark（单一固定模型、关闭联网、Claude Opus 5.5 独立盲评：`0.8.0-content.8` 对普通 AI 胜率 81.3%、对 `0.7.0-content.7` 胜率 87.5%、对强化公关提示词整体 37.5%／留出集 75%）、本地静态规则提醒及隔离环境打包应用实测。** 其他服务商预设、Windows 原生运行与外部付费联网搜索仍待实机验证。模型费用由服务商收取；应用不会自动充值或失败后自动重试。

**Mac Alpha14 采用 ad-hoc 签名，尚无 Developer ID 签名或 Apple 公证。** 浏览器下载后首次若提示 Apple 无法验证，请点击“完成”，到“系统设置 → 隐私与安全 → 仍要打开”，并用有效的 **Mac 登录密码**完成系统认证，再按提示打开。不要关闭安全防护或删除隔离属性，详见[安装说明](docs/mac-install.zh-CN.md)。

**Skill：** 下载上方完整的 **`0.8.0-content.8` ZIP**，通过宿主正式支持的自定义 Skill 入口导入，保留 `SKILL.md` 及全部参考文件。WorkBuddy 实机导入尚待验证。

## 版本、数据与限制

- Mac／Windows 桌面：**0.8.0-alpha.14**；内置专业内容与 Skill：**0.8.0-content.8**（新增资本市场披露 `K41–K44`、声誉／裁员／四视角压测 `K45–K48`、按场景自动路由、去除成稿内嵌 `本稿写入｜不写入` 校对行并新增文稿一键复制）。
- **Code／`main` 仍保留 Skill `0.6.4-draft.2`** 作为历史材料，不是新版 Skill 安装入口。
- 桌面私有源码与私有研究案例库均不公开。
- **数据与可选反馈：** 桌面项目与材料在本机以**未加密 JSON** 保存（升级、授权、归档与移除材料前自动备份，且支持手动备份）。咨询时会将相关项目记录、近期对话与专业指南发送给你选择的模型服务商；API Key 使用系统加密或仅本次会话保存。**可选反馈与活跃度统计默认严格关闭**（关闭态零网络请求）；仅在用户主动开启后才按级别发送不含原文的统计／本地摩擦信号或经用户预览确认的脱敏反馈，并支持一键退出与远端清除。
- **对外文稿须人工复核：** 界面中的本地提示（`未检出本地规则风险 · 外部事实仍需自核`）仅做本地静态措辞检查，**不代表外部事实、日期或链接已经核实**。

## 许可与署名

- **Skill 与原创专业总结：** [MIT 许可证](LICENSE)，各 `0.8.0-content.8` ZIP 内均包含完整许可证。
- **桌面二进制：** [桌面 Alpha 评估许可](https://github.com/ninghan-notbot/ai-pr-advisor/releases/download/desktop-v0.8.0-alpha.14/DESKTOP_LICENSE.txt)，允许个人或内部评估使用官方未修改安装包，不代表桌面源码公开或开源。
- 第三方出版物保留其权利，来源链接见包内说明。[项目标识说明](TRADEMARKS.md)保留正常署名，不暗示官方背书。不分发私有研究库或咨询原文。
