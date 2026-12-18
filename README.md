<div align="center">

# Hi, I'm Liqi <img align="absmiddle" src="./assets/icons/sparkles.svg" width="26" height="26" alt="">

**简体中文** · [English](./README.en.md)

**無限進步！** 把复杂问题，变成可以验证的下一步。

<img align="absmiddle" src="./assets/icons/map-pin.svg" width="20" height="20" alt=""> Shanghai · <img align="absmiddle" src="./assets/tech/java-badge.svg" width="22" height="22" alt=""> Java · <img align="absmiddle" src="./assets/tech/go-badge.svg" width="22" height="22" alt=""> Go · <img align="absmiddle" src="./assets/tech/python-badge.svg" width="22" height="22" alt=""> Python

<img align="absmiddle" src="./assets/icons/compass.svg" width="20" height="20" alt=""> **[个人网站 →](https://liu-657667.github.io/)** · [开源贡献](https://github.com/pulls?q=is%3Apr+author%3Aliu-657667)

</div>

---

### <img align="absmiddle" src="./assets/icons/compass.svg" width="20" height="20" alt=""> 我在做什么

我关注 Java / Go、模块化应用与云原生，也在把 AI 工作流和浏览器自动化做成实际工具。公开贡献涉及 Kubernetes 模块控制器、Go 命令行体验，以及 Spring AI / MCP 示例与可观测性。

我喜欢从具体问题出发：复现、拆解、做出一个能验证的小版本，再继续改进。

### <img align="absmiddle" src="./assets/icons/rocket.svg" width="20" height="20" alt=""> 我的项目

#### <img align="absmiddle" src="./assets/icons/app-window.svg" width="18" height="18" alt=""> [MacSoul](https://github.com/liu-657667/macsoul)

**一个有点嘴欠的 macOS 开发者伴侣。** 把系统状态、网络线索、本地开发环境和 Codex 配额集中到原生主窗口与菜单栏，再让一个小灵魂用简短反馈表达值得关注的状态。

当前公开预发布：**[v0.1.1-beta.1 · 下载与安装 →](https://github.com/liu-657667/macsoul/releases/tag/v0.1.1-beta.1)** · macOS 13+ · Universal DMG / ZIP

这一版改进了 Codex 连接协议兼容、登录时启动、公网 IP 查询回退和字体布局。主要借助 AI 编程迭代，SwiftUI 仍在学习中。Beta 未提供 Developer ID 签名或 Apple 公证；安装说明与验证范围见发布页。

#### <img align="absmiddle" src="./assets/icons/git-pull-request.svg" width="18" height="18" alt=""> [DSH GitHub PR 看板](https://github.com/liu-657667/dsh-github-pr-report)

**少翻几个 GitHub 标签页，一眼看清自己有哪些 PR 要跟进。** 一个 DeepSeek Harness 的只读插件，按用户名汇总跨仓库公开 PR，把合并冲突、人工评审、CI 待审批和实际测试失败分开显示。读不到的详情会标为待核实，不当成通过。

**[v0.3.2 · 下载与安装 →](https://github.com/liu-657667/dsh-github-pr-report/releases/tag/v0.3.2)** · JavaScript / DeepSeek Harness · MIT。在 DSH 侧边栏查看未读变化、待处理和等待中的 PR。从本机 `gh` 识别账号，或手动输入一次，重开可直接查看上次报告；仍支持 `/github-pr-report <用户名>`。只读公开数据，不调用模型，受 GitHub 匿名 API 限额约束。

**水墨界面预览：[v0.3.3-beta.1 实拍 →](https://liu-657667.github.io/#dsh-github-pr-report)**。新版以「尺素」为题，换上宣纸、淡墨和山水；正式安装包仍为 v0.3.2。

#### <img align="absmiddle" src="./assets/icons/layers.svg" width="18" height="18" alt=""> [Glass Arcana · 琉璃秘典](https://github.com/liu-657667/glass-arcana)

**用彩绘玻璃的视觉语言，做一个中英双语的 RWS 塔罗文化学习工具。** 收录 78 张牌的身份结构及候选牌图，支持双语搜索、单牌和三牌练习，历史留在当前浏览器。用于文化学习与反思，不是预测工具。

**[v0.1.0 · 源码发行 →](https://github.com/liu-657667/glass-arcana/releases/tag/v0.1.0)** · Vue 3 / TypeScript。未部署在线版；基础原典已完成首轮文本核对，牌图仍是候选，完整审校尚未完成。

#### <img align="absmiddle" src="./assets/icons/scan-search.svg" width="18" height="18" alt=""> [modao-prototype-inspector](https://github.com/liu-657667/modao-prototype-inspector)

**从一个墨刀分享链接，到结构化视觉证据。** 一个 Python / Codex skill：扫描页面树，采集页面截图和切换证据，生成会话清单，方便后续查看与分析原型。

当前支持 macOS + Chrome，导航范围为页面树。[查看用法 →](https://github.com/liu-657667/modao-prototype-inspector#readme)

### <img align="absmiddle" src="./assets/icons/git-pull-request.svg" width="20" height="20" alt=""> 开源协作

以下是我的部分开源贡献，点开链接可查看具体改动。

| 项目 | 我参与的改进 |
| :--- | :--- |
| [OpenClaw](https://github.com/openclaw/openclaw) | 修复 Android 聊天输入区的麦克风授权弹窗过早超时；在 Android 16 模拟器验证等待 25 秒后授权仍可开始录音 [#207439](https://github.com/openclaw/openclaw/pull/207439)。<br>修复 HWPX 附件被保存为 `.zip` 的问题，保留原始文件内容及普通 ZIP 的处理方式 [#215484](https://github.com/openclaw/openclaw/pull/215484)。<br>修复 `/think extra high` 思考级别别名解析，并补充回归测试 [#197085](https://github.com/openclaw/openclaw/pull/197085)。<br>让 Agent 工具支持 Workboard 短卡片 ID，并通过索引查找避免扫描整块看板 [#206263](https://github.com/openclaw/openclaw/pull/206263)。<br>修复配置 Ollama `keep_alive` 后丢失自动发现的上下文上限的问题，并保留显式上下文设置的优先级 [#211934](https://github.com/openclaw/openclaw/pull/211934)。 |
| [AgentScope Java](https://github.com/agentscope-ai/agentscope-java) | 修复沙箱关闭后每日记忆无法归档的问题，保留按用户隔离，并补充回归测试 [#4261](https://github.com/agentscope-ai/agentscope-java/pull/4261)。 |
| [紫微斗数 / ziwei-doushu](https://github.com/Renhuai123/ziwei-doushu) | 修复开源 Demo 的重复时间导航与长解读面板滚动，并补充布局回归测试 [#91](https://github.com/Renhuai123/ziwei-doushu/pull/91)。 |
| [SOFAStack / SOFA Serverless](https://github.com/sofastack/sofa-serverless) | Go / Kubernetes 模块控制器：模块部署行为 [#118](https://github.com/sofastack/sofa-serverless/pull/118)、Pod 模块实例统计 [#208](https://github.com/sofastack/sofa-serverless/pull/208)、分组发布幂等处理 [#406](https://github.com/sofastack/sofa-serverless/pull/406)，以及 CI 与测试改进。上游仓库已归档。 |
| [Koupleless / arkctl](https://github.com/koupleless/arkctl) | Go CLI 的错误提示 [#1](https://github.com/koupleless/arkctl/pull/1) 与默认帮助输出 [#6](https://github.com/koupleless/arkctl/pull/6)；另向 [Koupleless](https://github.com/koupleless/koupleless/pull/61) 提交了 CI 修复。 |
| [Spring AI Summary](https://github.com/java-ai-tech/spring-ai-summary) | Java / Spring AI：调用可观测性 [#28](https://github.com/java-ai-tech/spring-ai-summary/pull/28)、Nacos MCP 客户端与服务端示例 [#32](https://github.com/java-ai-tech/spring-ai-summary/pull/32)、评估器—优化器工作流 [#34](https://github.com/java-ai-tech/spring-ai-summary/pull/34)。 |

我也通过复现步骤、日志与源码线索提交问题报告：

- **OpenClaw**：钉钉引用文件消息引发的消息幂等冲突 [#177078](https://github.com/openclaw/openclaw/issues/177078)。
- **DingTalk OpenClaw Connector**：Windows 加载与运行时初始化问题 [#662](https://github.com/DingTalk-Real-AI/dingtalk-openclaw-connector/issues/662)、群聊重复回复 [#669](https://github.com/DingTalk-Real-AI/dingtalk-openclaw-connector/issues/669)。

[全部 PR →](https://github.com/pulls?q=is%3Apr+author%3Aliu-657667) · [问题报告 →](https://github.com/issues?q=is%3Aissue+author%3Aliu-657667)

### <img align="absmiddle" src="./assets/icons/layers.svg" width="20" height="20" alt=""> 技术方向

| 方向 | 公开项目与贡献中的实践 |
| :--- | :--- |
| **Java / Spring** | Spring AI、MCP、调用可观测性与工作流示例 |
| **Go / Kubernetes** | 模块控制器、应用部署与调度、命令行工具 |
| **Python / 自动化** | 浏览器自动化、原型检查与结构化证据采集 |

> 先把问题看清楚，再写一个可以验证的小版本；每次都比上次前进一点点。

---

<div align="center">

**欢迎交流开发工具、AI 工作流与开源项目。**

[个人网站](https://liu-657667.github.io/) · [浏览仓库](https://github.com/liu-657667?tab=repositories) · [English](./README.en.md)

</div>
