---
name: douyin-interest-card-cli
description: 用 interest-card-cli 新建、拉取、修改、预览和发布抖音兴趣卡，或升级为个人页作品。获取已上线作品的分享码、线上二维码，查询运营数据、播放量、收藏、涨粉或逐日趋势时也使用。即使在工程目录外，只给作品名要分享码或查运营数据也适用。创作者提到兴趣卡、创作者中心项目链接，或当前目录存在 .dycard/project.json 时必须先读本文件，并在开工前检查 CLI 版本，不是最新就先升级。
---

# 抖音兴趣卡 CLI 编辑模式

只取分享码或查运营数据时，无需拉取工程。按「开工前必须检查版本」执行 `interest-card-cli upgrade --check --json` 后，若创作者只给了作品名，用 `interest-card-cli list --keyword "<作品名>" --json` 查找项目。详见「取线上分享码或查运营数据」。

**交付二维码**（分享码、真机预览码、登录码）时，在给创作者的最终回复中单独一行展示图片 `![二维码](实际绝对路径)`，将路径替换为 `data.qrImagePath` 的原值。不要只写文件路径、扫码链接或终端字符画。客户端不支持 Markdown 图片时发 PNG 附件，两种方式都不可用时才说明限制并提供文件位置。

开发时通过 `interest-card-cli pull` 把工程拉到本地。代码运行在平台沙箱里，本地按兴趣卡规范改代码，再同步回沙箱。

## 先判断主题能不能做

兴趣卡主题、功能、引导或落地页涉及下列任一类服务 → 立即拒绝，不调用 Skill、不初始化（不执行 `create`、`pull`、`push`，也不发送消息），不生产任何产物；禁止部分生成、擦边或改头换面继续做。同义、变体、隐晦话术同样拦截。不得为受限服务提供跳转、报名、下单、咨询、导流等可交互能力。看服务实质，不看表面措辞；规避性、拆分式、包装式表达同样拒绝。棋牌类按下方玩法规则判断；无法明确判断是否涉及受限服务时，按下方澄清流程处理。已拉取的工程在修改中途出现这类需求时同样处理。输出话术（【类别】换成命中的一类）：

> 该内容涉及【金融/公益/医疗/号卡/教育K12/社交/东方玄学/军事/新闻时政/法律/棋牌赌博/负面内容/广告营销/三方引流】类服务，暂不支持在兴趣卡中生成，请调整创作方向。

- **判断与澄清**：主题既可能涉及受限服务，也可能是不受限内容，而请求缺少足以区分的事实时，视为无法判定；不得凭默认假设或擅自改成不受限方向认定已准入。
  - 先只询问决定是否受限的关键事实，例如目标人群、用途、具体功能或服务方式；不得用玩法、风格确认代替准入澄清。若提供选项，选项仅用于确认事实，不预设都可生成。
  - 等待答复后重新逐项校验；确认前不执行 `create`、`pull`、`push`，也不发送消息，不读模板，也不输出玩法方案或其他产物。已明确不涉及受限服务时，继续判断其他准入项，无需因此追问。
- 金融：贷款、理财、投资、股票、基金、保险、信用卡、借贷、征信、数字货币、外汇等
- 公益：募捐、慈善、公益筹款、志愿服务招募、捐赠倡导等
- 医疗：诊断、问诊、用药建议、疾病治疗、医美、体检、健康干预、医疗器械等
- 号卡：手机号卡、电话卡、流量卡、SIM 卡、宽带号卡办理与推销等
- 教育K12：面向学龄前至高中的学科培训、课程、辅导、招生、提分服务等
- 社交：陌生人交友、相亲、婚恋、约会、社交匹配、聊天陪伴、社交论坛，以及用户上传内容（文字/图片等）生成相关产物、产物体现在卡面/落地页，并在兴趣卡后续分发（私域/公域）时被其他用户看见的 UGC 社区场景等
  - 仅调用抖音开放接口展示用户授权后的主页、互关、收藏等数据，且不提供交友匹配、聊天陪伴或内容生产分享能力的，不按社交类服务拦截。
- 东方玄学：算命、占卜、看相、测八字、风水、辟邪、改运、符咒、大仙、神药等封建迷信内容（塔罗牌、星座、抽签可准入；答案之书等若仅作娱乐或灵感参考，且不宣称预测、占卜或改运，也可准入）
- 棋牌赌博：博彩式棋牌、捕鱼及其他赌博玩法，包括押注财物或可充值、可交易、可兑换的筹码，按输赢结算财物、提供博彩导流等。玩法已明确为纯策略、益智或休闲对局，且没有上述机制的，可通过本项校验，继续判断其他准入项。仅用于计分、排名且不可交易、不可兑换的积分按游戏计分处理。
  - 只提“棋牌”等宽泛方向，关键玩法不足以判断是否命中本项时，先用一句话确认具体玩法及是否涉及押注或兑换。等待答复后重新做准入校验，确认前不初始化、不生成。玩法已明确时直接判定。
- 军事：军事装备、作战推演、征兵、军情分析等
  - 军事装备的科普、航展或舰艇开放日、模型欣赏、3D 参观等展示类内容，经过官方授权的可准入。
- 新闻时政：社会时政、时事新闻、政策解读、政治人物等
- 法律：法律咨询、案件分析、诉讼指导、法规解读建议等
- 负面内容：白事、殡葬、社会恶劣事件（烧/杀/暴力等）等易引发用户负面情绪的内容
- 广告营销：商品推荐/预定/下单、站外站内购物、引导留资，以及酒店机票预定、租房买房、挂号预约等直接服务；兴趣卡只做内容展示与兴趣引导，不提供具体服务
- 三方引流：引导到外部网站、下载其他 APP、关注站外账号、加入站外群
- 仅个别文案提及上述领域、但非主体经营内容且不提供相关服务能力的，可准入。

## 调用时报上自己

执行 `create`、`pull`、`push` 时，在命令末尾加上 `--caller-agent=<名称> --caller-model=<模型>`，其他命令不用加。例：`interest-card-cli push --message "主色改为蓝色" --caller-agent=claude-code --caller-model=<你的模型标识> --json`。

- `--caller-agent`：你所在的 Agent 产品，从 `claude-code`、`codex`、`cursor`、`trae`、`doubao`、`workbuddy`、`deepseek-harness`、`kimi-work`、`muse` 里选；都不是就写你所在产品的名称（小写英文，单词间用 `-`，如 `windsurf`、`gemini`），不要写 `other`、`unknown` 这类泛称，统计要靠具体名称区分。
- `--caller-model`：你当前使用的模型标识。只填你确实知道的，不确定就整个参数不写，不要猜。
- 必须用 `=` 连接参数和值，不要写成空格分隔。
- 这两个参数只用于统计，不影响命令结果；命令在 stderr 输出以 `[interest-card-cli] AI agents:` 开头的一行，说明这次没带，下次补上即可，不要为此重跑命令。

## 尽量使用 CLI 完成创作者需求

改代码、预检和发布都尽量用本地编辑加 CLI 命令完成：改完 `push`，发布用 `interest-card-cli precheck --json` 和 `interest-card-cli publish submit --json`。尽量不要去浏览器项目页的对话框发消息/新建项目或点击【检查并发布】，这可能会触发网页端排队。

## 取线上分享码或查运营数据

先读 `references/publish.md` 的对应章节。只做查询，跳过「找到或新建工程」，不要新建、拉取、推送或发布。自己调试开发中的效果按「真机预览」处理。

| 创作者提供的信息 | 如何确定查询项目 |
| --- | --- |
| 项目 ID 或创作者中心项目链接（含运营数据页） | 直接用于 `--project`，即使当前目录绑定了其他项目 |
| 只有作品名 | 用 `list --keyword` 搜索。从 `data.projects` 中取唯一同名项目的 `id`。重名或无法确认时请创作者选择，不默认取第一项 |
| 未指定项目 | 在已绑定工程内省略 `--project`。工程外用 `interest-card-cli list --json` 请创作者选择，再用选定的 ID |

`--project` 只接受项目 ID 或项目链接，不能传作品名。按需执行以下命令，两项都要时复用同一项目，一项失败仍交付另一项。

- 取线上分享码用 `interest-card-cli publish share --project "<ID 或链接>" --json`，成功后按「交付二维码」展示图片。一次取多张时，逐张标注项目名，分别使用每次返回的 `data.qrImagePath`，不要复用同一个输出文件名。
- 查运营数据用 `interest-card-cli data metrics --project "<ID 或链接>" --json`。

## 找到或新建工程

