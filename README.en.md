<div align="center">

# Hi, I'm Liqi <img align="absmiddle" src="./assets/icons/sparkles.svg" width="26" height="26" alt="">

[简体中文](./README.md) · **English**

**Keep improving.** Turn complex problems into a next step you can verify.

<img align="absmiddle" src="./assets/icons/map-pin.svg" width="20" height="20" alt=""> Shanghai · <img align="absmiddle" src="./assets/tech/java-badge.svg" width="22" height="22" alt=""> Java · <img align="absmiddle" src="./assets/tech/go-badge.svg" width="22" height="22" alt=""> Go · <img align="absmiddle" src="./assets/tech/python-badge.svg" width="22" height="22" alt=""> Python

<img align="absmiddle" src="./assets/icons/compass.svg" width="20" height="20" alt=""> **[Personal website · Ink wash →](https://liu-657667.github.io/)** · [Open source contributions](https://github.com/pulls?q=is%3Apr+author%3Aliu-657667)

</div>

---

### <img align="absmiddle" src="./assets/icons/compass.svg" width="20" height="20" alt=""> What I work on

My interests span Java and Go, modular applications, and cloud native systems. I also build tools around AI workflows and browser automation. My public contributions include Kubernetes module controllers, Go CLI usability, and Spring AI / MCP examples and observability.

I like starting with a concrete problem: reproduce it, break it down, build a small version I can verify, and keep improving.

### <img align="absmiddle" src="./assets/icons/rocket.svg" width="20" height="20" alt=""> My projects

#### <img align="absmiddle" src="./assets/icons/app-window.svg" width="18" height="18" alt=""> [MacSoul](https://github.com/liu-657667/macsoul)

**A macOS developer companion with a bit of attitude.** System status, network insights, local development environments, and Codex quotas in a native main window and menu bar, with a little Soul character offering short reactions to states worth your attention.

Current public prerelease: **[v0.1.1-beta.1 · Download & installation →](https://github.com/liu-657667/macsoul/releases/tag/v0.1.1-beta.1)** · macOS 13+ · Universal DMG / ZIP

This release improves Codex protocol compatibility, launch at login, public IP query fallback, and typography and layout. I develop it mainly with AI coding assistance and am still learning SwiftUI. The Beta has no Developer ID signing or Apple notarization; see the release notes for installation instructions and validation scope.

#### <img align="absmiddle" src="./assets/icons/git-pull-request.svg" width="18" height="18" alt=""> [DSH GitHub PR Report](https://github.com/liu-657667/dsh-github-pr-report)

**See which PRs need your attention without switching tabs.** A read-only DeepSeek Harness dashboard for public PRs across repositories. It distinguishes merge conflicts, reviews, CI awaiting maintainer approval, and actual test failures. Details it cannot verify are marked as unknown.

**[v0.3.4 · Download and install →](https://github.com/liu-657667/dsh-github-pr-report/releases/tag/v0.3.4)** · JavaScript / DeepSeek Harness · MIT. Use the DSH sidebar inbox to see unread changes, action items, and waiting checks. Pick up your account from local `gh` or enter a username once. Reopen to see the last report. The `/github-pr-report <username>` command still works. Partial refreshes preserve unread changes, show independent verification times, and respect cooldown deadlines. Public data only; no model is used, and GitHub’s unauthenticated API rate limits apply.

**[Chisu · Ink-wash project page →](https://liu-657667.github.io/dsh-github-pr-report/)** See the ink-wash dashboard and installation guide.

#### <img align="absmiddle" src="./assets/icons/layers.svg" width="18" height="18" alt=""> [Glass Arcana · 琉璃秘典](https://github.com/liu-657667/glass-arcana)

**Explore RWS tarot as a cultural learning and reflection tool through stained-glass-inspired visuals.** The bilingual prototype covers 78 cards with candidate art, Chinese and English search, single-card and three-card exercises, and history stored in the browser. It is not a prediction tool.

**[v0.1.0 · Source release →](https://github.com/liu-657667/glass-arcana/releases/tag/v0.1.0)** · Vue 3 / TypeScript. Not deployed online. The core text has had a first review; the artwork is provisional and full review is ongoing.

#### <img align="absmiddle" src="./assets/icons/scan-search.svg" width="18" height="18" alt=""> [modao-prototype-inspector](https://github.com/liu-657667/modao-prototype-inspector)

**From a Modao share link to structured visual evidence.** A Python / Codex skill that scans the page tree, captures screenshots and page-switch evidence, and produces a session manifest for reviewing and analyzing prototypes.

Currently supports macOS + Chrome, with navigation through the page tree. [Usage →](https://github.com/liu-657667/modao-prototype-inspector#readme)

### <img align="absmiddle" src="./assets/icons/git-pull-request.svg" width="20" height="20" alt=""> Open source collaboration

A selection of my open-source contributions. Each link shows what changed.

| Project | My contributions |
| :--- | :--- |
| [OpenClaw](https://github.com/openclaw/openclaw) | Fixed the Android chat composer’s microphone permission prompt timing out too early, and verified on an Android 16 emulator that granting permission after 25 seconds still starts recording [#207439](https://github.com/openclaw/openclaw/pull/207439).<br>Fixed HWPX attachments being saved as `.zip`, preserving file contents and ordinary ZIP handling [#215484](https://github.com/openclaw/openclaw/pull/215484).<br>Fixed parsing of the documented `/think extra high` thinking-level alias and added regression tests [#197085](https://github.com/openclaw/openclaw/pull/197085).<br>Enabled short Workboard card IDs in agent tools, using an indexed lookup instead of scanning the full board [#206263](https://github.com/openclaw/openclaw/pull/206263).<br>Fixed OpenClaw’s Ollama integration so setting `keep_alive` preserves the discovered context limit and respects explicit context overrides [#211934](https://github.com/openclaw/openclaw/pull/211934). |
| [AgentScope Java](https://github.com/agentscope-ai/agentscope-java) | Fixed daily memory archival after sandbox shutdown while preserving per-user isolation, with regression tests [#4261](https://github.com/agentscope-ai/agentscope-java/pull/4261). |
| [Ziwei Doushu / ziwei-doushu](https://github.com/Renhuai123/ziwei-doushu) | Fixed duplicate time navigation and scrolling for long readings in the open-source demo, with layout regression tests [#91](https://github.com/Renhuai123/ziwei-doushu/pull/91). |
| [SOFAStack / SOFA Serverless](https://github.com/sofastack/sofa-serverless) | Go / Kubernetes module controllers: module deployment behavior [#118](https://github.com/sofastack/sofa-serverless/pull/118), per-Pod module instance statistics [#208](https://github.com/sofastack/sofa-serverless/pull/208), idempotency in grouped rollouts [#406](https://github.com/sofastack/sofa-serverless/pull/406), and CI and test improvements. The upstream repository is archived. |
| [Koupleless / arkctl](https://github.com/koupleless/arkctl) | Go CLI error messages [#1](https://github.com/koupleless/arkctl/pull/1) and default help output [#6](https://github.com/koupleless/arkctl/pull/6), plus a CI fix in [Koupleless](https://github.com/koupleless/koupleless/pull/61). |
| [Spring AI Summary](https://github.com/java-ai-tech/spring-ai-summary) | Java / Spring AI: invocation observability [#28](https://github.com/java-ai-tech/spring-ai-summary/pull/28), Nacos MCP client and server examples [#32](https://github.com/java-ai-tech/spring-ai-summary/pull/32), and an evaluator–optimizer workflow [#34](https://github.com/java-ai-tech/spring-ai-summary/pull/34). |

I also contribute issue reports with reproduction steps, logs, and source references:

- **OpenClaw**: message idempotency conflicts when quoting file messages on DingTalk [#177078](https://github.com/openclaw/openclaw/issues/177078).
- **DingTalk OpenClaw Connector**: Windows loading and runtime initialization [#662](https://github.com/DingTalk-Real-AI/dingtalk-openclaw-connector/issues/662), and duplicate group replies [#669](https://github.com/DingTalk-Real-AI/dingtalk-openclaw-connector/issues/669).

[All pull requests →](https://github.com/pulls?q=is%3Apr+author%3Aliu-657667) · [Issue reports →](https://github.com/issues?q=is%3Aissue+author%3Aliu-657667)

### <img align="absmiddle" src="./assets/icons/layers.svg" width="20" height="20" alt=""> Technical focus

| Area | Work in my public projects and contributions |
| :--- | :--- |
| **Java / Spring** | Spring AI, MCP, invocation observability, and workflow examples |
| **Go / Kubernetes** | Module controllers, application deployment and scheduling, and CLI tools |
| **Python / Automation** | Browser automation, prototype inspection, and structured evidence capture |

> Understand the problem first, then build a small version you can verify. Make each iteration a little better.

---

<div align="center">

**Happy to connect over developer tools, AI workflows, and open source.**

[Personal website](https://liu-657667.github.io/) · [Repositories](https://github.com/liu-657667?tab=repositories) · [简体中文](./README.md)

</div>
