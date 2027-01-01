# 发布、审核与运营数据

当前外场统一按「个人页作品」发布，采用**本地优先闭环**：
- **封面制作**优先用本地模型生图，配合 `interest-card-cli cover` 做布局、扩画和审图。仅在本地模型没有生图能力时，执行 `interest-card-cli cover generate --local --prompt "<画面描述>" --json` 调用远程 MixGo。MixGo 不可用时用真实预览截图兜底。看图通过后再执行 `cover save` 送审保存。
- **发布预检**：`interest-card-cli precheck --json` 在沙箱完成确定性预检并由服务端签发 24 小时摘要绑定凭证（零云端 Agent 消耗、免 60 秒倒计时）；
- **首次发布 / 删后重建**：`interest-card-cli publish submit` 生成一次性一键确认链接（`?cli_publish=<code>`），创作者在已登录创作者中心的浏览器中**点一次「确认发布」**完成抖音投稿与安全验证后即自动送审；
- **二次编辑更新**：拿到关联作品后，后续所有迭代改完 `push` → `precheck` → `publish submit` **全程纯终端直发**，无需再打开网页。

不要通过修改 `cardType` 绕过作品适配。在已拉取的工程目录里执行命令，或对支持指定项目的命令加 `--project "<项目 ID 或链接>"`。都加 `--json`。

只取分享码或查运营数据时，跳过发布流程。只有作品名时先用 `interest-card-cli list --keyword "<作品名>" --json` 查找唯一同名项目，再将其 `id` 传给 `--project`，不要传作品名。重名或无法确定时请创作者确认。

## 发布资料维护、预检与提审

1. **准备代码与封面**：本地改动先 `push --json`，`verify --json` 通过，并已看过浏览器截图；**仅首次发布或原作品被删除重建且无在审版本时（`publish config --json` 中 `data.coverEditable === true`）**按 `SKILL.md`「个人页作品 → 封面」运行 `interest-card-cli cover` 生成并 `cover save` 过审 1080×1920 封面（过审地址自动缓存于 `.dycard/cover-state.json`、同步至沙箱并回写 `publish config` 封面字段）。**首次发布后封面锁定不可修改**（`data.coverEditable === false`），二次编辑直接沿用原封面，不要再执行 `cover` 或传 `--cover-url`。
2. **维护发布资料**：`interest-card-cli publish config --json` 读当前发布信息（标题、描述、可见范围、封面、`coverEditable`、`workStatus`、图标）。
   - 标题（1 到 20 个字符）、描述（1 到 120 字）或可见范围（`--visibility public|private`）要改时：`publish config --name "<标题>" --summary "<描述>" --visibility public|private --json`，只传要改的项。不再支持 `--scenes`。
   - 注意：`--visibility` 仅控制兴趣卡分发场景，不会修改抖音 App 上已有原作品本身的隐私可见性；首次发布后封面锁定不可修改，二次编辑自动沿用原持久化封面。
   - 图标和搜索词按 `basic-info.md` 用 `publish config --icon <url> --search-alias <别名> --search-tag <标签>` 保存并回读。