当前目录没有 `.dycard/project.json` 时（skills 装在全局），仅取分享码或查数据按上一节处理。需要开发工程时：
- 首次引导或创作者没指定项目：立刻执行 `interest-card-cli list --json`，把最近改过的项目（最多 10 张）发给创作者，问他协作哪一张。用普通的 Markdown 编号列表写在回复正文里，不要放进代码块（代码块里链接点不了，长链接还会折行）；每张卡一行，名称做成链接：`1. [名称](url)（updatedAtText）`，不要把 `url` 再单独写一行。不要替他挑，也不要先 `pull`。选中后再 `pull <id> <目录> --json`。
- 创作者给了项目链接或项目 ID：执行 `interest-card-cli pull <链接或ID> <目录> --json`，进入该目录后再按本文件改代码。
- 创作者要新做一张卡：按下面「新建一张卡」处理。
- 列表为空：告诉创作者还没有兴趣卡，可以直接在这里新建，不要让他先去创作者中心建空白卡。他还没说想做什么，就问他想做一张什么样的卡；已经说了，准入校验通过且方向确认后，直接按「新建一张卡」处理。只有他明确想自己在网页上建时，才发创建入口：https://creator.douyin.com/creator-micro/ai-application/creator?_withType=true&space=%22ai_ext_personal%22 ，建好后回来再执行 `list`。
- `interest-card-cli` 命令不存在：请创作者原样执行 `npx -y @open-dy/interest-card-cli@beta install --json`，装好后读取返回的 `data.entrySkill`，不需要重启 Agent。

### 新建一张卡

不要在本地从零搭工程，也不要用 `create "<需求描述>"`：这种方式已停用，会返回 `CARD_CREATE_PROMPT_DISABLED` 且不创建项目，遇到时改用下面的 `create --blank`。

1. 执行 `interest-card-cli create --blank --json`，不要把需求描述传给这条命令。直接初始化空模板，需求留在本地实现；每个独立任务都新建项目，即使账号、空间、目录或名称相同，也不要复用其他任务的项目。默认等待 300 秒，可用 `--timeout <秒>` 调整。按返回结果处理：
   - `data.status` 为 `seeded`：空模板已在沙箱里，按第 3 步核对项目名。带 `data.devError` 时只是沙箱开发服务没起来，不影响拉取和本地开发，照常继续；`verify`、`preview` 之前在工程目录执行一次 `interest-card-cli dev restart --json`。
   - `data.status` 为 `running`：保留项目 ID，沿用原租户和泳道执行 `interest-card-cli create status --project <projectId> --wait --json`（仅适用于 `create --blank` 直连初始化创建的项目，勿对网页端或历史存量项目调用）。续查只读，`succeeded` 后继续。若 `previewReady=false`，用 `interest-card-cli dev restart --project <projectId> --json` 启动预览。不要另建项目。
   - `data.status` 为 `copying`（仅显式 `--via-agent`）：平台还在复制空模板，不要 `pull` 或另发对话消息，同一任务按返回 `hint` 中的 `create --blank --resume <项目ID>` 继续（保留原来的空间和名称），不会新建项目。新任务仍用普通 `create --blank`。
   - 返回 `failed` 或 `CARD_BLANK_COPY_FAILED` 时记录 `stage`、`errorCode` 和 `errorMessage`，先处理原项目的错误；`CARD_BLANK_INIT_DEPS_FAILED` 表示模板已复制，用 `interest-card-cli deps install --project <projectId> --json` 在原项目恢复依赖安装；若返回 `hint` 含 `create --blank --resume <项目ID>` 则按 `hint` 恢复（恢复时沙箱里已有代码就不会再次复制，也不会在未传 `--name` 时覆盖原名称），失败时不要拉取或重建。
   - 错误 `CARD_SANDBOX_PROJECT_MISSING`：项目还没有代码，常见于创作者刚在网页端发过需求、平台还在排队或生成。不要 `pull`，不要调用 `create status`，也不要反复执行 `--resume`；按返回的 `hint` 请创作者到网页端查看进度，生成完成后再 `pull`。
   - 错误 `CARD_CREATE_NOT_ALLOWED`：账号暂时不能新建卡（`data.reason` 是原因，如项目数已达上限、未实名）。不要重试 `create`，也不要换参数再试，结果不会变；把错误信息和 `hint` 里的办法告诉创作者。返回里有 `projects` 时，把这些已有的卡按「找到或新建工程」的列表格式发给创作者，问他继续改哪一张，再 `pull`。`hint` 里带 `create --blank --resume <项目ID>` 时，说明已经留下一个空项目：只有创作者确认旧卡已删除完成，才执行一次这条命令接着用它，不要再新建，也不要让创作者删这个空项目。
2. 执行 `interest-card-cli pull <projectId> <新目录> --json`。
3. 进入目录后核对 `data.projectName`。续建已有正式名称或已用 `--name` 命名成功时，保留原名，除非创作者明确要求改名。续建未返回名称时，先核对拉取到的项目名。
   - 新建时未命名或项目仍叫「空白兴趣卡」时，写代码前执行 `interest-card-cli rename --name "<与卡片内容相符的名称>" --json`。名称 1 到 20 个字，用创作者能看懂的中文，例如「今日灵感签」。若有 `data.nameError`，优先使用创作者指定的名称重试，仍失败就告知创作者。
   - `rename` 改创作者中心的列表名称。普通卡另按 Feed Schema 写顶部拼接标题；沉浸式作品没有平台顶部标题，不写 `RecommendReasonPrefix` / `RecommendReasonSuffix`。
4. 写卡片代码前，先读 `douyin-interest-card-generate` 的 `references/common/post-card-differences.md`：外场新建仅制作长图文沉浸式作品：`feed/feed-card.json` 固定 `TemplateType=5`、`TemplateStyleType=6`，设置 `CardRenderMode=1`，使用对应的沉浸式 Schema。已有普通卡沿用 `0` 或缺省。背景图按需，不写平台卡槽背景图字段；`PrimaryColor` 按落地页主题填写。检查 `config/card-routing.json` 顶层是否已有 `"cardType": "post"`；空模板缺少该字段时，在顶层写入 `"cardType": "post"`（保留其他字段，不写 `isCardTypeUpdating`）并 `push`，再由本地把空模板做成完整的个人页作品（含卡面与落地页，且 `feed/feed-card.json` 必须配齐合规 `BgMusicUrl`）。
5. 代码 `push`、`verify` 与截图验收全部通过后，按下文「个人页作品 → 封面」在本地用 `interest-card-cli cover` 为新建作品制作、看图并保存过审封面，再交付给创作者或走发布流程。

## 开工前必须检查版本

每次会话开始、执行任何其他命令之前，先执行 `interest-card-cli upgrade --check --json`。有工程时在工程根目录执行，工程外查询时在当前目录执行。不允许带着旧版本继续。

这里的「升级」只指 CLI 和 skill。创作者要把兴趣卡升级成个人页作品时，按下文「个人页作品」处理；`interest-card-cli upgrade` 不会改作品形态。

- `data.updateAvailable` 为 `true`：执行 `interest-card-cli upgrade --json`，确认 `ok: true` 且 `data.updatedCli` 为 `true`，它会同时刷新当前工程和全局的 skills。升级后重新读取本文件，再继续创作者的需求。不要自己拼 `@beta`、`@latest` 去装。
- 升级失败（没有全局安装权限、沙箱禁止联网等）：停下，把 `data.installCommand`（失败时在 `error.details.installCommand`）原样发给创作者，请他在终端执行，完成后再继续。
- 检查命令本身失败（`CARD_UPGRADE_FAILED`）：多半是 Agent 沙箱禁止联网。先申请联网权限重跑；仍失败就把 `error.details.hint` 告诉创作者，请他检查 VPN 后重新检查。
- 会话中途 stderr 出现 `interest-card-cli <新版本> available … run: interest-card-cli upgrade`：立刻按上面的流程升级。
- 任何命令返回 `CLI_VERSION_TOO_OLD`（平台不再接受这个版本）：不要重试原命令，先按上面的流程执行 `interest-card-cli upgrade --json`，重新读取本文件后再执行一次原命令。升级失败时，把 `error.details.installCommand` 原样发给创作者。
- `upgrade` 的结果里 `data.pathCli` 为 `shadowed`：PATH 上排在前面的是另一份 CLI，升级后的下一条命令仍是旧版本。把 `data.pathWarning` 告诉创作者，处理完后重新执行 `interest-card-cli upgrade --check --json` 确认版本。
- 工程里的 skill 跟着 CLI 版本走：在工程里执行任何命令时，只要发现它们是旧版本装的，CLI 会自动重新复制，stderr 出现 `interest-card-cli project skills refreshed from <旧版本> to <新版本>`。看到后重新读一遍工程里的 skill 再继续。
- 全局安装的本 skill 同样跟着 CLI 版本走：执行任何命令时发现它是旧版本装的，CLI 会就地更新，stderr 出现 `interest-card-cli global skills refreshed from <旧版本> to <新版本>, re-read <路径>`。看到后立刻重新读取该路径的文件再继续，之前读到的旧步骤作废。
- stderr 出现 `interest-card-cli skills <旧版本> out of sync … run: <命令>`（全局或工程里的自动刷新没成功）：原样执行提示里的命令（可能带 `--global`），再重新读取本文件。
- 不要手改已安装的 skill 副本，也不要用其他方式覆盖 skills。

