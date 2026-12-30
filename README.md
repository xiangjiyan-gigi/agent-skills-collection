# AI Agent Skills 精选收藏

为 xylis（森上 HRBP，常用 PPT / 数据分析 / 评分系统 / 短视频提示词 / 消息管理）精选的 GitHub Agent Skills（SKILL.md 类）仓库清单。核查日期：2026-12-30。Star 数与更新时间为核查时点数据，会变化。

## 安全原则（安装前必读）

1. **先只读、后安装**：任何技能先完整读一遍 `SKILL.md` 及其附带脚本，再决定是否装进 Muse custom-skills。
2. **纯 Markdown 优先**：只含 `SKILL.md` 指令、无可执行脚本的技能风险最低，可直接安装。
3. **带脚本必审计**：含 `.py/.js/.sh` 的技能，逐个脚本看清它读写什么文件、是否联网、是否要 API Key；不确定的只收藏链接，不安装。
4. **不要填 API Key**：要求填入第三方 API Key、账号密码的技能一律跳过，除非来源是官方且走安全录入流程。
5. **License 看单个技能**：合集仓库的 license 只覆盖清单本身，被链接的每个技能有自己的 license，安装前确认允许复制使用并保留版权声明。
6. **避开破甲/越狱类**：绕过安全限制的技能不收藏、不安装。
7. **小范围试跑**：新技能先在单个任务上试，跑通再扩大使用；一次只装少数几个。

## 精选清单（12 个）