3. **运行本地预检**：在目标代码已 `push` 且无未推送本地改动后，执行 `interest-card-cli precheck --json`（默认超时 660 秒），按失败类型分层恢复：
   - `ok: true` 且 `data.precheckReceipt.directEligible` 为 `true`：已签发当前 commit 与发布物料摘要绑定的过检凭证，随后可用 `publish submit` 直接提交；若同时返回 `data.skippedLegacyRules`（如旧模板沙箱跳过 `database.migration` 或 `precheck`），仍直接进入 `publish submit`，并在最终汇报中向创作者如实说明已跳过的旧沙箱检查项。
   - `ok: true` 但 `data.precheckReceipt.pendingCloudRules` 非空（如 `["database.migration"]`）：脚本项已过，但含脚本无法核对的规则（如数据库迁移）；先自行核对本次的表结构变更（没有变更，或变更已在 DEV 验证过），确认无误后提交时传 `--skip-check`。
   - `ok: false` 且 `error.code === "CARD_PRECHECK_DIRTY_SANDBOX"`：沙箱存在未提交的真实源码改动（清单见 `error.details.dirtyFiles`），服务端不会签发凭证。若只有 `package.json` / `pnpm-lock.yaml` 变动，CLI 已自动提交沙箱版本并重跑一次（结果见 `dependencySync`，`pulled` 是同步回本地的文件），仍返回本错误说明自动处理未成功或沙箱再次变动。先排查对应改动，在本地执行 `interest-card-cli push --message "同步沙箱改动" --json` 落定沙箱干净提交后重跑 `precheck`，**不要直接转 `--cloud-check`**。
   - `ok: false` 且 `error.code === "CARD_PRECHECK_FAILED"`：按 `data.report` 中失败规则直接由本地模型修改代码 → `push` → 重跑 `precheck`，**不要因为脚本失败改用 `--skip-check`**。
4. **发布前检查**：`interest-card-cli publish check --json` 做提交前核验（可指定 `--code-version V<n>`），不会提交。`checks` 与 `blockingReasons` 已与 `publish submit` 统一口径（含 `precheck` 凭证、版本与物料摘要一致性校验）。按返回字段分流：
   - `data.publishChannel === "direct_cli"`（`data.canSubmit === true`）：二次编辑就绪，直接执行 `interest-card-cli publish submit --json`。
   - `data.publishChannel === "confirm_modal"`（`data.canConfirm === true`，`work_item` 为 `severity: "info"` 而非报错）：首次发布或原作品被删重建就绪，确保已通过 `cover save` 备好封面和 `precheck` 后，执行 `interest-card-cli publish submit --json` 生成一键确认链接。
   - `data.publishChannel === "blocked"`：按 `data.checks` 里 `ok: false` 且 `severity !== "info"` 的项逐项修复（含 `precheck`、`work_adapted`、`work_music`、`local_synced`、`app_config`、`feed_card`、`feed_assets`、`app_icon_asset`、`work_cover_asset`、`work_item`、`version_stage`、`publish_task`）。
