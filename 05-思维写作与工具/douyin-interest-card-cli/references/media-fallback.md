# 配乐与生图

仅处理当前兴趣卡确实需要的素材。上传或审核失败时报告原因，不能借生成绕过审核。下述兜底每次只发一条单任务 `reply`，不夹带工程初始化、配置、校验或发布。超时先查原任务，不重复发送。

## A6 配乐（BGM）

1. 本地作曲或使用创作者提供的合规音频。把文件放在工程的 `.tmp/` 中，执行 `interest-card-cli transfer-file .tmp/bgm.mp3 --json`，将 `data.url` 写入 `feed/feed-card.json` 的 `BgMusicUrl`。
2. 无需定制时，从随包的 `douyin-interest-card-generate/references/opencard/bgm-catalog.json` 按 `summary` 和 `tags` 选曲，原样写入该曲的 `url`。前两种方式都不调用云端 Agent。
3. 仅在必须定制 AI 纯器乐、本地无作曲工具且没有可用音频时，按同目录 `bgm-pe.md` 编译 PE，执行 `interest-card-cli reply "仅生成一首纯器乐，无歌词。<PE>。禁止改代码或文件、调用 done、启动或重启开发服务。仅返回已审核的 HTTPS 音乐地址。" --purpose media --json`。本地回填地址。失败则回退到 `bgm-catalog.json` 并告知创作者。

## A7 普通图片与图标

1. 优先本地生图或使用创作者提供的合规图片。执行 `interest-card-cli transfer-file .tmp/icon.png --json`。合规方形图标通过审核后自动获得本工程的图标凭据，用 `interest-card-cli publish config --icon "<data.url>" --json` 保存。普通图片由本地回填。
2. 仅在素材确实缺失且没有本地生图工具时，执行 `interest-card-cli reply "只生成一张<画面、比例、用途>，禁止改代码或文件、调用 done、启动或重启开发服务。只返回审核通过的 HTTPS 图片地址。" --purpose media --json`。仅生成方形图标时，可追加“允许调用 microapp_save_data_info 只保存 appIcon 并读回，返回读回值”。本地再用 `publish config --json` 核对。
