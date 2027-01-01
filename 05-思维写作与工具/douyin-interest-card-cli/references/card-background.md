# 兴趣卡背景图

准备一张 16:9 横图（PNG 或 JPEG，最大 10 MiB，建议 2560×1440）。画面铺满，避免文字、水印、界面元素和留白。可用创作者提供的图片，缺图时按 `media-fallback.md` 的 A7 准备横图。不要直接生成竖版底图或手工拼色块。

在已拉取的工程内执行 `interest-card-cli asset card-background .tmp/hero.jpg --json`。需要指定底色时加 `--base-color '#RRGGBB'`。CLI 用本地 Jimp 取色、拼接为 1440×2560 的 9:16 PNG 并校验，再通过 `transfer-file` 审核转存。无需先 `push`。

检查 `data.localPath` 的画面与下方按钮区，确认颜色平滑衔接。

底图同样须满足单图交付标准（≤ 1 MB、总像素 ≤ 8,847,360）。1440×2560 为本地生成尺寸，超限时服务端可等比缩小。写入配置前检查 `data.url` 对应的成品，确认符合交付标准且底部颜色仍平滑衔接。

把 `data.url` 写入 `feed/feed-card.json` 的 `CardBackgroundUrl`，把 `data.baseColor` 写入 `PrimaryColor`。不要再次转码上传。加 `--no-upload` 只生成本地预览，不能把本地路径写进配置。校验失败先检查原图，上传或审核失败时保留文件并报告原因。