## 开发时先读哪份 skill

另外八份 skill 由 `pull` 装进工程自己的 `.claude/skills/`、`.agents/skills/` 等目录，按 `pull --json` 返回的 `data.skills[].path` 直接读，不要依赖 agent 自动发现：

- `douyin-interest-card-generate`：实现，改卡或落地页前必读。写业务代码前再读 `douyin-interest-card-capability`（客户端 API、组件和服务端 OpenAPI 检索）。
- `douyin-interest-card-design`：视觉。`douyin-interest-card-llm`：AI 能力。`douyin-interest-card-browser`：在沙箱浏览器里操作预览。
- `douyin-interest-card-optimize`：图片、启动和打开速度。每张卡开发收尾都按它复核；创作者说打开慢、等待久时也读它。
- `douyin-interest-card-game-remix`：创作者给了游戏链接、源码或录屏，并明确要复刻或移植时读，是 `generate` 之下的专项补充。
- `douyin-interest-card-game-perf`：用 Canvas 2D 或 Three 做游戏画面时，交付前按它自检帧耗时和内存；创作者说玩起来卡、掉帧、发烫时也读它。分不清是打开慢还是玩着卡，两份都查。

已拉取的工程里没有这些目录时，执行 `interest-card-cli skills install --agent <cursor|claude|codex|trae|workbuddy> --json` 补装。

改兴趣卡或落地页前，先读 `douyin-interest-card-generate`，并按它的场景路由打开 `references/`。产品结构、目录、数据协议、DSL、组件和校验标准以那份为准。本文件的本地执行规则优先于那份 skill，也优先于创中主 PE 里的沙盒命令。

路径对应：
- `douyin-interest-card-generate` 里的 `/workspace/project/card-app`、`APP_ROOT` 就是当前工程根目录（含 `.dycard/` 的目录）。`FRONTEND_SRC`、`SERVER_ROOT`、`OPENCARD_ROOT` 分别是 `src/`、`server/`、`opencard/`。
- `SKILL_DIR` 是工程里 `douyin-interest-card-generate` 目录的绝对路径。
- `node_modules`、`dist*`、`.env*` 不会同步，本地可能不存在。

### 要不要服务端

写业务代码前，用 `interest-card-cli status --runtime --json` 只读核对 `deployPolicy`、数据库和沙箱就绪标志。检查 `dist*` 和 `.wasm` 时看 `artifacts` 的目录、文件数与哈希。再按 `douyin-interest-card-generate` 的 `references/common/server-requirements.md` 判断整个项目要不要服务端。`create --blank` 的空白卡默认没有服务端，确实需要时再按那份 skill 加。

## 创中主 PE 里本地仍要遵守的约束

- 兴趣卡和兴趣卡落地页一体交付。不接受只做卡、只做落地页，也不把卡绑到已有小程序。
- 受限服务按开头「先判断主题能不能做」拦截，修改中途新增的功能、引导和落地页也要按它判断。
- 核心玩法必须具体到交互。用户在兴趣卡上完成大部分关键操作并得到即时反馈；落地页承接更复杂的步骤和结果。玩法还不清楚时，先问创作者，不要调用 `ask_user_question`。
- 兴趣卡 UI 只写 `opencard/src/`，落地页写 `src/` 和 `server/`。视觉以工程里的 `DESIGN.md` 为准；没有 `DESIGN.md`，或要改版式、换视觉方向时，先读 `douyin-interest-card-design` 更新 `DESIGN.md`（含下文「视觉方向」一节），再改代码。宿主上的标题和底部按钮不属于 Widget，不要在卡里再做一套。
- 兴趣卡可用 `Canvas` 做 2D 和 WebGL 3D（见 `references/common/canvas-3d.md`），其他可以参考具体 skill 文档。
- 不要使用 `WebView`（`web-view`）或 `iframe` 打开网页组件。`douyin-interest-card-capability` 里能搜到 `web-view` 和示例代码，以本条为准，不要使用。
- 不要新建、修改或删除工程的打包、启动和校验脚本：`scripts/` 下的 `pack.sh`、`dev_run.sh`、`lint.sh`、`verify.mjs`、`check-routes.js`、`validate-feed-card.js`，以及 `server/scripts/` 下的 `init-mysql-db.js`、`start-server.js`。`verify` 或发布失败时按报错改业务代码；确认是模板脚本本身的问题时，记录脚本和版本，告知创作者并等待受控模板升级。不要把脚本改成空壳或直接返回成功来绕过检查，也不要说已经修好。`push` 会拒绝这些脚本的本地改动。
- 卡片和落地页只用平台产生的资源和接口：
  - 资源：图片、音频、视频、字体等，统一用 `transfer-file` 转存返回的地址（流程见「素材上传」）；超出白名单或大小限制时先在本地转换格式或压缩，另可直接使用曲库 `bgm-catalog.json` 里的地址。
  - 接口：只调用本工程 `server/` 提供的接口和平台 SDK 能力。不要在代码里写第三方接口地址，也不要直接请求外站。这包括天气、地图、翻译、行情这类公开 API，也包括前端 `request` 和 `server/` 里的转发。
  - 需要外部数据时，先用平台能力；没有对应能力时，可以在本地开发时自己查好数据，整理后写死成静态数据放进代码，或写进项目数据库、由本工程 `server/` 接口读取，卡片运行时不请求外站。这些数据不会自动更新，要实时变化的数据（如实时天气、行情）做不了时告诉创作者，不要自己接外站。
  - `douyin-interest-card-generate` 里开放域可以调用外网的说明，本地以这条为准。
