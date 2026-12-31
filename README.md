# My Skills

本机用户级 WorkBuddy skills 的分类整理与备份，共 5 类 40 个技能。
源目录：`~/.workbuddy/skills`（各技能完整文件结构原样保留）。

## 分类总览

| 分类 | 数量 | 说明 |
| --- | ---: | --- |
| [01-简历与求职](01-简历与求职/) | 6 | 简历制作、岗位匹配、投递与面试辅导 |
| [02-短剧与影视](02-短剧与影视/) | 14 | 短剧全流程创作、分镜、提示词、剪辑 |
| [03-游戏UI设计](03-游戏UI设计/) | 8 | 游戏界面设计、组件拆分、切图与规范 |
| [04-游戏开发](04-游戏开发/) | 2 | 多引擎游戏开发知识包与 TapTap Maker 工具链 |
| [05-思维写作与工具](05-思维写作与工具/) | 10 | 头脑风暴、方法论、写作与开发辅助 |

## 明细

### 01-简历与求职

| 技能 | 简介 |
| --- | --- |
| `great-resume` | 中文求职经历提升技能：根据目标岗位把真实经历重组为岗位定位、简历要点、项目亮点和 HR 开场白；当用户输入“/great-resume”“我要酥化”或“简历提升”、要求包装或改写经… |
| `make-resume` | 中文可编辑简历制作技能：默认基于 ASu 单栏高密度技术简历模板，根据用户经历制作或复刻可编辑 HTML/PDF；用户也可以指定仓库内其他模板、本地 HTML 或参考截图。用户输入… |
| `interview` | 中文简历与目标岗位驱动的面试预测、模拟追问和复练技能：提取需要验证的经历 Claim，按面试轮次建立问题与评分契约，通过一次一问、证据反馈和弱项复练检查真实掌握程度；当用户输入“/… |
| `job-apply` | 中文求职申请自动填写技能：使用浏览器读取用户确认的简历资料，逐项填写招聘网站申请表并核对结果；当用户输入“/job-apply”、要求自动填简历或填写求职申请时使用。 |
| `job-match` | 中文岗位匹配分析技能：对照目标 JD 与用户已确认的简历、经历或主张—证据账本，区分已匹配、证据不足和真实缺口，生成可解释的投递建议与后续 skill 交接；当用户输入“/job-… |
| `offer` | 中文秋招求职进度管理技能：记录和更新投递、筛选、测评、面试、Offer、拒信及招聘邮件状态，生成可搜索的进度表；也可以比较多个 Offer 的薪资结构、成长空间、团队、稳定性和个人… |

### 02-短剧与影视

| 技能 | 简介 |
| --- | --- |
| `short-drama` | 创建或继续短剧、漫剧项目，处理全局配置、制作形态选型、视觉定调（Lookdev）统筹、跨环节路由、本地创作台（Dashboard）与交付打包。用于立项、改配置、看进度、启动创作台或… |
| `short-drama-assets` | 从短剧剧本拆解并维护人物、造型、场景、道具、角色声线设定及跨场连戏锁，写入《视觉设定.md》。用于“拆角色/场景/道具”“做视觉设定”“判断沿用或新造型”“更新造型状态与声线”；不… |
| `short-drama-breakdown` | 拆解对标短剧或漫剧成片，测量集长、镜长、对白密度与留钩节奏，提炼可借鉴手法并与本项目同尺比对；也支持将成片反推为标准剧本与制作文档。用户提供视频/字幕说“拆解/对标这部剧”“把视频… |
| `short-drama-develop` | 将短剧/漫剧点子、梗概、已拆解的原著材料或多集完整剧本整理为改编方案、立项简报、导演阐述、核心冲突设定与分集大纲。用户说“开发短剧”“做故事设定/分集规划”“写导演阐述”“从多集剧… |
| `short-drama-edit` | 将已生成的短剧镜头与配音剪成成片，编写剪辑单并完成渲染验收。用于“剪成成片/套剪”“加字幕/画面文字”“统一响度”“调整成片剪辑节奏、配乐/字幕混音与渲染导出”或导出精修素材；需补… |
| `short-drama-image-prompts` | 为角色/场景/道具设定图、视觉定调测试图、状态变化图、局部改图及需单出的首尾帧静图编写可直接复制的静态图片提示词，写入《图片提示词.md》。不负责项目级制作形态选型或 Lookde… |
| `short-drama-novel-analyze` | 拆解长篇小说、连载网文或多章原著，完成章节索引、改编价值评估、情节提取、爽点与人物演进梳理及分集候选，移交 short-drama-develop 定改编方案。用户说“导入/拆这本… |
| `short-drama-produce` | 在创作者明确确认后，单条或按批调用已配置接口执行图片、视频、配音或配乐生成并保存产物与运行记录。用于“生成图/视频/配音/音乐”“开始跑图/跑视频”“把定稿提示词送去生成”；不写提… |
| `short-drama-review` | 独立审查短剧原著拆解、对标拆解、大纲、剧本、视觉设定、提示词、分镜、剪辑单及已生成素材与成片，负责跨场/跨镜连戏核查（轴线、站位、视线、持物、状态与接缝）及出片问题归因。只输出审查… |
| `short-drama-storyboard` | 把短剧剧本和视觉设定拆成切镜有据、调度清晰并带首尾帧提示词的分镜，或快速草拟单场镜头与首帧提示词。用于拆分镜、设计镜头表、重头戏场面调度、比选分镜拍法、编写首帧或尾帧提示词；不生成… |
| `short-drama-video-prompts` | 把短剧分镜和首帧写成可直接复制的视频提示词，也可独立起草视频动作或成片配乐/主题曲提示词。用于文生/图生视频动作、人物表演、运镜、口型、环境动态、镜头时长与配乐提示词编写；不调生成… |
| `short-drama-write` | 编写、修订或格式化可拍摄的短剧与漫剧单集 Markdown 剧本（保留作者原文与口吻）。用户说“写/改一集剧本”“把大纲写成剧本”“优化场景对白”“去 AI 味润色”“续写下一集”… |
| `ai-screenwriter` | 面向 AI 编剧的结构化创作引擎。融合救猫咪（15 节拍/10 类型/logline）、麦基《故事》（故事三角/鸿沟/主控思想/对抗力量）、疯传+粘住（STEPPS/SUCCESs… |
| `jianying-editor` | 面向主流 AI Agents（Claude Code、Codex、Antigravity、Cursor、Trae、OpenCode）的剪映 / CapCut 自动化剪辑 Skill… |