5. **提交发布**：`interest-card-cli publish submit [--code-version V<n>|<hash>] [--visibility public|private] [--cover-url <url>] [--wait] [--skip-check] --json`：
   - **首次发布 / 原作品删除重建（一键浏览器确认）**：
     - 命令立刻返回 `data.status === "awaiting_confirmation"`，包含 `data.confirmId`、`data.confirmUrl` 与中文 `data.userMessage`。
     - **Agent 编排规范（与 `login` 相同）**：
       - 把 `data.userMessage` **一字不改地**作为本轮最终回复发给创作者（必须包含以 `https://creator.douyin.com/` 开头的完整确认链接，并提醒「点一次确认后，后续修改直接告诉我即可纯终端发布」）。
       - 若你的命令工具支持后台执行并在退出时自动叫醒你：先在后台启动 `interest-card-cli publish submit --confirm-id <data.confirmId> --wait --json`，然后立刻以 `data.userMessage` 结束本轮；待创作者点完确认后自动收口。
       - 否则直接以 `data.userMessage` 结束本轮，待创作者回复确认完成后，用 `interest-card-cli review status --json` 核实结果。
   - **二次编辑发布（纯终端）**：
     - 默认按服务端 `precheck` 凭证自动分流：命中有效凭证且 `directEligible === true` 时秒发（零云端 Agent、零 60 秒倒计时）。
     - 显式 `--skip-check`、指定历史版本 `--code-version`、或 commit 已带 `Publish-Check-Passed: true` 时走 `direct` 直发。
     - 预检及审核期间提醒创作者**不要删除原抖音作品**。
   - **关键错误码分流**：
     - `CARD_COVER_REQUIRED` / `CARD_COVER_NOT_APPROVED`：缺少过审 1080×1920 封面或已过期，先跑 `interest-card-cli cover` 闭环并 `cover save`。
     - `CARD_COVER_LOCKED_AFTER_PUBLISH`：作品已首次发布，封面发布后不支持修改（与创作者中心网页端一致）；二次编辑无需重做封面、也不要传 `--cover-url`，直接沿用原封面继续 `precheck` → `publish submit`。仅原抖音作品被删除后重建时可更换封面。
     - `CARD_PRECHECK_REQUIRED`：预检凭证缺失、过期或与目标提交及提审物料不匹配，运行 `interest-card-cli precheck --json` 重新签发凭证，通过后重试 `publish submit`。
     - `CARD_CLOUD_CHECK_REQUIRED`：存在脚本无法核对的规则（如 `database.migration`），自行核对本次的表结构变更，确认无误后运行 `publish submit --skip-check`。
     - `CARD_PUBLISH_CONFIRM_CANCELLED` / `CARD_PUBLISH_CONFIRM_EXPIRED`：创作者取消确认或链接 10 分钟过期，重新执行 `publish submit --json` 拿新链接。
     - `CARD_WORK_NON_COMPLIANT`：原抖音作品不合规，禁止发布（网页端同样禁止，不要引导切网页）。
     - `CARD_WORK_NOT_ADAPTED`：工作区或目标版本未适配个人页作品，先按 `SKILL.md`「个人页作品 → 升级的本地执行方式」完成升级。
     - `CARD_WORK_MUSIC_MISSING` / `CARD_WORK_MUSIC_IMPORT_FAILED`：目标版本缺少合规 BGM 或转码导入失败，补齐 BGM 并 `push` 或稍后重试。
     - `CARD_WORK_LEGACY_CONFIRM_REQUIRED` / `CARD_PUBLISH_STATE_SYNCING` / `CARD_VERSION_IN_FLIGHT` / `CARD_PUBLISH_TASK_IN_FLIGHT`：按 `error.details.hint` 处理。
     - `CARD_CLI_PUBLISH_CONFIRM_DISABLED` / `CARD_PUBLISH_WEB_ONLY` / `CARD_WORK_DELETED_RECREATE_ON_WEB`：一键确认开关关闭时的降级兜底，把 `error.details.projectUrl` 发给创作者去网页完成。
     - 其他错误（`CARD_APP_ID_UNAVAILABLE`、`CARD_PROJECT_FORBIDDEN`、`CARD_RATE_LIMITED`、`CARD_CHANNEL_BUSY`、`HTTP_ERROR` 等）按 `error.code` 和 `error.details.hint` 处理。`HTTP_ERROR` 遇到超时/断网时隔几秒同一命令最多重试一次；仍失败时附上 `error.details.xTtLogid` 告知创作者稍后再试。

## 审核进度与撤回