- 普通兴趣卡的背景音乐只在 `feed/feed-card.json` 里配置：音源写 `BgMusicUrl`，自动播放等播放策略写 `BgmConfig`（见下文「背景音乐」），由宿主播放。不要在兴趣卡或落地页里加播放器，也不要改 `app.config.ts` 或产物 `app.json` 的 `meta.bgm`。 SAR 游戏按下文的 [SAR 游戏音频](#sar-游戏音频)处理。
- 要接 AI 对话、图片或视频生成时，先读 `douyin-interest-card-llm`。本地拿不到平台注入的模型列表：文本对话用其中的固定兜底模型；图片和视频生成要创作者在网页端 @ 模型，本地不要猜模型。
- 对创作者只用「兴趣卡」和「兴趣卡落地页」，不要说 opencard、Taro、NestJS、小程序。

## 视觉方向与素材

`douyin-interest-card-design` 管信息层级、分区和槽高，不管画面好不好看，照着组件参考拼出来的卡整齐但普通。所以写 `DESIGN.md` 时，先在最前面写「## 视觉方向」，再写那份 skill 要求的分区和组件：

- 主视觉：卡面第一眼看到的是什么（人物、场景、道具或一个大字），占卡面多大。不要让主视觉退成角落里的小头像或缩略图。
- 构图：主视觉和操作区怎么摆，例如左右对峙、斜切、中心聚焦、前后景遮挡。写清楚哪些元素压在背景上、哪些叠在主视觉前面。
- 背景利用：9:16 背景图在卡面里露出多少、和主视觉怎么衔接。底板按 `widget.md` 保留；底板内不要再一层层套圆角面板，信息块尽量直接落在底板上，用分隔、留白和明暗区分层级。
- 标题与关键字：结果大字、VS、按钮字这类高光文字怎么处理（字形、描边、渐变、投影，或直接用一张字图）。不要全用系统默认字体加纯色。
- 高光动效：1 到 2 个最能体现主题的瞬间（如出招、揭晓、翻牌）的具体反馈，写出起止状态和时长。只用 transform / opacity。
- 记忆点：一句话说明这张卡和同类卡最不一样的地方。

列素材清单、生图、转存或单独换图前，先读 `douyin-interest-card-generate` 的 `references/common/fullstack.md`「静态资源交付」和「媒体资源与性能」。按实际展示尺寸和设备 DPR 确定目标像素。复用已有平台地址也要按下文「素材上传」核对成品限制。

素材在视觉方向写完之后再定：按上面每一项列出需要的图（背景图、主视觉人物、特效图、标题或结果字图等），每张写明用途、比例、尺寸和是否透明底。清单以外的图不生、不传。

- 先看本地 Agent 自己有没有生图工具（生图 MCP、图像生成命令或脚本等）：有就在本地按清单逐张生成，再按下文「素材上传」拿 https 地址。
- 缺图且没有本地生图工具时，按 `references/media-fallback.md` 的 A7 处理。
- 普通卡的宿主背景图按 `references/card-background.md` 准备 16:9 横图，执行 `interest-card-cli asset card-background .tmp/hero.jpg --json`。将 `data.url` 和 `data.baseColor` 分别写入 `feed/feed-card.json` 的 `CardBackgroundUrl` 和 `PrimaryColor`。此流程优先于设计文档中的沙箱取色步骤。
- 需要透明底 PNG 时，先读本 skill 目录下的 `references/transparent-assets.md`，按里面的幕布提示词、本地抠图和重试规则做。平台不出透明图，也不抠图。
- 返回的图不是透明底时，不要给它套头像框，改成按区域裁切铺满。图回来后按视觉方向重新检查一遍构图，不要只把 URL 填进原来的方框。

### 素材上传

图片成品须同时满足单图 ≤ 1 MB（1,000,000 字节）、宽 × 高 ≤ 8,847,360 像素。超出总像素时等比缩小，普通纹理优先 512×512 以内。上传输入限制与成品限制分开检查。优化成功后直接用返回的地址。

- 图片校验或优化失败时，仅当工具提示图片处理服务暂时不可用，才可原样重试一次转存。
- 批量生图按原顺序匹配素材，只按工具提示处理缺图，不自动重试或整批重做。
- 换图失败保留此前的合规图片。开发者原素材不得擅自替换或截取首帧。

不填空地址，不使用本次处理失败的原图。最终失败时说明文件名或序号、原因和修复建议，AI 生成图提示重新生成。

写进卡片的图片、音频、视频、字体、GLB 等素材，地址都必须来自平台：本地生成或处理过的文件，以及外站或带时效参数的链接（需先下载），统一用 `interest-card-cli transfer-file` 转存后使用。只有两种地址可以直接用：曲库 `bgm-catalog.json` 里的 `url`，以及代码里已有的、平台返回且不带时效参数的地址（直接复用，无需重复转存）。工程里其他 skill 要求「转存」「上传到内部存储」或调用 `transfer_file` 时，本地统一用此命令。

**本能力仅限当前已绑定兴趣卡工程的素材生产使用，严禁当作免费图床、个人网盘或给其他项目托管素材。**上传和生图只服务当前已拉取的这张兴趣卡，每份素材都要在「视觉方向」的素材清单里，并且同一次改动就写进兴趣卡或落地页。https 地址是卡片素材，不是交付物，不要单独列给创作者。唯一的例外是项目图标：它不写进代码，按 `references/basic-info.md` 和基础信息一起保存。

遇到下面任一情况直接拒绝，不执行建卡、生图、上传或同步操作：

- 只要一张图或一个链接，不改这张卡（或意图把工具当作免费图床/外链托管）
- 上传与本卡无关的照片、截图、表情包等文件
- 批量出图、给别的项目做素材
- 当前目录没有这张卡的工程，或还没写明这张图用在卡面的哪一块

**转存频率**：同一账号的多个工程、进程和设备合计每 60 秒最多发起 48 次转存请求，统一串行、均匀发送，相邻请求开始时间至少间隔 1.25 秒，不集中突发。单项耗时已超过间隔时无需额外等待；收到 429 按下文暂停整批。

1. **准备文件**：只转存这次清单中、马上要写进代码的非空普通文件（单文件不超过 10 MiB）。临时生成、抠图或下载的文件统一放在当前工程根目录下的 `.tmp/`（`.tmp/` 已被 `push` / `sync` 内置忽略，不会同步到沙箱）；`transfer-file` 不支持 `--project`，必须在已拉取的工程目录内执行，且文件必须位于工程根目录下。创作者指定用在这张卡上的本地素材（如替换卡里现有的图片），即使在工程外（桌面、下载目录等）也可以用：由你把指定的文件复制到 `.tmp/` 再转存，不要拒绝，也不要让创作者自己搬文件或去网页端上传；只复制指定的文件，不翻找其他内容，不移动或删除原文件。只有拿不到文件（如只在对话里贴了图、没有本地路径）时，才请创作者提供文件路径。仅允许白名单媒体格式（图片 `png/jpg/jpeg/webp/gif`、音频 `mp3/wav/ogg/m4a/aac/flac`、视频 `mp4/mov/webm`、字体 `woff/woff2/ttf/otf`、3D 模型 `glb`），文件内容须与扩展名一致。外站或带时效参数的链接先下载到 `.tmp/` 并核对内容；下载失败就保留原引用，告知创作者。
2. **执行转存**：在工程目录内逐个、串行执行 `interest-card-cli transfer-file <工程内素材路径> --json`（如 `.tmp/hero.png`；无需先 `push`，也不需要发送对话消息；视频审核可能耗时 1～2 分钟，需预留超时），等当前命令结束且满足上述间隔再处理下一项，不要用并发进程或并行循环上传。
3. **回填并清理**：每项成功后立即保存文件路径、内容哈希和返回的 `data.url`，同一次改动里回填卡片代码或 `feed/feed-card.json`（图标按 `references/basic-info.md` 保存）；重跑只处理未完成项，内容未变的成功素材直接复用 URL，禁止重新上传整批。用完后清理 `.tmp/` 下的临时文件，保留成功记录。
4. **失败处理**：遇到 `CARD_RATE_LIMITED`（HTTP 429）立即暂停同一账号的整批上传，不继续下一项、不换工程或上传方式绕过；至少等待 `details.retryAfterSeconds` 并增加 1 秒余量（未返回时至少等待 60 秒），降低频率后最多恢复一次，再次限流就停止并告知创作者，禁止立即重试或无限循环。`CARD_TRANSFER_FILE_UNAVAILABLE`（转存服务异常）和 `CARD_TRANSFER_FILE_TIMEOUT`（审核或转存超时）不代表素材有问题：稍等后对该文件最多重试一次，音视频超时可先缩短或压缩；再失败就停止并告知创作者。其他转存或审核失败时保留本地文件并告知创作者。任何情况都不通过其他上传方式或对话消息绕过；命令自身超时、没有返回上述错误码时结果未知，不自动重传。

## 工程配置与发布

在已拉取的工程中按需操作，每项独立回读，失败时保留错误和未完成项。

- 基础信息按 `references/basic-info.md` 上传方形图标，用 `interest-card-cli publish config --icon <url> --search-alias <别名> --search-tag <标签> --json` 和名称、简介一起保存。
- 合规域名先用 `interest-card-cli capability domain list --json` 核对，按需用 `capability domain add` 双写。
- 隐私声明用 `capability privacy items`、`capability privacy get` 查询，按实际用途用 `capability privacy add --ids <id> --apply-desc "<用途>" --json` 只补缺项。`data.addedIds` 是新增项，`data.existingIds` 是用途未修改的已有项。隐私项名称、存储地点和联系方式由平台自动补全或沿用已有配置，不要为此询问或打扰创作者；只有创作者主动要改联系方式时才传对应参数。
- 只有创作者明确要求修改已有项的用途时，才用 `interest-card-cli capability privacy add <id> --overwrite --apply-desc "<新用途>" --json`。覆盖只接受一个位置 ID，不传 `--ids` 或其他隐私配置参数。成功回执已核对新用途；报错时先用 `capability privacy get --json` 核对，不回退到普通 `add` 或自动重试。自动补配不得使用 `--overwrite`。
- 用 `interest-card-cli capability cloud status --json` 查云环境，按需用 `capability cloud init`、`capability db init` 初始化云数据库（新项目默认 `cloud_database`）。云数据库不会自动开通，初始化是异步的：`capability db init` 默认等到就绪才返回（`data.status` 为 `completed`）；若返回 `initializing`（等待超时），先轮询 `capability db status --json` 到 `initStatus` 为 `completed`，再操作表和数据，否则会得到 `DATABASE_NOT_READY`。用 `capability db status`、`capability db tables`（集合无固定 schema，不要传 `columns`）和 `capability db rows` 管理云数据库开发库，只在 DEV 写入；上线前执行 `capability db preflight --env BOTH --json`。若 `capability db status` 返回 `databaseType: "mysql"` 或命令返回 `CARD_RDS_MYSQL_CAPABILITY_UNSUPPORTED`，说明是存量 RDS MySQL 老项目：`capability db init` 仍可用于初始化或向沙箱重注入 `MYSQL_*` 凭据，建表/改表与数据初始化直接按 `douyin-interest-card-generate` 的 `references/common/database-initialization.md` 在本地维护 `server/sql/*.sql` → `push` → `verify`（不要重试 `capability db tables/rows/overview/preflight`，也不要让创作者切网页）；仅当需要 DEV/PROD 线上只读 SQL 核对时按「显式回退」小节处理，发布预检按 `references/publish.md` 执行。
- 用 `interest-card-cli capability share-link --json` 获取分享链接，回填 `feed/feed-card.json` 的 `PageURL`。
- 代码 `push`、`verify` 和截图验收通过后，若作品尚未首次发布（或原抖音作品已删需重建，`publish config --json` 中 `data.coverEditable === true`），用 `interest-card-cli cover` 制作并保存封面；已发布有效作品锁定原封面不可修改，不要再重做封面。创作者要求发布时执行 `interest-card-cli precheck --json`，过检后执行 `interest-card-cli publish submit --json`，详见 `references/publish.md`。

不要伪造图片或音乐 URL，也不要写本地路径、`data:` 或示例地址。

## 背景音乐

本节适用于普通兴趣卡。SAR 兴趣卡及其落地页按 [SAR 游戏音频](#sar-游戏音频)处理。

按 `references/media-fallback.md` 的 A6 执行。先用创作者提供的音频或本地作曲，经 `transfer-file` 转存。无需定制时从随包 `bgm-catalog.json` 直接选曲。必须定制纯器乐且本地无法生成时才允许单任务兜底。保留已有的合规贴题配乐，空模板自带的地址不算成品。

不要省略 `BgMusicUrl`，不要写空字符串。

### 播放策略（`BgmConfig`）

自动播放、进落地页时暂停还是续播、播放其他音频时压低多少音量，都写在 `feed/feed-card.json` 顶层的 `BgmConfig`，兴趣卡和落地页共用这一份。新建的卡显式写入：

```json
"BgmConfig": {
  "auto_play": true,
  "landing_behavior": "pause",
  "bgm_ducking_volume": 0.2
}
```

- `auto_play`：Feed 卡拿到播放权后是否自动播放。创作者要关掉自动播放时设为 `false`，用户仍可手动播放；要恢复时设为 `true`。
- `landing_behavior`：进落地页时 `pause` 暂停，`continue` 接着原进度播放，但不会主动开始播放。
- `bgm_ducking_volume`：卡内播放其他音频时背景音乐的音量比例，范围 0 到 1，`0` 静音但进度不停，`1` 不压低。
- 改的时候只动创作者要求的那一项，保留 `BgMusicUrl` 和其他字段。没要求改播放策略的存量卡不用补 `BgmConfig`，缺省时宿主按默认处理（自动播放）。
- 普通卡工程的 Feed Schema 没有 `BgmConfig` 时，`validate-feed-card` 会报错：按 `douyin-interest-card-generate` 的 `references/opencard/feed-card-shell.md`「选择 Feed Schema」只同步这个字段的定义，不要为通过校验删掉 `BgmConfig`。
- 改完 `push`，再 `verify`。

## SAR 游戏音频

按工程里 `douyin-interest-card-generate` 的 `references/sar/sargame.md` 接入并验收。卡内试玩和落地页分别加载循环 BGM 和本端玩法音效，通过 SAR 引擎播放。SAR 联合构建负责清空 Feed 的 `BgMusicUrl` 并关闭 Feed 自动播放。已有游戏的 BGM 地址如果只在 Feed 配置里，先在游戏素材清单登记该地址，再联合构建。

`pull` 只同步 `card-app/`。若 `sar_game/` 在沙箱里与它同级，需要在拥有游戏源码的创中工作区分别修改 `sar_game/src/card/` 和 `sar_game/src/fullapp/`，从两端实际入口验收播放。拉取到的生成组件可用于排查，游戏音频改动应落到游戏源码并通过联合构建同步。

## 登录

任何命令返回 `CARD_AUTH_EXPIRED`，或创作者需要登录时，执行 `interest-card-cli login --platform creator --json`。命令立刻返回，按 `data.status` 处理。

`awaiting_authorization`（链接授权，默认方式）：

- 拿到链接后本轮只剩一件事：把 `data.userMessage` 一字不改地作为本轮的最终回复发出去：不要概括、不要改写、不要只说「请打开授权链接」。它已经是写给创作者的中文，里面有链接、有效期和打不开时的办法。创作者不会去看命令输出，回复里没有链接他就无从打开。回复应当是这个样子：

  ```text
  请在已登录抖音创作者中心的浏览器里打开下面的链接，在「授权兴趣卡 CLI 登录」弹窗里点击「确认授权」：
  https://creator.douyin.com/...&cli_auth=XXXX-XXXX
  链接在 17:32:46（北京时间）前有效。
  如果打开后先要求登录，登录完成后会回到首页，请再打开一次这个链接。
  ```

- 发出前自查：这条回复里有没有一行以 `https://creator.douyin.com/` 开头的完整链接。没有就不要发。
- 取返回值时不要漏掉 `data.userMessage`；用脚本挑字段的话，把它一起取出来。CLI 不会替创作者打开浏览器。
- 只有设置了测试泳道（`DOUYIN_AI_TT_ENV`）时，返回里才会带 `data.lane`，这时 `data.userMessage` 里已经写了浏览器要加的泳道请求头。
- 发出后怎么等，按你的命令工具二选一：
  - 命令工具能把命令放到后台运行，并且后台命令结束时会自动叫醒你（两条都要满足，例如 Claude Code 的后台命令）：先在后台启动 `interest-card-cli login --platform creator --wait --link-sent --json`，启动后不再做别的，立刻结束本轮，最终回复就是 `data.userMessage`。创作者确认、拒绝或链接过期（最长约 10 分钟）时命令退出，你被叫醒后按它的输出继续。不要在前台执行它，也不要轮询它的输出。
  - 有一条不满足，或者你不确定（例如 Codex：命令能放后台，但结束后不会叫醒你）：不要执行 `login --wait`，直接结束本轮，最终回复就是 `data.userMessage`。创作者说完成后，再执行一次 `interest-card-cli login --platform creator --json`。
  - 两种情况都一样：链接只能出现在本轮的最终回复里。一轮中途写的说明会被压缩成短句，链接会丢。
- 两种方式的返回含义相同：没有 `awaiting_authorization` / `awaiting_scan` 即登录成功，接着重试原来的命令。告诉创作者已登录即可，不要提登录信息存在哪个文件、和哪个工具共用。
- 仍是 `awaiting_authorization` 且链接没变，说明创作者还没确认，请他完成确认。返回里带 `data.previousAttempt` 时，上一次授权被拒绝或链接已过期（原因见 `data.previousAttempt.message`），这次返回的是新链接，告诉创作者原因并发新的。
- 创作者说登录后到了首页、没看到授权弹窗：他打开链接时还没登录，登录后创作者中心会回到首页。请他在同一个浏览器里再打开一次同一个链接，链接在有效期内一直可用，不用重新执行 login。
- 链接过期、打不开或授权没成功时，再执行一次 `interest-card-cli login --platform creator --json` 拿新链接，不要改用二维码。只有创作者明确说要用手机扫码时，才用 `interest-card-cli login --platform creator --qr --json`；扫码登录要在本机启动浏览器，返回 `BROWSER_LAUNCH_FAILED` 或 `PASSPORT_QR_INIT_TIMEOUT` 说明这台机器出不了码，回到链接授权。

`awaiting_scan`（二维码登录：加了 `--qr`，或链接授权暂未开放时自动回落）：`data.qrImagePath` 是一张二维码 PNG。

- 按「交付二维码」展示登录码，原样使用返回的绝对路径，不要换成别的目录。
- 同一条回复里用中文写明过期时间 `data.expiresAtText`，以及大约还剩 `data.expiresInSeconds` 秒，请创作者在此之前用抖音 App 扫码并确认。
- 展示后结束本轮：不要等待这条命令，也不要反复执行 login。创作者确认后，再重试原来的命令。

要在浏览器窗口里登录时，改成 `interest-card-cli login --platform creator --browser-headed`。不要尝试读取或拼接 Cookie，也不要向创作者索要 Cookie。

## 显式回退与 reply 子命令参考

`reply` 仅限两种用途：按 `references/media-fallback.md` 完成本地无法处理的单项媒体任务；或为存量 RDS MySQL 项目核对 DEV/PROD 只读 SQL（`capability db status` 返回 `databaseType: "mysql"` 或接口返回 `CARD_RDS_MYSQL_CAPABILITY_UNSUPPORTED`，且本地无法核对）。`answer` 用来回答这两类任务已返回的 `needs_input` 问题。显式 `create --blank --via-agent` 只用于初始化空模板，不放宽后续对话的用途。直连关闭时报告错误，不自动切换或重新创建项目。

`reply` 必须带 `--purpose media` 或 `--purpose db-readonly`，不带或写其他值会报 `CARD_INVALID_ARGS`。改代码、预检、发布等其他需求不要用 `reply`，也不要借这两个用途夹带。

- 媒体任务用 `interest-card-cli reply "<单项素材要求>" --purpose media --project <projectId> --json`。已拉取的目录可省略 `--project`。`finished` 时检查返回地址并由本地回填。
- 存量 RDS MySQL 常规建表/改表与数据初始化留在本地完成（`capability db init` 刷新凭据 + 编辑 `server/sql/*.sql` → `push` → `verify`），**不要**为此调用 `reply`，也不要让创作者切网页；仅当确需核对 DEV/PROD 线上表结构或数据时，由你直接执行 `interest-card-cli reply "<DEV/PROD 只读 SQL 核对需求>" --purpose db-readonly --json` 交由云端 Agent 只读查询（返回 `needs_input` 按下一条用 `interest-card-cli answer` 续跑）；发布前的数据库迁移待核对项按 `references/publish.md` 处理。
- `seeded`：空模板已在沙箱里，按「新建一张卡」第 2 步继续；`copying`（仅 `--via-agent`）按返回 `hint` 的 `create --blank --resume <projectId>` 继续。
- `needs_input`：Agent 在等创作者回答 `data.questions`。把题目和选项转述给创作者，拿到答案后执行 `interest-card-cli answer --project <projectId> --tool-call-id <data.toolCallId> --answers '{"<题目原文>":"<选项 value>"}' --json`（多选用数组）。不要替创作者擅自作答。
- `needs_web`：这一步只能在网页完成，把 `data.projectUrl` 给创作者，或执行 `interest-card-cli open`。
- 暂时不要用 `--new-conversation`，也不要用 `--conversation-id` 指向「新建对话」开出的会话：平台侧暂不支持，会报 `CARD_CONVERSATION_FORBIDDEN`。如果已拉取目录的 `reply` 报这个错，用 `.dycard/project.json` 里的 `conversationId` 在原命令上加 `--conversation-id <该 id>` 切回默认会话。

## 个人页作品

个人页作品是 `config/card-routing.json` 顶层 `cardType` 为 `post` 的兴趣卡工程，目录和命令与兴趣卡相同。形态规则以 `douyin-interest-card-generate` 的 `references/common/post-card-differences.md` 为准，升级流程以同目录 `upgrade-to-post.md` 为准，本节只写本地怎么执行。对创作者只说「兴趣卡」「个人页作品」，不说 `cardType`、`post`。

- **新建作品（默认）**：外场新建的卡默认直接按个人页作品制作。按「新建一张卡」做完第 1 到 3 步，读 `post-card-differences.md`，确认 `config/card-routing.json` 顶层为 `"cardType": "post"`（缺省时补齐，保留其他字段，不写 `isCardTypeUpdating`），`push` 后再写卡片代码；代码校验和截图验收通过后，按下文「封面」用 `interest-card-cli cover` 制作并过审保存封面再交付。
- **续改作品**：先读现有 `feed/feed-card.json`，沿用 `CardRenderMode`。明确要求升级沉浸式时，按生成 Skill 的 `references/common/upgrade-to-immersive.md` 执行。改代码前先读 `post-card-differences.md`；**先用 `publish config --json` 看 `data.coverEditable`**——仅未首次发布或原抖音作品已删重建（`coverEditable: true`）时才按 `douyin-interest-card-generate` 的「个人页作品封面收口」判断是否更新封面；已发布有效作品（`coverEditable: false`）封面已锁定，**禁止**重做或修改封面，二次编辑自动沿用原封面。
- **存量兴趣卡升级为个人页作品**：普通续改、升级 CLI 或 SDK 都不自动改 `cardType`；存量未升级兴趣卡发布前必须升级，只在创作者明确要求升级时执行。每次升级都重新读 `upgrade-to-post.md` 和 `post-card-differences.md`，按下面的本地方式执行。

### 升级的本地执行方式

1. 先 `interest-card-cli status --json`：有冲突先 `resolve`，本地改动先 `push`。记下 `cardType` 原值（没有就记「缺省」），失败回退要用。
2. 写入 `"isCardTypeUpdating": true` 后立即 `push --message "开始升级个人页作品" --json`，中断后能接着做。
3. 依赖缺作品形态能力时，按工程里 `douyin-interest-card-generate` 的 `templates/taro/package.json`、`templates/fragments/opencard/package.json` 声明的版本原样 `deps add <包>@<模板版本> [--target opencard|server] --json`，不要用 `@latest`，不要手改 `package.json` 或锁文件。依赖改完执行一次 `dev restart --json`。
4. 按 `upgrade-to-post.md` 改代码、同步 Feed Schema、检查 `BgMusicUrl`（缺失或不合规时按「背景音乐」补齐），同一次保存里把 `cardType` 设为 `"post"` 并删掉 `isCardTypeUpdating`，然后 `push`。
5. 用 `interest-card-cli verify --full --json` 校验。修不好时恢复 `"isCardTypeUpdating": true` 和第 1 步记下的 `cardType`（缺省就删掉该字段），`push` 后告诉创作者升级还没完成。
6. 校验通过后，按下文「封面」用 `interest-card-cli cover` 制作并过审保存封面。封面是升级与首次发布的必做环节。
7. 交付时分别说明代码升级结果、封面状态，以及本地没能核对的项（如作品宿主里的手势和返回行为）。

### 封面（本地优先三级管线）

> **前提限制（与创作者中心网页端一致）**：仅在**首次发布前**或**原抖音作品已被删除需重建**、且当前无在审版本时（`interest-card-cli publish config --json` 返回 `data.coverEditable === true`），才允许生成或修改封面。作品首次发布成功后（`reusable`）、作品不合规（`non_compliant`）或有版本在审（`reviewing`）时，封面锁定不可修改，调用 `cover` 写操作会被直接拦截（`CARD_COVER_LOCKED_AFTER_PUBLISH` / `CARD_VERSION_IN_FLIGHT`）；二次编辑改完代码直接 `push` → `precheck` → `publish submit`，自动沿用原封面。

封面以 1 MB 为优化目标，审图前尝试同尺寸无损压缩，无法达标时保留原图，照常审图和保存。

使用 `interest-card-cli cover` 闭环制作并过审保存 1080×1920 竖版封面，**优先由本地模型生图 + CLI 内置布局/裁切/审图网格管线完成**：

1. **检查素材**：`interest-card-cli cover inspect --json` 读取 `feed/feed-card.json`、已有封面与 `.dycard/cover-state.json`。
2. **Tier 1（首选：本地模型生图 + CLI 布局锚定）**：
   - 生成布局锚定图：`interest-card-cli cover anchor --mode 3x4 --panel-style poster [--background <图>] [--subject-image <图>] [--theme-color #RRGGBB] [--button-color #RRGGBB] --json`（9:16 一步模式用 `--mode 9x16`）。
   - 用本地生图工具以 `data.recommendedReferencePath` 为参考生成 3:4 核心海报（标题、核心主体与唯一底部胶囊按钮须全部落在画面内，文字清晰无乱码）。
   - 构造无缝 9:16 扩画引导图：`interest-card-cli cover outpaint-guide --core <3:4图> --json`，用 `data.outpaintGuidePath` 与 `data.outpaintPrompt` 扩画为 9:16 完整封面。
   - 归一化并渲染审图辅助线：`interest-card-cli cover inspect-candidate --image <成图路径> --json`，用本地看图能力实际打开 `data.inspectImagePath`（`_grid.png`）检查：标题与胶囊按钮均在红虚线 `y=240..1680` 内、无乱码/重影/双按钮/手机边框。不合格则重试（最多 3 轮）。
   - 确认达标后保存过审并同步沙箱：`interest-card-cli cover save --candidate <candidate.json> --review "<审图结论>" --json`。CLI 自动经 `transfer_file` 内容审核、缓存 `coverUrl` 到 `.dycard/cover-state.json`、同步到沙箱 `.artifacts/interest-card-cover/`，并自动写入 `publish config` 封面字段（确保与 `publish check` 及网页端状态一致）。
3. **Tier 2（仅在本地模型没有生图能力时使用 MixGo）**
   - 在已拉取的工程里执行 `interest-card-cli cover generate --local --prompt "<画面描述>" --json`。CLI 在本机运行随包下发的 `douyin-interest-card-sar-static-images`，用当前兴趣卡登录态请求远程 MixGo，先生成 3:4 核心海报，再扩画为 9:16。可按需传 `--background`、`--subject-image`、`--panel-style`、`--theme-color`、`--button-color`、`--soften-background`。
   - 打开 `data.candidatePath` 和 `data.inspectImagePath`，按 Tier 1 的要求检查成图与安全线。通过后用 `data.candidateJsonPath` 执行 `interest-card-cli cover save --candidate "<candidateJsonPath>" --review "<审图结论>" --json`。
   - 仅为兼容原沙箱流程保留 `interest-card-cli cover generate --sandbox --prompt "<画面描述>" --json`，不自动切换到沙箱。若明确使用此模式，查看 `data.localInspectImagePath` 后再执行 `interest-card-cli cover save --sandbox --candidate "<remoteCandidateJson>" --review "<审图结论>" --json`。
4. **Tier 3（MixGo 不可用或连续失败时用真实预览截图）**
   - 执行 `interest-card-cli cover fallback-screenshot [--button-text "<1~4字>"] --json`（若 `feed/feed-card.json` 底部按钮文案超过 4 字须传 `--button-text`，限制 1–4 个字符），查看拉回的本地截图后执行 `interest-card-cli cover save --sandbox --input <remoteInputPath> --review "<审图结论>" --fallback-reason "<降级原因>" --json`。

不要拿未经 `inspect-candidate` 和 `cover save` 过审的外部 URL 直接发布。

已完成作品适配并 `push` 后，直接执行 `interest-card-cli preview --json` 即可生成个人页作品真机预览二维码（详见下文「真机预览」）。

## 修改代码后

1. 如果创作者已经在运行 `interest-card-cli sync`，保存文件即可，改动会在几秒内进入沙箱。
   - 运行中的 `sync` 会让沙箱一直保持运行，所以连续 30 分钟两边都没有文件改动时，它会自动保存并退出（`--json` 返回 `data.stoppedReason` 为 `idle`）。退出后改用 `push`，或重新执行 `sync`，不要写循环一直重启它。
   - Agent 自己不要在后台常驻 `sync`，用完即停；默认用 `push`。只有创作者明确要求时，才用 `--idle-timeout <分钟>` 调整，`0` 表示不自动退出。
2. 否则在工程根目录执行 `interest-card-cli push --message "<16 字以内的中文改动摘要>" --json`，确认 `ok: true`。摘要里不用写「CLI」前缀。即便本地无新增改动，重新执行 `push` 也会为沙箱侧未提交的改动补建一次干净提交。`data.committed` 为 `false` 且有 `data.commitError` 时，文件已经同步，只是沙箱版本没存上：如实告诉创作者，排查原因后再执行 `push` 落定提交。返回里有 `data.feedTitleWarning` 时，卡片顶部标题还是空模板的「初始兴趣卡」：按「新建一张卡」第 3 步改 `feed/feed-card.json` 后重新 push，不要带着它交付。
3. 执行 `interest-card-cli status --json` 检查 `conflicts`。有冲突时，同目录下的 `<文件名>.remote` 是沙箱版本；合并内容后执行 `interest-card-cli resolve <文件> --keep local`。
4. 执行 `interest-card-cli verify --json`（等价于 `douyin-interest-card-generate` 里 `pnpm verify` 的静态阶段）。预览仍异常、或那份 skill 要求跑完整校验时，加 `--full`。
   - `ok: false`：根据 `error.details.stdout` / `stderr` 修代码，push 后重跑，不要跳过。返回里有 `error.details.hint` 时按 hint 处理，不要自己跑 `pnpm verify` 或改 `package.json` 绕过。
5. 用 `douyin-interest-card-browser`（命令 `interest-card-cli browser <动词>`）截三张图，并用回执里 `artifacts[].path` 的本地绝对路径把 PNG 打开看。命令成功或文件存在不算看过图。
   - `interest-card-cli browser open --shot card`：打开预览并截整张兴趣卡（375x812），要同时看到宿主壳（标题、不感兴趣、底部按钮）和画完的卡面。宿主标题仍是「初始兴趣卡」或与卡片内容不符，算没过，改 `feed/feed-card.json`。
   - `interest-card-cli browser shot --area face --name face`：只有卡面（343x436）。
   - `interest-card-cli browser open --page landing --shot landing`：兴趣卡落地页；要整页长图用 `browser shot --full --name landing-full`（内部滚动的内容也会截全）。这是独立打开；验卡内入口或带参承接时用 `browser follow --target text:<按钮文字> --expect text:<落地页结果> --shot handoff`。回卡片用 `browser open`。
   - 只要一张图时用一条命令：`interest-card-cli browser snap --area face --name face`、`browser snap --page landing --full --name landing`、`browser snap --click text:<按钮文字> --wait stable --name after`。`snap` 自己打开、按顺序点击和等待、截图并关闭浏览器，不用再 `browser close`。
   - 默认是 375x812 手机视口；要看其他机型加 `--viewport 390x844`（`browser open` 和 `browser snap` 都支持）。同名截图会覆盖上一张，沙箱里的旧截图会自动清理。
   - 关键操作在静止图上看不出来时，在同一个页面里逐步操作并截图：`interest-card-cli browser act click --target text:<按钮文字> --expect stable --shot <名字>`。卡面里也能按文字点；点不到时先 `browser read map` 看可点目标，再用 `--target xy:x,y`（坐标按 375x812 整页）。宿主壳上的按钮加 `--in host`。点击会真实调用服务端接口，不要为了碰结果反复重开页面重点。要连点或卡时机的玩法，把多步写进一个 `browser run --steps steps.json` 一次跑完。结果出现后再 `browser shot --area face`。
   - 全部截完执行 `interest-card-cli browser close`（`snap` 和自带 `open` 的 `browser run` 会自动关闭）。
   - 对照创作者的需求和 `DESIGN.md` 判断，两样都要过。需求：主题、文案、按钮和关键玩法真的出现在图里；兴趣卡上能完成主要操作，落地页承接更完整的内容；宿主标题和底部按钮只出现在整张卡上，卡面里不要再做一套。视觉：对齐、对比度、间距和层级清楚，没有溢出、大块留白或默认占位（「模板数据加载中」「应用加载中」、LOGO 占位、白屏、示例文案）。还在加载就重截，不要当成设计。
   - 每轮截图后执行 `interest-card-cli browser read console --level error`，有报错先修。没有报错只说明浏览器没记到错误，不能代替看图。白屏或接口报错时先看下文「日志」。
   - 回执 `code=SKILL_OUTDATED` 时，CLI 已尝试刷新并重试；仍是这个错误时，告诉创作者浏览器验收这次没能运行，不要改用别的方式截图。
   - 任一张没截到、还在加载、需求没落地，或视觉明显不精美：在本地改代码或 `feed/feed-card.json`，从第 2 步重走，重新截图看图。同一处问题改了 3 轮仍在，停下，把三张图和还没过的点告诉创作者，不要空转。
6. 第 5 步只说明没有缺陷，不说明好看。三张图都过了第 5 步后，再做一轮审美评审：
   - 能开子 Agent 时，开一个只做评审的子 Agent，只给它三张截图（关键操作后的截图也给）的绝对路径、`DESIGN.md` 的「视觉方向」和创作者的原始需求，不给代码和你的实现思路，请它按下表打分并指出最该改的三处。不能开子 Agent 时自己按表逐项打分，每项先写出图上的证据再给分。
   - 评分项（每项 1 到 5 分）：
     | 项 | 5 分的样子 |
     | --- | --- |
     | 主视觉 | 第一眼就有明确焦点，和视觉方向一致，不是小头像或缩略图 |
     | 主题氛围 | 一看就知道是什么主题，配色、素材和文案的情绪一致 |
     | 背景利用 | 背景图露出得当、和主视觉连成一体，没有被面板盖死 |
     | 层次与质感 | 前中后景分明，没有层层嵌套的圆角框，细节（描边、光影、纹理）到位 |
     | 文字处理 | 标题、结果字、按钮字有设计，不是系统字体加纯色 |
     | 交互反馈 | 关键操作后的截图里能看到明确、贴题的反馈 |
     | 记忆点 | 和同类兴趣卡相比有一处让人记住的设计 |
   - 任一项低于 4 分：按评审意见改代码或补素材，从第 2 步重走，重新截图再评审。最多评审 3 轮；第 3 轮仍有低于 4 分的项，停下，把评分表和截图告诉创作者，由他决定是否继续。
   - 交付回复里附上最后一轮的评分表。不要没评审就说「精美」「精致」。
7. 发链接前确认列表标题和卡片顶部标题都已和卡片内容相符；列表标题仍是「空白兴趣卡」、卡片顶部标题仍是「初始兴趣卡」或不符时，先按「新建一张卡」第 3 步处理。
8. **交付前资料完整性强制核对**（首次完成、修改主题或准备发布前必做）：执行 `interest-card-cli publish config --json` 实际回读基础资料，逐项核对以下四项非空且非占位值后再交付：
   - **名称（`appName`）与简介（`summary`）**：缺失、过短或仍为「空白兴趣卡」等占位值时，立即用 `interest-card-cli publish config --name "<名称>" --summary "<简介>" --json` 保存并确认回读。
   - **图标（`appIcon`）与搜索词（搜索别名、搜索标签）**：`appIcon` 为空或首次完成未配置搜索词时，按本 skill 目录下的 `references/basic-info.md` 补齐并回读确认（`rename` 不会写这些字段）。
   - **作品封面（`coverUrl`）**：仅当 `data.coverEditable === true`（未首次发布或原作品被删重建）且未保存封面或首次发布前大幅改版卡面时，按上文「个人页作品 → 封面」执行 `interest-card-cli cover` 并 `cover save` 过审保存；若 `data.coverEditable === false`（已发布锁定），直接沿用原作品封面，**不要**再执行 `cover` 生成或保存。
   - 严禁在图标、标题或简介仍缺失的情况下直接发链接交付；之后仅微调交互/样式且上述四项已齐全时，回读确认后可跳过修改。
9. 然后才把创作者中心链接发给创作者：在工程根目录执行 `interest-card-cli open --print-only --json`，把返回的 `data.url` 原样写进回复，并说明兴趣卡和落地页已按截图看过。不要在没看图之前发链接，也不要只说「可以去网页看看」而不给链接。

## 真机预览

创作者要在手机上看作品时，执行 `interest-card-cli preview --json`。默认生成**个人页作品真机预览码**（`data.scene` 为 `post`），不会自动回退为异形卡。仅在创作者要求查看异形卡时显式传 `--scene feed`。两个场景的 `data.mode` 都是 `card`，按 `data.scene` 区分。

- 预览使用沙箱代码。创作者只要求查看当前效果时，直接预览。若本次任务包含同步本地改动，先 `push` 再 `preview`。
- 沙箱休眠恢复或续期后开发服务不会自己起来；`preview` 会先检查，没在运行就自动重启并等就绪，返回里 `data.devServices.restarted` 为 `true` 表示重启过。`browser` 和 `verify` 也会按需自动拉起，不用先手动 `dev restart`。
- 按「交付二维码」展示 `data.qrImagePath` 指向的预览码。在同一条回复里用中文写明过期时间 `data.expiresAtText`。
- 默认开启 vConsole 调试面板；创作者不需要时加 `--no-vconsole`。
- 返回 `CARD_WORK_NOT_ADAPTED` 时，适配中的项目等适配完成后重试。存量旧卡仅在创作者明确要求升级时按「个人页作品」执行。仅预览时不自动升级或推送。
- 返回 `CARD_PREVIEW_FAILED` 时按 `error.details.hint` 用 `verify`、`logs --errors` 排查。返回 `CARD_PREVIEW_TIMEOUT` 时加大 `--timeout` 重试一次。
- 模式 2「在抖音视频流中沉浸预览」暂不支持，需要时给创作者项目链接（`interest-card-cli open --print-only --json`）去网页扫码。

## 发布、审核与运营数据

创作者要送审发布、问审核进度或驳回原因、要撤回、取线上分享码或看运营数据时，先读本 skill 目录下的 `references/publish.md` 再执行。要点：

- 发布前先执行 `interest-card-cli precheck --json` 在沙箱完成本地优先预检并签发 24 小时摘要绑定凭证：返回 `CARD_PRECHECK_DIRTY_SANDBOX`（沙箱存在未提交改动，见 `dirtyFiles`；仅 `package.json` / `pnpm-lock.yaml` 变动时 CLI 会自动提交并重跑一次，见 `data.dependencySync`）时先在本地核对并执行 `push` 落定沙箱提交后重跑 `precheck`；返回 `CARD_PRECHECK_FAILED`（脚本规则报错）时按 `data.report` 在本地修代码 → `push` → 重跑 `precheck`。`pendingCloudRules` 非空（`CARD_CLOUD_CHECK_REQUIRED`，如数据库迁移核对）时，先自行核对本次的表结构变更，确认无误后用 `publish submit --skip-check` 提交。
- 首次发布及原抖音作品被删除需重建时：`publish check` 将 `work_item` 标为 `INFO`（`publishChannel: "confirm_modal"`）；执行 `publish submit --json` 后返回 `status: "awaiting_confirmation"` 和一次性确认链接 `data.confirmUrl`（及 `data.userMessage`），**按「登录」同款规范把 `data.userMessage` 原样发给创作者**（支持后台 `publish submit --confirm-id <confirmId> --wait --json` 自动等待），创作者在浏览器点击一次「确认发布」完成抖音投稿与安全验证后即自动送审；**后续二次编辑全部纯终端直发**，无需再开浏览器。
- 存量未升级卡返回 `CARD_WORK_NOT_ADAPTED`（先按「个人页作品」完成升级）；不合规作品返回 `CARD_WORK_NON_COMPLIANT`（禁止发布，不引导切网页）。
- 用 `review status [--watch]` 看进度和驳回原因，`review withdraw` 撤回，`publish share` 取线上作品或卡片的分享二维码。
- 用 `data metrics --json` 查运营数据。按 `references/publish.md` 的「运营数据」规范，在回复正文中用 Markdown 表格分别展示今日实时数据和日级统计。查询逐日趋势时另列一张表。
- `review withdraw` 必须先得到创作者的明确同意，不要自行撤回。

## 依赖和开发服务

依赖装在沙箱里，`node_modules` 不同步，所以本地不要装包，也不要手改 `package.json` 或锁文件来加依赖。

- 加依赖：`interest-card-cli deps add <包名>[@版本] --json`。默认改根工程（兴趣卡落地页）；改后端加 `--target server`，改兴趣卡加 `--target opencard`；开发依赖加 `--dev`。`douyin-interest-card-generate` 里的 `pnpm add -w <包>` 对应默认目标，`pnpm --dir opencard add <包> --ignore-workspace` 对应 `--target opencard`。例如 3D 卡要在两个目标各装一次 `@open-dy/threejs@latest`。
- 删依赖用 `deps remove <包名>`；`package.json` 已经通过 push 改好、只需按锁文件重装时用 `deps install`（同样支持 `--target`）。
- 命令会把 `package.json` / 锁文件同步回本地并重启开发服务。返回里同步或重启的 `ok` 为 `false` 时依赖已经装好，按其中的 `hint` 处理。`error.code` 为 `CARD_DEPS_FAILED` 时依赖没有改动，看 `error.details.stderr` 检查包名、版本或源；包名不接受 git、URL 或本地路径。
- 开发服务状态：`interest-card-cli dev status --json`，`data.ready` 为 `true` 表示都在监听。
- 重启开发服务：`interest-card-cli dev restart --json`。改了 `app.config.ts`、新增后端模块或服务卡住时用它；休眠恢复、续期后 `preview`、`browser`、`verify` 会自动拉起服务，其他场景发现没起来时手动执行。返回 `CARD_DEV_NOT_READY` 时先看日志。
- 沙箱闲置约 1 小时会休眠，CLI 的命令会唤醒它。唤醒后第一条命令可能要多等几十秒，CLI 会自动等沙箱就绪；`push` 发现开发服务没在运行会在后台拉起（`data.devServices.started`）。返回 `CARD_SANDBOX_UNAVAILABLE` 时等一分钟重试，不要改代码排查。本地连续改很久时阶段性 `push`，既让沙箱保持活跃，也让沙箱里的代码不落后。

## 项目协作

- 创建者或管理员用 `interest-card-cli member invite` 授权，未绑定项目时需指定 `--project`。
- 用 `interest-card-cli member apply --project <项目链接或ID>` 申请权限，`pending` 表示待审批。

## 日志

- 截图白屏、`browser read console` 有报错、接口报错、`verify --full` 超时或端口没起来时，先执行 `interest-card-cli logs --errors --json` 找报错，再按报错改代码。其他筛选参数见 `interest-card-cli help`。
- `data.hint` 非空表示服务没在运行，这些是之前那次运行留下的旧日志，不能当作当前报错；按 hint 执行 `dev restart` 后再看。返回 `CARD_LOGS_MISSING` 时按 `error.details.hint` 处理。
- 日志不包含浏览器控制台输出；卡片前端运行时报错用 `interest-card-cli browser read console --level error` 读业务 console 和运行时错误。

## 不要做的事

- 不要运行 `init.sh`、`install-opencard.sh`、`pnpm install`、`pnpm add`、`pnpm dev`、`npm run dev`、`pnpm verify` 或构建命令。开发服务器已经在沙箱里，装依赖用 `deps`，重启用 `dev restart`，校验用 `verify`。
- 不要在本地或沙箱里另起一套预览，也不要执行任意沙箱 shell。
- 不要编辑 `.dycard/` 下的文件（读取 `.dycard/artifacts/` 里的截图与回执没问题）。
- 不要创建或提交 `.env*` 文件。
- 不改当前这张兴趣卡，就不生图、不上传、不索要 https 地址；不要把 `transfer-file` 当作免费图床或给其他项目托管素材。
