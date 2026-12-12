[English](README.md) | [简体中文](README.zh-CN.md)

# SCI Studio · 战略传播智能工作台

SCI Studio 将企业管理、品牌营销、公关与危机应对经验转化为可持续验证的 AI 专业决策支持：先诊断真实业务根因，严格区分已确认事实、未核实假设与审批边界，把业务补救与分阶段执行方案结合，并输出可直接使用的对内、对外沟通材料。产品提供连接用户自有模型 API 的本地桌面应用，以及适配兼容宿主的通用 Agent Skill。

**公开 Alpha 预发布，可供个人及企业内部评估，不是稳定版或已获企业级验证的商业产品。** 对外使用文字前，请务必核对事实、日期、进度与承诺。

仓库保持为 **`ninghan-notbot/ai-pr-advisor`**。Skill 标识、应用数据标识及冻结附件名称继续保留 `ai-pr-advisor`，以兼容已有安装。

## 下载最新预发布（Alpha15）

| 下载入口 | 版本与实际验证范围 |
|---|---|
| [Mac · Apple 芯片](https://github.com/ninghan-notbot/ai-pr-advisor/releases/download/desktop-v0.8.0-alpha.15/ai-pr-advisor-desktop-0.8.0-alpha.15-mac-arm64.zip) | 桌面 **0.8.0-alpha.15**（ad-hoc 签名，尚无 Apple 公证）。已在 Apple 芯片 Mac 完成签名校验、7 类用户角色打包应用探索实测、122/122 自动化测试及从 Alpha14 升级保留历史项目/回执/设置/加密 Key 验收。**本版尚未在浏览器下载隔离属性（quarantine）下重跑 Gatekeeper 首次放行**；其他 Mac 环境待验。没有 Intel Mac 包。 |
| [Windows · x64 便携 EXE](https://github.com/ninghan-notbot/ai-pr-advisor/releases/download/desktop-v0.8.0-alpha.15/ai-pr-advisor-desktop-0.8.0-alpha.15-win-x64.exe) · [ZIP](https://github.com/ninghan-notbot/ai-pr-advisor/releases/download/desktop-v0.8.0-alpha.15/ai-pr-advisor-desktop-0.8.0-alpha.15-win-x64.zip) | 桌面 **0.8.0-alpha.15**；包内逻辑与专业内容与 Mac 一致，**本版未在 Windows 实机运行**。 |
| [完整 Agent Skill ZIP（通用）](https://github.com/ninghan-notbot/ai-pr-advisor/releases/download/desktop-v0.8.0-alpha.15/ai-pr-advisor-skill-0.8.0-content.9-generic.zip) · [Codex 版](https://github.com/ninghan-notbot/ai-pr-advisor/releases/download/desktop-v0.8.0-alpha.15/ai-pr-advisor-skill-0.8.0-content.9-codex.zip) · [WorkBuddy 版](https://github.com/ninghan-notbot/ai-pr-advisor/releases/download/desktop-v0.8.0-alpha.15/ai-pr-advisor-skill-0.8.0-content.9-workbuddy-market.zip) | 专业内容 **0.8.0-content.9**，与 Alpha15 内置内容同源；**WorkBuddy 实机导入与调用尚待验证**。 |

[Alpha15 发布说明](https://github.com/ninghan-notbot/ai-pr-advisor/releases/tag/desktop-v0.8.0-alpha.15) · [Alpha15 SHA-256 校验清单](https://github.com/ninghan-notbot/ai-pr-advisor/releases/download/desktop-v0.8.0-alpha.15/SHA256SUMS.txt) · [Mac 安装说明](docs/mac-install.zh-CN.md) · [上一版本 Alpha14](https://github.com/ninghan-notbot/ai-pr-advisor/releases/tag/desktop-v0.8.0-alpha.14) · [历史版本 Alpha13.1](https://github.com/ninghan-notbot/ai-pr-advisor/releases/tag/desktop-v0.7.0-alpha.13.1)

**请使用上述专用附件。** GitHub 自动生成的 “Source code” 压缩包不是桌面应用，包含的是仓库旧版 Skill（`0.6.4-draft.2`）。克隆 `main` 或使用旧安装清单，**都不能安装 `0.8.0-content.9`**。历史 Alpha14、Alpha13.1 与 Alpha13 附件继续保留（原 Alpha13 Mac 签名不完整，不推荐使用）。

## SCI Studio 与普通对话 AI 的区别

- **结构化传播决策纪律（`0.8.0-content.9`）**：建立事实与权限台账（已确认事实／待核实／已获批准／禁止越界），将业务补救与 0–72 小时分阶段部门分工、因果升级触发矩阵及带启用条件的多方文稿结合。
- **常见业务文档与图片读取**：新增本机 **PDF**（`unpdf`，MIT）与 **Word `.docx`**（`mammoth`，BSD-2-Clause）正文提取（含 `%PDF-`/`PK` 文件头校验、10 MB／4 万字上限及纯图片扫描 PDF 诚实提示），以及剪贴板粘贴/拖拽 **PNG/JPEG/WebP** 图片多模态传输（原有 TXT/Markdown/CSV 继续支持；不支持旧版 `.doc`）。
- **轻量企业与品牌档案**：可在“**模型与设置**”一次维护企业定位、目标受众、沟通口吻与红线，并在“**项目与材料**”按项目单独关闭，仅作为背景资料绝不覆盖具体项目事实与审批。
- **受控 SCI Benchmark v2（24 个企业案例：16 题回归集 + 8 题严格未接触留出集 `N01–N08`，单一固定模型、关闭联网、Claude Opus 5.5 独立匿名盲评）**：
  - **客观硬门禁**：**24/24（100%）**，`0` 重大违规、`0` 警告、`100%` 执行骨架完整度、`0` 内部校对行泄漏。
  - **`0.8.0-content.9` vs 普通 AI**：盲评胜率 **87.5%（21/24）**（16 题回归 **93.8%**，8 题全新留出 **75.0%**），较 `0.8.0-content.8`（81.3%）与 `0.7.0-content.7`（18.8%）持续提升。
  - **`0.8.0-content.9` vs 现役 `0.8.0-content.8`**：盲评胜率 **70.8%（17/24）**（回归 **75.0%**，全新留出 **62.5%**）。
  - **`0.8.0-content.9` vs 资深公关专家强化提示词**：盲评胜率 **29.2%（7/24）**（回归 **37.5%**，全新留出 **12.5%**）；其中 `content.9` 在**事实纪律（3.83 vs 3.75）**与**执行完整性（3.88 vs 3.38）**均已反超强化提示词，仅在**文稿精炼度与阅读清爽度（2.88 vs 3.79）**因执行框架更厚重暂处劣势，已列为下一轮重点优化项。
  - *局限说明*：以上数据仅代表 24 个合成／历史案例在指定模型与裁判条件下的对照结果，不代表在所有模型或真实企业生产环境中全面胜出。

## 开始使用

**桌面版：** 下载对应附件，解压 Mac ZIP 或打开 Windows 便携 EXE，进入“**模型与设置**”。在按字母排序的 13 家云端服务商预设或自定义兼容接口中选择服务商，填写 API Key 与模型并确认用量上限即可开始咨询。支持 `Enter` 发送、`Shift+Enter` 换行（兼容中文输入法）、输入框直接拖拽文档或粘贴截图、一键复制单条消息或文稿及升级前手动备份。

**Mac Alpha15 采用 ad-hoc 签名，尚无 Developer ID 签名或 Apple 公证。** 浏览器下载后首次若提示 Apple 无法验证，请点击“完成”，到“**系统设置 → 隐私与安全 → 仍要打开**”，并用有效的 **Mac 登录密码**完成系统认证。不要关闭 Gatekeeper 或手动移除隔离属性。**从 Alpha13.1/Alpha14 升级提示：** 因 ad-hoc 签名每次重构建会产生新代码哈希，升级后首次调用加密保存的 API Key 时，macOS 钥匙串会弹出一次授权提示（`"SCI Studio" 想要访问 "SCI Studio Safe Storage"`），输入系统密码并点击一次“**始终允许**”即可解锁沿用原 Key。详见[安装说明](docs/mac-install.zh-CN.md)。

**Skill：** 下载上方完整的 **`0.8.0-content.9` ZIP**，通过宿主正式支持的自定义 Skill 入口导入，保留 `SKILL.md` 及全部参考文件。WorkBuddy 实机导入尚待验证。

## 版本、数据与限制

- Mac／Windows 桌面：**0.8.0-alpha.15**；内置专业内容与 Skill：**0.8.0-content.9**。
- **Code／`main` 仍保留 Skill `0.6.4-draft.2`** 作为历史材料，不是新版 Skill 安装入口。
- 桌面私有源码与私有研究案例库均不公开。
- **待实机验证范围**：第三方 Mac 浏览器下载隔离属性 Gatekeeper 首次放行、Windows x64 原生实机运行、WorkBuddy 宿主实机导入、非 DeepSeek 云端服务商实盘连接，以及 ad-hoc 钥匙串解锁后的真实付费 API 联网实测。
- **数据与可选反馈：** 桌面项目与材料在本机以**未加密 JSON** 保存（升级、授权、归档与移除材料前自动备份，且支持手动备份）。咨询时会将相关项目记录、附件内容、近期对话与专业指南发送给你选择的模型服务商；API Key 使用系统加密（`safeStorage`）或仅本次会话保存。**可选反馈与活跃度统计默认严格关闭**（关闭态零网络请求）；仅在用户主动开启后才按级别发送不含原文的统计／本地摩擦信号或经用户预览确认的脱敏反馈，并支持一键退出与远端清除。
- **对外文稿须人工复核：** 界面中的本地提示（`未检出本地规则风险 · 外部事实仍需自核`）仅做本地静态措辞检查，**不代表外部事实、日期或链接已经核实**。

## 许可与署名

- **Skill 与原创专业总结：** [MIT 许可证](LICENSE)，各 `0.8.0-content.9` ZIP 内均包含完整许可证。
- **桌面二进制：** [桌面 Alpha 评估许可](https://github.com/ninghan-notbot/ai-pr-advisor/releases/download/desktop-v0.8.0-alpha.15/DESKTOP_LICENSE.txt)，允许个人或内部评估使用官方未修改安装包，不代表桌面源码公开或开源。
- 第三方运行时依赖（`unpdf`、`mammoth` 及其全部传递依赖）保留各自开源许可，完整声明已随包附带于 `THIRD_PARTY_NOTICES.md`。[项目标识说明](TRADEMARKS.md)保留正常署名，不暗示官方背书。不分发私有研究库或咨询原文。