- `interest-card-cli review status --json`：最近的提交记录。`data.versions[0]` 是最新一次，`status` 为 `auditing`、`saving` 时还在进行（`data.inFlight` 为 `true`）。向创作者报版本号时用 `codeVersion`（沙箱里的代码版本，如 V24，和 `publish submit --code-version` 一致）；为空时用 `showVersion`，再为空才用 `publishVersion`（平台内部的发布序号，如 V1.0.7，不是代码版本）；`versionId` 只用于 `review withdraw --version-id`。每个版本里：`audit.scenes[]` 是各场景的审核结果、原因 `reasons` 和证据 `media`；`audit.baseIssues[]` 是没通过的名称（`name`）、图标（`icon`）、简介（`summary`）或 AIGC 审核（`aigc`）；`failDetail` 是整个版本的失败原因。没有对应问题时这些字段不出现。`audit.scenes` 只列这个版本提交了的场景。
- `data.onlineVersion` 只表示最近一次发布成功的版本，**不代表现在还在线**，卡片被下线后它也还在，不要据此说「线上正常」。
- 线上问题看 `data.onlineIssue`，与创作者中心网页的「线上问题」提示一致：有值时把 `reasons` 原样、`images` 链接一并告诉创作者，改好后重新走「发布」；`null` 表示网页当前没有这类提示，不要进一步推断成卡片在线；`data.onlineIssueUnavailable` 为 `true` 或没有 `onlineIssue` 字段表示没查到，如实说未知，请创作者打开 `data.projectUrl` 查看。平台只给这些内容，不要补充或猜测下线范围、时间和处置人。
- 审核被驳回时，把 `audit.scenes`、`audit.baseIssues` 和 `failDetail` 里的原因原样转述给创作者，相同的只说一次（有图片或视频链接一并给出）。代码和内容问题在本地改好、push、verify；名称、简介用 `publish config` 改；图标按 `references/basic-info.md` 处理。然后重新走「发布」。不要自己猜测驳回原因。
- 要等结果时用 `review status --watch --json`：默认每 15 秒查一次，状态不再变化或到 `--timeout`（默认 1800 秒）时退出；`data.watch.timedOut` 为 `true` 说明仍在审核。命令工具能把命令放后台并在结束时叫醒你时才放后台等，否则不要挂着等，告诉创作者稍后再查。
- 撤回只在创作者明确要求时做：`interest-card-cli review withdraw --reason "<原因>" --json`，默认撤回最新一次提交的版本，指定版本加 `--version-id <id>`（取自 `review status`）。`CARD_WITHDRAW_NOT_ALLOWED` 表示该版本已不在审核中；`CARD_WITHDRAW_QUOTA_EXCEEDED` 时告诉创作者今天暂时不能再撤回，明天再试，同样不提次数。刚提交后马上撤回常会返回 `CARD_CHANNEL_BUSY`，按上面「发布」第 5 步处理。

## 分享线上二维码

创作者要「线上二维码」「分享码」或想把已上线的作品发给朋友玩时，执行 `interest-card-cli publish share --json`。与创作者中心一致，优先分享最近上线版本关联的作品（`data.kind=work`）。作品不存在、状态不可用或无法核实时，分享该版本的线上卡片（`data.kind=card`）。按实际类型说明扫码会打开什么。开发中的 `preview` 码只用来真机调试，不要拿来分享。

- 成功时按 `SKILL.md` 的「交付二维码」直接展示 PNG。支持 Markdown 图片时用 `![分享码](实际绝对路径)`，将路径替换为 `data.qrImagePath`，并说明「使用抖音 App 扫描二维码」。`data.link` 是抖音内部跳转地址，除非创作者明确索要，否则不要贴出。`--output <文件|目录>` 可改 PNG 位置。
- 多张分享码可保存到同一目录，重名时 CLI 自动加序号。逐张标注项目名并展示各自返回的图片。显式指定 `--output` 文件名会覆盖同名文件，每张应使用不同文件名。
- `CARD_SHARE_UNAVAILABLE` 时把 `error.message` 原样告诉创作者，按 `error.details.reason` 处理：
  - `not_online`：说明上线后才能分享（审核中、预审通过都不算上线）。仅索要分享码时到此为止，不要自动送审或发布，也不要用预览码替代。
  - `card_restricted`：卡片当前在线上受限，原因看 `review status` 的 `data.onlineIssue`。
  - `status_unavailable`、`card_id_unavailable`：暂时查不到，请创作者稍后再试，或在 `error.details.projectUrl` 的网页上分享。不要自己拼链接。

## 运营数据

用 `interest-card-cli data metrics --json` 查询创作者中心的运营数据。在项目目录外可加 `--project <项目 ID 或链接>`。

