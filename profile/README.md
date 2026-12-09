
<p align="center">
  <strong>The open-source home of Model Studio</strong><br>
  Tools, skills, and reference implementations for building with large models.
</p>

<p align="center">
  <a href="https://bailian.console.aliyun.com/cli?source_channel=cli_github&"><img src="https://img.shields.io/badge/ModelStudio-blue?logo=alibabacloud" alt="ModelStudio"></a>
  <a href="https://www.npmjs.com/package/bailian-cli"><img src="https://img.shields.io/npm/v/bailian-cli.svg?logo=npm" alt="npm"></a>
  <a href="https://github.com/modelstudioai/skills"><img src="https://img.shields.io/github/stars/modelstudioai/skills?style=social" alt="Stars"></a>
</p>

<p align="center">
  <a href="https://modelcontextprotocol.io">MCP</a> ·
  <a href="https://github.com/anthropics/claude-code">Claude Code</a> ·
  <a href="https://github.com/QwenLM/qwen-code">Qwen Code</a> ·
  <a href="https://www.cursor.com">Cursor</a> ·
  <a href="https://github.com/cline/cline">Cline</a> ·
  <a href="https://windsurf.com">Windsurf</a> ·
  <a href="https://github.com/browser-use/browser-use">Browser Use</a> ·
  <a href="https://github.com/open-webui/open-webui">Open WebUI</a>
</p>

<img width="1920" height="1080" alt="Model Studio AI — open-source home of Aliyun Model Studio 阿里云百炼开源主页" src="https://github.com/user-attachments/assets/14550956-034f-41d5-985b-b44876f06d5a" />

---

## English

### About

