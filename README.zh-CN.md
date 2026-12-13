[English](README.md) | [简体中文](README.zh-CN.md)

# SCI Studio · 战略传播智能工作台

SCI Studio 将企业管理、品牌营销、公关与危机应对经验转化为可持续验证的 AI 专业决策支持：先诊断真实业务根因，严格区分已确认事实、未核实假设与审批边界，把业务补救与分阶段执行方案结合，并输出可直接使用的对内、对外沟通材料。产品提供连接用户自有模型 API 的本地桌面应用，以及适配兼容宿主的通用 Agent Skill。

**公开 Alpha 预发布，可供个人及企业内部评估，不是稳定版或已获企业级验证的商业产品。** 对外使用文字前，请务必核对事实、日期、进度与承诺。

仓库保持为 **`ninghan-notbot/ai-pr-advisor`**。Skill 标识、应用数据标识及冻结附件名称继续保留 `ai-pr-advisor`，以兼容已有安装。

## 下载最新预发布（Alpha16）

| 下载入口 | 版本与实际验证范围 |
|---|---|
| [Mac · Apple 芯片](https://github.com/ninghan-notbot/ai-pr-advisor/releases/download/desktop-v0.8.0-alpha.16/ai-pr-advisor-desktop-0.8.0-alpha.16-mac-arm64.zip) | 桌面 **0.8.0-alpha.16**（ad-hoc 签名，尚无 Apple 公证）。已在 Apple 芯片 Mac 完成 `127/127` 自动化测试、真实 OpenAI（`gpt-6.3-astra` / `gpt-6-luna` / `gpt-4.1`）与真实 DeepSeek（`deepseek-v4-pro`）实盘调用、PDF/DOCX/图片视觉、原生联网搜索与引用及从 Alpha15 升级保留全部项目/回执/加密 Key 验收。**第三方 Mac 浏览器下载 quarantine Gatekeeper 首次放行待验**；无 Intel Mac 包。 |
| [Windows · x64 便携 EXE](https://github.com/ninghan-notbot/ai-pr-advisor/releases/download/desktop-v0.8.0-alpha.16/ai-pr-advisor-desktop-0.8.0-alpha.16-win-x64.exe) · [ZIP](https://github.com/ninghan-notbot/ai-pr-advisor/releases/download/desktop-v0.8.0-alpha.16/ai-pr-advisor-desktop-0.8.0-alpha.16-win-x64.zip) | 桌面 **0.8.0-alpha.16**；包内逻辑与专业内容与 Mac 一致，**本版未在 Windows 实机运行**。 |
| [完整 Agent Skill ZIP（通用）](https://github.com/ninghan-notbot/ai-pr-advisor/releases/download/desktop-v0.8.0-alpha.16/ai-pr-advisor-skill-0.8.0-content.10-generic.zip) · [Codex 版](https://github.com/ninghan-notbot/ai-pr-advisor/releases/download/desktop-v0.8.0-alpha.16/ai-pr-advisor-skill-0.8.0-content.10-codex.zip) · [WorkBuddy 版](https://github.com/ninghan-notbot/ai-pr-advisor/releases/download/desktop-v0.8.0-alpha.16/ai-pr-advisor-skill-0.8.0-content.10-workbuddy-market.zip) | 专业内容 **0.8.0-content.10**，与 Alpha16 内置内容同源；**WorkBuddy 实机导入与调用尚待验证**。 |

[Alpha16 发布说明](https://github.com/ninghan-notbot/ai-pr-advisor/releases/tag/desktop-v0.8.0-alpha.16) · [Alpha16 SHA-256 校验清单](https://github.com/ninghan-notbot/ai-pr-advisor/releases/download/desktop-v0.8.0-alpha.16/SHA256SUMS.txt) · [Mac 安装说明](docs/mac-install.zh-CN.md) · [上一版本 Alpha15](https://github.com/ninghan-notbot/ai-pr-advisor/releases/tag/desktop-v0.8.0-alpha.15) · [Alpha14](https://github.com/ninghan-notbot/ai-pr-advisor/releases/tag/desktop-v0.8.0-alpha.14) · [Alpha13.1](https://github.com/ninghan-notbot/ai-pr-advisor/releases/tag/desktop-v0.7.0-alpha.13.1)

**请使用上述专用附件。** GitHub 自动生成的 “Source code” 压缩包不是桌面应用，包含的是仓库旧版 Skill（`0.6.4-draft.2`）。克隆 `main` 或使用旧安装清单，**都不能安装 `0.8.0-content.10`**。

## SCI Studio 与普通对话 AI 的区别

- **高管级传播决策与成稿可用性（`0.8.0-content.10`）**：严格建立事实与权限台账，按事件紧迫度匹配执行时钟（最多两张无重复核心表），去除当前可直接发送文稿中的 `[待核实]` 脚手架与自曝内部审批的表述，兼顾严谨边界与直接可用性。
- **官方 OpenAI & DeepSeek Responses API + 原生联网搜索**：已在 OpenAI（`gpt-6.3-astra`、`gpt-6-luna`、`gpt-4.1`）与 DeepSeek（`deepseek-v4-pro`）完成实盘打通，支持原生 `web_search`、结构化引用卡片（正文引用）、工具续调与按模型自动门控推理强度。
- **多格式业务材料读取与轻量企业档案**：本机解析文字版 **PDF**（`unpdf` MIT）与 **Word `.docx`**（`mammoth` BSD-2-Clause，含文件头魔数校验与纯图片扫描 PDF 提示）、支持粘贴/拖拽 **PNG/JPEG/WebP** 视觉理解，以及支持按项目单独开关的轻量企业与品牌档案。
- **受控 SCI Benchmark v3（同模型对照、关闭联网、Claude Opus 5.5 独立双盲裁判）**：
  - **`codex-cli`（24 题：16 题回归 + 8 题严格未接触留出集 `N01–N08`）**：
    - 客观硬门禁：**24/24（100%，0 重大违规）**。
    - **`0.8.0-content.10` vs 普通 AI**：盲评胜率 **87.5%（21/24）**（留出集 `N01–N08` **87.5%**）。
    - **`0.8.0-content.10` vs 资深公关专家强化提示词**：**50.0% 净胜 / 41.7% 负 / 8.3% 平（12 胜 10 负 2 平，58.3% 不败）**，首次整体反超强化专家提示词；留出集 `N01–N08` 从 `content.9` 的 12.5% 跃升至 **50.0% 胜 / 62.5% 不败（4 胜 3 负 1 平）**。
  - **真实 OpenAI `gpt-6.3-astra` API（8 题全新严格未接触留出集 `P01–P08`）**：
    - 客观硬门禁：**`content.10` 8/8（100%，0 重大违规）**，优于普通 `gpt-6.3-astra`（6/8）、强化专家提示词（5/8）与 `content.9`（6/8）。
    - **`0.8.0-content.10` vs 普通 `gpt-6.3-astra`**：**100% 全胜（8/8）**（事实纪律 `4.00 vs 3.00`，决策质量 `4.00 vs 3.38`）。
    - **`0.8.0-content.10` vs 强化专家提示词（同用 `gpt-6.3-astra`）**：**75.0% 胜率（6/8，0 vs 1 盲评硬违规）**，在事实纪律、决策质量与文稿可用性上全面领先。
  - *局限说明*：以上数据仅代表 32 个合成／历史案例在两组受控模型配置下的结果，不宣称在所有模型或真实企业生产环境中全面胜出。

## 开始使用

**桌面版：** 下载对应附件，解压 Mac ZIP 或打开 Windows 便携 EXE，进入“**模型与设置**”。在按字母排序的 13 家云端预设（含 OpenAI、DeepSeek 等）或自定义兼容接口中选择服务商，填写 API Key 与模型并确认用量上限即可开始咨询。

**Mac Alpha16 采用 ad-hoc 签名，尚无 Developer ID 签名或 Apple 公证。** 浏览器下载后首次若提示 Apple 无法验证，请点击“完成”，到“**系统设置 → 隐私与安全 → 仍要打开**”，并用有效的 **Mac 登录密码**完成系统认证。**从 Alpha13.1/14/15 升级提示：** 升级后首次调用加密保存的 API Key 时，macOS 钥匙串会弹出一次授权提示（`"SCI Studio" 想要访问 "AI PR Advisor Safe Storage"`），输入系统密码并点击一次“**始终允许**”即可解锁沿用原 Key。详见[安装说明](docs/mac-install.zh-CN.md)。

**Skill：** 下载上方完整的 **`0.8.0-content.10` ZIP**，通过宿主正式支持的自定义 Skill 入口导入，保留 `SKILL.md` 及全部参考文件。WorkBuddy 实机导入尚待验证。

## 版本、数据与限制

- Mac／Windows 桌面：**0.8.0-alpha.16**；内置专业内容与 Skill：**0.8.0-content.10**。
- **Code／`main` 仍保留 Skill `0.6.4-draft.2`** 作为历史材料，不是新版 Skill 安装入口。
- 桌面私有源码与私有研究案例库均不公开。
- **待实机验证范围**：第三方 Mac 浏览器下载 quarantine Gatekeeper 首次放行、Windows x64 原生实机运行、WorkBuddy 宿主实机导入，以及 OpenAI 与 DeepSeek 之外其他云端服务商预设实盘调用。
- **数据与可选反馈：** 桌面项目与材料在本机以**未加密 JSON** 保存（支持自动与手动备份）。咨询时会将相关项目记录、附件内容、近期对话与专业指南发送给你选择的模型服务商；API Key 使用系统加密（`safeStorage`）或仅本次会话保存。**可选反馈与活跃度统计默认严格关闭**（关闭态零网络请求）；仅在用户主动开启后按级别发送脱敏信息，并支持一键退出与远端清除。
- **对外文稿须人工复核：** 界面本地规则提示仅做本地静态措辞检查，**不代表外部事实、日期或链接已经核实**。

## 许可与署名

- **Skill 与原创专业总结：** [MIT 许可证](LICENSE)，各 `0.8.0-content.10` ZIP 内均包含完整许可证。
- **桌面二进制：** [桌面 Alpha 评估许可](https://github.com/ninghan-notbot/ai-pr-advisor/releases/download/desktop-v0.8.0-alpha.16/DESKTOP_LICENSE.txt)，允许个人或内部评估使用官方未修改安装包，不代表桌面源码公开或开源。
- 第三方运行时依赖（`unpdf`、`mammoth` 及全部传递依赖）保留各自开源许可，完整声明随包附带于 `THIRD_PARTY_NOTICES.md`。[项目标识说明](TRADEMARKS.md)保留正常署名，不暗示官方背书。不分发私有研究库或咨询原文。