- 默认优先展示已发布的个人作品。用 `--type post` 查个人作品，或 `--type promotion` 查推广卡片。推广卡片可加 `--channel all|feed|search|sidebar` 选择全部、推荐、搜索或侧边栏。以返回的 `data.view` 和 `data.entrance` 为准。`data.published=false` 表示所选类型暂无发布记录。
- `data.today` 单列北京时间今天的数据，按最新小时累计值展示。个人作品展示最新作品的新增播放、收藏和吸粉。推广卡片还有新增互动量和有互动人均停留时长。新发作品与项目的对应关系次日更新，首日显示 0 时应说明可能有延迟。
- `data.metrics` 默认统计截至昨天的 7 个完整自然日。可用 `--range 1d|7d|30d|180d`，或用 `--start 2026-11-01 --end 2026-11-30` 选择最近 180 个完整自然日内的时段，首尾都含，省略结束日期时截至昨天。按返回的 `startDate` 至 `endDate` 汇报。日期选项只影响日级统计。
- 仅在创作者要求逐日明细或趋势时加 `--trend`。可用 `--metrics play,collect` 按 `name` 筛选日级指标。以实际返回的 `title` 和 `value` 汇报，日级统计和逐日趋势中的 `ratio` 都乘 100 写成百分比，保留一位小数，`second` 是秒。不要用旧版曝光次数代替播放量。

### 回复格式

在回复正文中用 Markdown 表格展示运营数据，不要放进代码块或直接贴 JSON。标题写明已知的项目名和「个人作品」或「推广卡片」，推广卡片还要注明流量来源。按实际返回的指标展开下列表格，数值列右对齐。

**今日实时数据**（`todayDate`，北京时间）按 `data.today` 的顺序每项一列，数值只占一行。个人作品用下表，推广卡片按返回的指标增列。

| 新增播放量 | 新增收藏量 | 新增吸粉量 |
| ---: | ---: | ---: |
| {新增播放量} | {新增收藏量} | {新增吸粉量} |

**日级统计**（`startDate` 至 `endDate`，次日更新）按 `data.metrics` 的顺序每项一行。`group` 为 `visit`、`experience`、`social` 时，分类分别写「用户访问」「用户偏好」「用户互动」。

| 分类 | 指标 | 数值 | 环比 |
| --- | --- | ---: | ---: |
| {分类} | {指标名称} | {带单位的数值} | {环比} |

**逐日趋势**仅在创作者要求时另列一张表。首列为北京日期，后续每个指标一列。按各指标的 `trend[].day` 对齐，日期从早到晚排列。逐项读取 `trend[].value`，保留数字 `0` 和字符串 `"0"`，不要根据其他指标推断缺失。缺失的点标「暂无数据」。

- 尚未发布时只说明所选类型暂无发布记录。`todayUnavailable` 或 `dailyUnavailable` 为真时，在对应小节写「数据暂时不可用」。日级查询成功但 `data.empty=true` 时写「该时段暂无数据」。这些情况省略对应的空表，保留其他可用数据。
- 单项值为 `null` 或 `hasData=false` 时标「暂无数据」，真实的 0 照常展示。

### 日级指标与环比

| 日级指标 | 个人作品 | 推广卡片 |
| --- | --- | --- |
| `play` / `landing_users` | 播放量 / 跳转落地页用户数 | 同左 |
| `stay` | 平均停留时长 | 人均停留时长 |
| `interact` / `interact_stay` / `interact_rate` | 不适用 | 互动量 / 有互动人均停留时长 / 互动率 |
| `skip_2s_rate` / `dislike_rate` | 划走率 / 不感兴趣率 | 同左 |
| `share` / `collect` / `follow` | 分享量 / 收藏量 / 吸粉量 | 同左 |

环比取 `contrast`，与上一个等长时段比较。正负只表示涨跌，例如划走率上涨代表表现变差。环比为空或绝对值超过 1000% 时填「—」，在表下统一说明「上一时段没有或几乎没有数据，无法比较」。
