# My Skills

> **声明**：本仓库收录的技能多数来自第三方公开来源，**非本人原创**；
> 仅作本人学习与个人使用的整理备份，各技能版权归其原作者所有。
> 仓库保持公开仅为便于本人跨设备访问，**不构成对任何第三方的授权**，请勿复制、再分发或用于商业用途。

本机用户级 WorkBuddy skills 的分类整理与备份，共 8 类 52 个技能、971 个文件。
源目录：`~/.workbuddy/skills`（各技能完整文件结构原样保留）。

## 分类总览

| 分类 | 数量 | 说明 |
| --- | ---: | --- |
| [01-简历与求职](01-简历与求职/) | 7 | 简历制作、岗位匹配、投递与面试辅导 |
| [02-短剧与影视](02-短剧与影视/) | 14 | 短剧全流程创作、分镜、提示词、剪辑 |
| [03-游戏UI设计](03-游戏UI设计/) | 8 | 游戏界面设计、组件拆分、切图与规范 |
| [04-游戏开发](04-游戏开发/) | 2 | 多引擎游戏开发知识包与 TapTap Maker 工具链 |
| [05-思维写作与工具](05-思维写作与工具/) | 13 | 头脑风暴、方法论、写作与开发辅助 |
| [06-文档与OCR](06-文档与OCR/) | 3 | PDF 处理、图文与表格提取、扫描件 OCR |
| [07-备考刷题](07-备考刷题/) | 2 | 军队文职公共科目与专业科目刷题陪练 |
| [08-AI视频与工具](08-AI视频与工具/) | 3 | 动作打戏、情绪表演与视觉风格提取 |

## 明细

### 01-简历与求职

| 技能 | 简介 |
| --- | --- |
| `great-resume` | 中文求职经历提升技能：根据目标岗位把真实经历重组为岗位定位、简历要点、项目亮点和 HR 开场白；当用户输入“/great-resume”“我要酥化”或“简历提升”、要求包装或改写经历、项目，或写 HR… |
| `interview` | 中文简历与目标岗位驱动的面试预测、模拟追问和复练技能：提取需要验证的经历 Claim，按面试轮次建立问题与评分契约，通过一次一问、证据反馈和弱项复练检查真实掌握程度；当用户输入“/interview”… |
| `job-apply` | 中文求职申请自动填写技能：使用浏览器读取用户确认的简历资料，逐项填写招聘网站申请表并核对结果；当用户输入“/job-apply”、要求自动填简历或填写求职申请时使用。 |
| `job-match` | 中文岗位匹配分析技能：对照目标 JD 与用户已确认的简历、经历或主张—证据账本，区分已匹配、证据不足和真实缺口，生成可解释的投递建议与后续 skill 交接；当用户输入“/job-match”、要求分… |
| `make-resume` | 中文可编辑简历制作技能：默认基于 ASu 单栏高密度技术简历模板，根据用户经历制作或复刻可编辑 HTML/PDF；用户也可以指定仓库内其他模板、本地 HTML 或参考截图。用户输入“/make-res… |
| `offer` | 中文秋招求职进度管理技能：记录和更新投递、筛选、测评、面试、Offer、拒信及招聘邮件状态，生成可搜索的进度表；也可以比较多个 Offer 的薪资结构、成长空间、团队、稳定性和个人成本，输出加权决策建… |
| `resumeforge` | 帮求职者诊断或改写简历、对齐目标岗位 JD、逐条追溯事实依据并检查无来源数字和职责夸大。用户请求改简历、看岗位匹配、改写经历 bullet 时使用，即使当前缺少简历或 JD 也先索取当前任务所需材料。… |

### 02-短剧与影视