Model Studio AI is the open-source home of [ModelStudio](https://bailian.console.aliyun.com/cli?source_channel=cli_github&). We publish tools, verified skills, and reference implementations that help developers build with large models — from image and video generation to document understanding and multi-model orchestration.


### Quick Start

Install the CLI — pick whichever fits your environment:

```bash
# npm (Node.js 18.17+)
npm install -g bailian-cli
bl skill init

# macOS / Linux — no Node.js required
curl -fsSL https://bailian.aliyun.com/cli/install.sh | bash

# Windows — no Node.js required
irm https://bailian.aliyun.com/cli/install.ps1 | iex
```

Then authenticate — get your key at [bailian.console.aliyun.com/…/api-key](https://bailian.console.aliyun.com/cn-beijing/?source_channel=key_github&tab=app#/api-key):

```bash
bl auth login --api-key YOUR_API_KEY
```

`bl skill init` installs skills for supported clients it detects on your machine. The binary installers above run this step by default. A client that supports MCP does not necessarily support Agent Skills.

```
> Generate a tech-style product showcase image with a clean white background
> Turn this poster into a 5s image-to-video clip with HappyHorse 1.1
> Parse this contract and highlight the payment and termination terms
> Transcribe this meeting recording
```

## Repositories

| Repository | Description |
|:-----------|:------------|
| **[cli](https://github.com/modelstudioai/cli)** | The official Model Studio CLI (`bl`) for calling models and tools from the command line or a supported agent client. |
| **[OpenAgentPack](https://github.com/modelstudioai/OpenAgentPack)** | The open-source IaC control plane for managed AI agents. Manage, review, and migrate agent assets with Git and YAML; preview changes through `validate → plan → apply`, and target multiple managed-agent platforms from one core declaration to reduce platform lock-in. |
| **[skills](https://github.com/modelstudioai/skills)** | An index of 26 curated community entries across 6 categories: skill management, code, design, docs, video, and testing. The `skills` repository also provides first-party extensions; the core `bailian-cli` skill lives in [`modelstudioai/cli`](https://github.com/modelstudioai/cli). Use a client that supports Agent Skills, or a compatible MCP bridge. |
| **[openwork](https://github.com/modelstudioai/openwork)** | Local-first desktop Agent for end-to-end AI workflows — open-source companion app to Model Studio. |
| **[OpenAgentKit](https://github.com/modelstudioai/OpenAgentKit)** | An application development and delivery kit for Alibaba Cloud Model Studio Managed Agents. Self-host the user interface and admin console, or embed reusable chat components in an existing product. |
| **[livetranslatedemo](https://github.com/modelstudioai/livetranslatedemo)** | Real-time multilingual translation demo powered by ModelStudio streaming APIs. |
| **[modelstudioai.github.io](https://github.com/modelstudioai/modelstudioai.github.io)** | Source of the official site [modelstudioai.github.io](https://modelstudioai.github.io) — community Showcase, getting-started guides, role-based playbook, and FAQ. |

> See all repositories → [github.com/orgs/modelstudioai/repositories](https://github.com/orgs/modelstudioai/repositories). See each repository for its license; community skills retain their upstream licenses.

## Docs & Community

- **Docs / Playbook / Guides** → [modelstudioai.github.io](https://modelstudioai.github.io) — getting-started guides, a role-based playbook, and FAQ.
- **Community Showcase** → [modelstudioai.github.io/showcase/](https://modelstudioai.github.io/showcase/) — projects built by community developers using Model Studio models, APIs, or open-source tools, from short films to multimodal agent workflows.
- **Join the Bailian Open-Source Developer Program** → [bailian.console.aliyun.com/opensource](https://bailian.console.aliyun.com/opensource) — eligibility and benefits depend on your certification tier and the rules for each activity.

## Capabilities

| Capability | Example | Use Cases |
|:-----------|:--------|:----------|
| Image Generation | "Generate a tech-style banner" | E-commerce, marketing |
| Image Editing | "Design product mockups from this IP character" | Product design |
| Video Generation | "Turn this image into a 5s product demo with HappyHorse 1.1" | Short-form video, ads |
| Speech (TTS / ASR) | "Read this article in a natural voice" / "Transcribe this meeting recording" | Podcasts, accessibility, meeting notes |
| Live Translation | Use the [live translation demo](https://github.com/modelstudioai/livetranslatedemo) to translate speech from your microphone in real time. | Cross-border streaming, conferences, education |
| Document Parsing | "Extract payment terms from this contract" | Contract review |
| Code Generation | "Write a Python script to batch-process Excel" | Automation |
| Data Analysis | "Analyze this sales data and identify growth drivers" | Business analytics |

## 中文

### 关于

Model Studio AI 是[阿里云百炼](https://bailian.console.aliyun.com/cli?source_channel=cli_github&)的开源主页。我们发布工具、经验证的 Skills 和参考实现，帮助开发者基于大模型构建应用——从图像和视频生成，到文档理解和多模型调度。


### 快速开始

选一种适合你环境的安装方式：

```bash
# npm 安装（需要 Node.js 18.17+）
npm install -g bailian-cli
bl skill init

# macOS / Linux 一键脚本（无需 Node.js）
curl -fsSL https://bailian.aliyun.com/cli/install.sh | bash

# Windows 一键脚本（无需 Node.js）
irm https://bailian.aliyun.com/cli/install.ps1 | iex
```

配置 API Key（前往 [bailian.console.aliyun.com/…/api-key](https://bailian.console.aliyun.com/cn-beijing/?source_channel=key_github&tab=app#/api-key) 获取）：

```bash
bl auth login --api-key YOUR_API_KEY
```

`bl skill init` 会为本机检测到的受支持客户端安装 Skills。上述二进制安装脚本默认执行这一步。客户端支持 MCP，并不代表它能直接加载 Agent Skills。

```
> 生成一张科技风的产品展示图，纯白背景
> 用 HappyHorse 1.1 把这张海报变成 5 秒图生视频
> 解析这份合同，标出付款条款和终止条款
> 把这段会议录音转成文字
```

### 核心项目

| 仓库 | 简介 |
|:-----|:-----|
| **[cli](https://github.com/modelstudioai/cli)** | 阿里云百炼官方命令行工具（`bl`），可从终端或受支持的 Agent 客户端调用模型和工具。 |
| **[OpenAgentPack](https://github.com/modelstudioai/OpenAgentPack)** | 面向托管 AI Agent 的开源 IaC 控制平面。用 Git 和 YAML 管理、审查并迁移 Agent 资产，通过 `validate → plan → apply` 预览和执行变更，以一份核心声明对接多个托管 Agent 平台，降低平台绑定。 |
| **[skills](https://github.com/modelstudioai/skills)** | 收录 26 个社区精选条目，覆盖技能管理、代码开发、设计创意、文档、视频、测试 6 类场景。`skills` 仓库另提供官方扩展；核心 `bailian-cli` Skill 由 [`modelstudioai/cli`](https://github.com/modelstudioai/cli) 提供。可在支持 Agent Skills 的客户端中使用，也可通过兼容的 MCP 桥接工具接入。 |
| **[openwork](https://github.com/modelstudioai/openwork)** | 本地优先的桌面 Agent，端到端跑通 AI 工作流的开源桌面应用。 |
| **[OpenAgentKit](https://github.com/modelstudioai/OpenAgentKit)** | 面向阿里云百炼 Managed Agent 的应用开发与交付套件。可自托管体验页和管理端，也可将对话组件嵌入已有产品。 |
| **[livetranslatedemo](https://github.com/modelstudioai/livetranslatedemo)** | 基于阿里云百炼流式 API 的实时多语言翻译 Demo。 |
| **[modelstudioai.github.io](https://github.com/modelstudioai/modelstudioai.github.io)** | 官网 [modelstudioai.github.io](https://modelstudioai.github.io) 源码——社区案例 Showcase、上手教程、岗位能力样板和 FAQ。 |

> 查看全部仓库 → [github.com/orgs/modelstudioai/repositories](https://github.com/orgs/modelstudioai/repositories)。各项目的许可协议请见对应仓库；社区 Skills 沿用各自的上游许可。


### 能力矩阵

| 能力 | 示例指令 | 典型场景 |
|:-----|:---------|:---------|
| 图像生成 | 「生成一张科技风的产品展示 Banner」 | 电商、营销 |
| 图像编辑 | 「基于这个 IP 形象设计产品样机」 | 产品设计 |
| 视频生成 | 「用 HappyHorse 1.1 把这张图做成 5 秒产品短片」 | 短视频、广告 |
| 语音（TTS / ASR）| 「用自然语气把这篇文章读出来」/「把这段会议录音转成文字」 | 播客、无障碍、会议纪要 |
| 实时翻译 | 使用[实时翻译 Demo](https://github.com/modelstudioai/livetranslatedemo)，实时翻译麦克风采集的语音。 | 跨境直播、会议、教学 |
| 文档解析 | 「解析这份合同，标出付款条款和终止条款」 | 合同审阅 |
| 代码生成 | 「写一个批量处理 Excel 的 Python 脚本」 | 自动化 |
| 数据分析 | 「分析这份销售数据，指出增长驱动因素」 | 商业分析 |


### 文档与社区

- **文档 / Playbook / 教程** → [modelstudioai.github.io](https://modelstudioai.github.io)——上手教程、岗位能力样板和 FAQ。
- **社区案例 Showcase** → [modelstudioai.github.io/showcase/](https://modelstudioai.github.io/showcase/)——社区开发者使用阿里云百炼模型、API 或开源工具完成的实践，涵盖影视短片、多模态 Agent 工作流等。
- **加入阿里云百炼开源开发者计划** → [bailian.console.aliyun.com/opensource](https://bailian.console.aliyun.com/opensource)——参与资格和权益以认证等级及各活动规则为准。


### 生态合作

欢迎加入钉钉群交流：

<p align="center">
<img width="200" height="200" alt="钉钉群二维码" src="https://github.com/user-attachments/assets/57a43cb4-c9cb-4591-8cec-959cd6e2cd09" />
</p>

### 社区

We welcome contributions from developers worldwide.
- **Report issues** — Open an issue in the relevant repository
- **Submit PRs** — Follow the contributing guidelines in each repo

---

<p align="center">
  <sub>Built with ❤️ by the <a href="https://bailian.console.aliyun.com/cli?source_channel=cli_github&">Model Studio</a> team</sub>
</p>