| # | 仓库 | Star | 最近更新 | 用途（与你的工作相关性） | 安全评级 | 建议 |
|---|------|------|----------|--------------------------|----------|------|
| 1 | [anthropics/skills](https://github.com/anthropics/skills) | 213,527 | 2026-12-30 | Anthropic 官方技能库，含 docx/pdf/pptx/xlsx 文档技能、skill-creator、internal-comms。**与述职 PPT、Excel 数据处理直接相关** | A（官方；各技能文件夹内 Apache-2.0；文档技能带辅助脚本） | **优先挑装**：pptx/xlsx/docx/pdf、skill-creator，脚本审计后装 |
| 2 | [openai/skills](https://github.com/openai/skills) | 30,897 | 2026-12-30 | OpenAI 官方 Codex 技能目录，含 pdf 等技能 | A-（官方；根目录无 LICENSE，逐技能确认） | 收藏，挑装前确认单个技能 license 与脚本 |
| 3 | [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | 82,472 | 2026-12-30 | 社区合集：document-skills、content-research-writer、file-organizer、invoice-organizer、meeting-insights-analyzer、internal-comms 等，办公场景丰富 | B（根目录无 LICENSE；含 composio 连接类技能需 API Key，跳过那部分） | 只收藏链接，单个技能审计+确认 license 后再装 |
| 4 | [VoltAgent/claude-code-skills](https://github.com/VoltAgent/claude-code-skills) | 38,712 | 2026-12-30 | 1000+ 技能索引（官方团队+社区），按组织/主题分组，找技能的入口 | A（MIT；纯清单无可执行代码；但其声明「curated, not audited」） | 收藏作索引，不直接安装其中技能 |
| 5 | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | 36,523 | 2026-12-30 | Vercel 官方技能集，偏前端/网页开发，对评分系统网页与 Space 开发有参考价值 | A-（官方；含 package.json 与 scripts） | 收藏，开发类技能按需挑装并审计脚本 |
| 6 | [ConardLi/garden-skills](https://github.com/ConardLi/garden-skills) | 17,271 | 2026-12-30 | 中文作者精品集：网页设计、16:9 视频演示文稿、GPT Image 2 提示词、本地知识库检索、图文排版。**与短视频提示词、PPT 审美相关** | B+（MIT；含脚本；生图/配音类技能需自备 API Key，跳过需 Key 的） | 挑装纯提示词/检索类，审计脚本后装 |
| 7 | [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) | 31,761 | 2026-12-30 | 410+ 技能大合集：工程、营销、产品、合规、研究、商业运营、财务、日常效率。**含 HR/运营/研究类可借鉴** | B（有 LICENSE 与 SECURITY.md；体量大、含大量脚本与 .mcp.json 配置） | 只收藏，按需单挑并全量审计，禁止整包安装 |
| 8 | [muratcankoylan/Agent-Skills-for-Context-Engineering](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering) | 18,594 | 2026-12-29 | 上下文工程、多智能体架构技能集，提升长任务/多子任务的上下文管理 | B+（有 LICENSE；含 replay.py 等脚本） | 收藏，纯 SKILL.md 的方法论技能可挑装 |
| 9 | [bergside/awesome-design-skills](https://github.com/bergside/awesome-design-skills) | 4,228 | 2026-12-29 | 67 个 DESIGN.md/SKILL.md 设计技能，**对 PPT 版式与 Space 界面审美有参考** | A-（有 LICENSE；以 Markdown 设计规范为主） | 可挑装纯 Markdown 设计技能 |
| 10 | [chuspeeism/dashi-ppt-skill](https://github.com/chuspeeism/dashi-ppt-skill) | 12,141 | 2026-12-29 | 生成浏览器可编辑演示文稿，多视觉主题，可导出 HTML/PDF/PPTX。**与 PPT 工作高度相关** | B（有 LICENSE；JavaScript 实现含可执行代码与 npm 包） | 先收藏，在沙盒试跑验证可编辑性与数据准确性后再决定 |
| 11 | [tronghieu/agent-skills](https://github.com/tronghieu/agent-skills) | 146 | 2026-12-28 | 知识工作方法论技能：战略、调研、批判性思维、数据分析、文档、幻灯片，有中文 README | B+（有 LICENSE；star 较少但方向贴合，含 skills 目录） | 候选挑装，逐个读完 SKILL.md 后装 |
| 12 | [heilcheng/awesome-agent-skills](https://github.com/heilcheng/awesome-agent-skills) | 6,544 | 2026-12-29 | Agent Skills 教程、指南与目录合集，有简体中文 README，适合系统学习技能生态 | A-（有 LICENSE；含 website/scripts，清单本身只读使用） | 收藏作学习索引 |

## 哪些可以直接安装到 Muse custom-skills

满足「纯 SKILL.md、无危险脚本、license 允许」才可直接装，候选（安装前仍须逐个读全文）：

- **anthropics/skills** 中的方法论类技能（如 skill-creator、internal-comms 等纯指令技能）；pptx/xlsx/docx/pdf 带辅助脚本，审计脚本后装。
- **bergside/awesome-design-skills** 中纯 Markdown 的设计规范技能。
- **muratcankoylan/Agent-Skills-for-Context-Engineering** 中纯 SKILL.md 的上下文工程方法论技能。
- **tronghieu/agent-skills** 中数据分析/调研/幻灯片方法论技能（逐个确认无脚本或脚本安全）。
- **ConardLi/garden-skills** 中不需 API Key 的提示词/知识检索类技能（审计附带脚本后）。

## 哪些只收藏链接

- 所有 awesome 清单类（VoltAgent、heilcheng、ComposioHQ）：清单本身不是技能，链接指向的技能逐个审计后再装。
- 大合集整包（alirezarezvani 410+ 技能）：禁止整包安装，按需单挑。
- 带可执行代码的工具型技能（dashi-ppt-skill、vercel-labs 开发类）：先沙盒试跑。
- 任何要求填 API Key / 账号密码的技能：跳过。
- license 不明确的单个技能（如 ComposioHQ 根目录无 LICENSE、openai/skills 需逐技能确认）：确认前不复制安装。

## 使用说明

1. 本仓库只是收藏清单，不含任何第三方技能代码；`skills.json` 是结构化版本，供程序读取。
2. 想装某个技能时：打开对应仓库 → 找到技能文件夹 → 完整阅读 `SKILL.md` 与脚本 → 确认 license → 复制到 Muse 的 `~/workspace/custom-skills/<技能名>/` → 小范围试跑。
3. 与现有自建技能（PPT 数据页、评分系统部署、短视频提示词等）功能重叠的，优先用自建版，外部技能只借鉴方法。
4. Star 数和更新时间是 2026-12-30 核查快照，安装前以仓库当前状态为准。