| 技能 | 简介 |
| --- | --- |
| `ai-screenwriter` | 面向 AI 编剧的结构化创作引擎。融合救猫咪（15 节拍/10 类型/logline）、麦基《故事》（故事三角/鸿沟/主控思想/对抗力量）、疯传+粘住（STEPPS/SUCCESs 传播记忆钩子）的编… |
| `jianying-editor` | 面向主流 AI Agents（Claude Code、Codex、Antigravity、Cursor、Trae、OpenCode）的剪映 / CapCut 自动化剪辑 Skill，提供高级 Pyth… |
| `short-drama` | 创建或继续短剧、漫剧项目，处理全局配置、制作形态选型、视觉定调（Lookdev）统筹、跨环节路由、本地创作台（Dashboard）与交付打包。用于立项、改配置、看进度、启动创作台或导出打包；单一环节的… |
| `short-drama-assets` | 从短剧剧本拆解并维护人物、造型、场景、道具、角色声线设定及跨场连戏锁，写入《视觉设定.md》。用于“拆角色/场景/道具”“做视觉设定”“判断沿用或新造型”“更新造型状态与声线”；不写图片或视频提示词，… |
| `short-drama-breakdown` | 拆解对标短剧或漫剧成片，测量集长、镜长、对白密度与留钩节奏，提炼可借鉴手法并与本项目同尺比对；也支持将成片反推为标准剧本与制作文档。用户提供视频/字幕说“拆解/对标这部剧”“把视频反推成剧本”时使用；… |
| `short-drama-develop` | 将短剧/漫剧点子、梗概、已拆解的原著材料或多集完整剧本整理为改编方案、立项简报、导演阐述、核心冲突设定与分集大纲。用户说“开发短剧”“做故事设定/分集规划”“写导演阐述”“从多集剧本补分集大纲”时使用… |
| `short-drama-edit` | 将已生成的短剧镜头与配音剪成成片，编写剪辑单并完成渲染验收。用于“剪成成片/套剪”“加字幕/画面文字”“统一响度”“调整成片剪辑节奏、配乐/字幕混音与渲染导出”或导出精修素材；需补素材或改故事时转回上… |
| `short-drama-image-prompts` | 为角色/场景/道具设定图、视觉定调测试图、状态变化图、局部改图及需单出的首尾帧静图编写可直接复制的静态图片提示词，写入《图片提示词.md》。不负责项目级制作形态选型或 Lookdev 统筹、不拆视觉设… |
| `short-drama-novel-analyze` | 拆解长篇小说、连载网文或多章原著，完成章节索引、改编价值评估、情节提取、爽点与人物演进梳理及分集候选，移交 short-drama-develop 定改编方案。用户说“导入/拆这本小说”“分析原著”“… |
| `short-drama-produce` | 在创作者明确确认后，单条或按批调用已配置接口执行图片、视频、配音或配乐生成并保存产物与运行记录。用于“生成图/视频/配音/音乐”“开始跑图/跑视频”“把定稿提示词送去生成”；不写提示词、不改台词，不把… |
| `short-drama-review` | 独立审查短剧原著拆解、对标拆解、大纲、剧本、视觉设定、提示词、分镜、剪辑单及已生成素材与成片，负责跨场/跨镜连戏核查（轴线、站位、视线、持物、状态与接缝）及出片问题归因。只输出审查问题单、结论与返修要… |
| `short-drama-storyboard` | 把短剧剧本和视觉设定拆成切镜有据、调度清晰并带首尾帧提示词的分镜，或快速草拟单场镜头与首帧提示词。用于拆分镜、设计镜头表、重头戏场面调度、比选分镜拍法、编写首帧或尾帧提示词；不生成媒体，不做独立连戏审… |
| `short-drama-video-prompts` | 把短剧分镜和首帧写成可直接复制的视频提示词，也可独立起草视频动作或成片配乐/主题曲提示词。用于文生/图生视频动作、人物表演、运镜、口型、环境动态、镜头时长与配乐提示词编写；不调生成接口、不写歌词、不改… |
| `short-drama-write` | 编写、修订或格式化可拍摄的短剧与漫剧单集 Markdown 剧本（保留作者原文与口吻）。用户说“写/改一集剧本”“把大纲写成剧本”“优化场景对白”“去 AI 味润色”“续写下一集”或整理现成剧本格式时… |

### 03-游戏UI设计

| 技能 | 简介 |
| --- | --- |
| `game-ui-asset-pipeline` | Packs semantically named transparent game UI PNG files into an atlas, preserves component states and… |
| `game-ui-component-breakdown` | Breaks an approved game UI page or visual style into reusable, individually generated component asse… |
| `game-ui-extension` | Extends a game concept or partial interface into a coherent screen system, player journey, feature f… |
| `game-ui-page-generator` | Designs and generates one complete game UI page at a time using an approved style and screen contrac… |
| `game-ui-product-design` | Writes and maintains game design docs (GDD), product requirements (PRD), and UI interaction logic be… |
| `game-ui-specification` | Creates and maintains production-oriented game UI specifications and shared visual contracts coverin… |
| `game-ui-sprite-sheet-splitter` | Splits a generated game UI sprite sheet or component board into individual transparent PNG elements,… |
| `game-ui-workflow` | Orchestrates an end-to-end game UI workflow from game design (GDD), PRD, and UI interaction logic th… |

### 04-游戏开发

| 技能 | 简介 |
| --- | --- |
| `awesome-gamedev-agent-skills` | 游戏开发总入口与 82 项专项技能库。覆盖 Godot、Unity、Unreal、Roblox、Phaser、PixiJS、three.js、Bevy、Ebitengine、Defold、LÖVE、p… |
| `taptap-maker` | TapTap Maker WorkBuddy 本地游戏开发插件。用于创建或同步 Maker 项目、开发 UrhoX 游戏、 检查项目状态、提交构建、预览运行、生成游戏素材、接入广告、配置测试、查询玩家… |

### 05-思维写作与工具