### 03-游戏UI设计

| 技能 | 简介 |
| --- | --- |
| `game-ui-asset-pipeline` | Packs semantically named transparent game UI PNG files into an atlas, preserves component … |
| `game-ui-component-breakdown` | Breaks an approved game UI page or visual style into reusable, individually generated comp… |
| `game-ui-extension` | Extends a game concept or partial interface into a coherent screen system, player journey,… |
| `game-ui-page-generator` | Designs and generates one complete game UI page at a time using an approved style and scre… |
| `game-ui-product-design` | >- |
| `game-ui-specification` | Creates and maintains production-oriented game UI specifications and shared visual contrac… |
| `game-ui-sprite-sheet-splitter` | Splits a generated game UI sprite sheet or component board into individual transparent PNG… |
| `game-ui-workflow` | Orchestrates an end-to-end game UI workflow from game design (GDD), PRD, and UI interactio… |

### 04-游戏开发

| 技能 | 简介 |
| --- | --- |
| `awesome-gamedev-agent-skills` | 游戏开发总入口与 82 项专项技能库。覆盖 Godot、Unity、Unreal、Roblox、Phaser、PixiJS、three.js、Bevy、Ebitengine、Def… |
| `taptap-maker` | > |

### 05-思维写作与工具

| 技能 | 简介 |
| --- | --- |
| `brainstorming` | You MUST use this before any creative work - creating features, building components, addin… |
| `systems-thinking` | 系统思考方法论（源自德内拉·梅多斯《系统之美》/MIT系统动力学）。用于：当问题反复出现、治标不治本、政策遭遇阻力、局面失控或需要理解复杂系统的底层结构时；用于分析组织、生态、经济… |
| `tanchengyi-perspective` | / |
| `evidence-recap` | 把 AI 编程对话和项目交付材料复盘为可核验的九段证据链，区分问题、决策、个人动作、交付阶段、效果证据与责任边界。当用户运行 /evidence-recap、$evidence-r… |
| `contributor` | GitHub 开源贡献辅助技能：围绕目标岗位和技术栈发现合适的开源项目与真实问题，评估维护状态、贡献规则和重复风险，准备最小可验证改动，经用户逐项确认后 fork、push、提交 … |
| `project-guide` | 中文项目导学、源码课程与项目面经技能：基于本地项目仓库、项目描述或技术材料，按需生成源码课程与理解题，或生成 导学-{简称}.md、面经-{简称}.md 及交接摘要；当用户输入“/… |
| `ponytail` | > |
| `design-language-library` | A skill that bundles 84 global brand DESIGN.md references so AI can generate UI strictly m… |
| `book-to-skill-pro__skillhub` | 根据上传的书籍自动提取技能、方法论与思维方式并创建新 skill。用于：用户上传一本书（PDF/TXT/EPUB/MOBI/DOCX/MD），希望从中提炼出可复用的方法论、思维模型… |
| `coding-assistant__skillhub` |  |

## 未收录项

- `military-wrongbook-feedback`：目录中缺少 SKILL.md，未被系统加载，故未纳入。
- `_bm_skillid_migration.json`：技能 ID 迁移配置文件，非技能目录，未纳入。

共收录 40 个技能、868 个文件。