| 技能 | 简介 |
| --- | --- |
| `agent-dev-mentor` | 中文名「Agent 开发导师」。以项目驱动、先思考再给答案的方式，陪练并教授 Python 基础、LLM API 调用、Prompt 与结构化输出、Tools、状态管理、RAG 与 Agent 工程开… |
| `book-to-skill-pro__skillhub` | 根据上传的书籍自动提取技能、方法论与思维方式并创建新 skill。用于：用户上传一本书（PDF/TXT/EPUB/MOBI/DOCX/MD），希望从中提炼出可复用的方法论、思维模型或语录金句，并生成一… |
| `brainstorming` | You MUST use this before any creative work - creating features, building components, adding function… |
| `coding-assistant__skillhub` | A programming assistant that helps users understand coding concepts, debug problems, and generate si… |
| `contributor` | GitHub 开源贡献辅助技能：围绕目标岗位和技术栈发现合适的开源项目与真实问题，评估维护状态、贡献规则和重复风险，准备最小可验证改动，经用户逐项确认后 fork、push、提交 PR，并跟踪 CI、… |
| `design-language-library` | A skill that bundles 84 global brand DESIGN.md references so AI can generate UI strictly matching a… |
| `douyin-interest-card-cli` | 用 interest-card-cli 新建、拉取、修改、预览和发布抖音兴趣卡，或升级为个人页作品。获取已上线作品的分享码、线上二维码，查询运营数据、播放量、收藏、涨粉或逐日趋势时也使用。即使在工程目… |
| `evidence-recap` | 把 AI 编程对话和项目交付材料复盘为可核验的九段证据链，区分问题、决策、个人动作、交付阶段、效果证据与责任边界。当用户运行 /evidence-recap、$evidence-recap，或明确要求… |
| `github-skill-finder` | 在 GitHub 上搜索、筛选、对比并安装 AI 智能体技能库（Agent Skills / skill / agent 技能 / plugin / MCP）。当用户说「帮我找 GitHub 上有没有… |
| `ponytail` | Lazy senior dev mode: the smallest change that fully solves the task, and a reply a busy human under… |
| `project-guide` | 中文项目导学、源码课程与项目面经技能：基于本地项目仓库、项目描述或技术材料，按需生成源码课程与理解题，或生成 导学-{简称}.md、面经-{简称}.md 及交接摘要；当用户输入“/project-gu… |
| `systems-thinking` | 系统思考方法论（源自德内拉·梅多斯《系统之美》/MIT系统动力学）。用于：当问题反复出现、治标不治本、政策遭遇阻力、局面失控或需要理解复杂系统的底层结构时；用于分析组织、生态、经济、社会等动态系统的行… |
| `tanchengyi-perspective` | 谭成义（自然健美选手/健身内容创作者）的训练思维框架与表达方式。基于约30+条来源（一手+近一手约50-55%）深度调研， 提炼6个核心心智模型（质量>剂量、频率>单次剂量、先开发地基再上负荷等）、1… |

### 06-文档与OCR

| 技能 | 简介 |
| --- | --- |
| `pdf` | Comprehensive PDF manipulation toolkit for extracting text and tables, creating new PDFs, merging/sp… |
| `pdf-image-text-extractor` | 从图片或 PDF 文档中识别并提取文字内容，支持多种图片格式和 PDF 文件，自动判断是否包含文字并保留原始格式输出结构化结果；v2.1 采用零额外依赖方案：扫描版 PDF 自动渲染为图片交由 AI… |
| `scanned-pdf-ocr-pipeline` | 把无文字层的扫描版 PDF OCR 成可检索文本 |

### 07-备考刷题

| 技能 | 简介 |
| --- | --- |
| `hongshi-math2-physics-exam-practice__skillhub` | 军队文职数学2+物理专业科目刷题陪练，按科目、章节、知识点生成练习题，判分并逐题解析，错题记入错题库，帮助考生查漏补缺、科学提分。 |
| `hongshi-military-civilian-exam-practice__skillhub` | 军队文职公共科目刷题陪练，覆盖基本知识与岗位能力两大部分，按用户指定的科目、章节、知识点生成练习题，判分并逐题解析，错题记入错题库，帮助考生查漏补缺、科学提分。 |

### 08-AI视频与工具

| 技能 | 简介 |
| --- | --- |
| `action-fight-prompt` | 动作打戏 AI 视频提示词设计技能。当用户需要设计具备电影级运镜、节奏感、打击感的武打/战斗片段提示词时使用——覆盖双角色对打、女主 vs 怪兽、近身格斗、载具追逐战、群战、一镜到底、巨型生物/机甲大… |
| `emotion-performance-director` | Use when the user wants to design, rewrite, refine, or vary emotional acting prompts for live-action… |
| `extract-visual-style-2` | Extract, reverse-engineer, and codify transferable visual-style systems from images, animation, illu… |

## 未收录项

- `_bm_skillid_migration.json`：技能 ID 迁移配置文件，非技能目录，未纳入。

共收录 52 个技能、971 个文件。
