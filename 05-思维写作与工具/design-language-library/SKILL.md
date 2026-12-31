---
name: design-language-library
version: "1.1.0"
display_name: 设计语言库
display_name_en: Design Language Library
description: A skill that bundles 84 global brand DESIGN.md references so AI can generate UI strictly matching a brand's visual language.
description_zh: 内置 84 个大牌官网设计规范的参考库，让 AI 在生成页面/组件时严格遵循目标品牌的配色、字体、间距与组件风格。当你要做风格统一、贴近大厂视觉的 UI 时调用：先通过「设计语言索引.md」按分类定位品牌（Stripe/Apple/Linear/Vercel 等），再读取该品牌的 DESIGN.md 作为唯一视觉依据——颜色、字体、间距、圆角、组件样式全部严格照此落地，绝不凭印象乱配色；库内缺失则如实告知并给替代建议，不编造规范。适用于所有需要对齐知名产品视觉风格的前端页面、落地页、组件库、海报与演示稿。
description_en: Bundles 84 global brand design-system references (DESIGN.md) so AI can generate pages/components strictly following a target brand's visual language. On invocation, locate the brand via the built-in index, read its DESIGN.md as the single source of truth (colors, typography, spacing, radius, components), and produce on-brand UI without guessing. If a brand is missing, say so and suggest a close alternative—never fabricate specs. Works offline, no API key.
author: VoltAgent
license: MIT
allowed-tools:
  - Read
  - Grep
  - Glob
  - Bash
  - Write
---

# 设计语言库（Design Language Library）

> 当你需要「按某个知名品牌的视觉风格做 UI」时调用本技能。库内含 **84 个**全球大牌官网的 `DESIGN.md` 设计规范（纯 Markdown，AI 直接可读），覆盖 AI/LLM、开发工具、金融科技、汽车、媒体、电商、SaaS 等分类。来源：`VoltAgent/awesome-design-md`（MIT）。

## 何时使用
- 用户要求「仿 XX 官网风格」「按 XX 的设计语言做」「用 XX 的配色/字体做页面/组件」。
- 需要为某品牌/产品快速套用成熟设计系统（色彩 token、字体栈、间距、圆角、阴影、组件样式、暗/亮主题）。
- 用户要做「风格对标」某竞品官网。

## 工作流程（务必按顺序）
1. **定位品牌**：先读本技能根目录的 `设计语言索引.md`，按分类或品牌名找到目标品牌及其 `design-md/<品牌>/DESIGN.md` 路径。
2. **读取规范**：用 Read 打开 `design-md/<品牌>/DESIGN.md`，完整理解其：色彩 token、字体栈、间距体系、圆角、阴影、按钮/卡片/输入框等组件规范、暗/亮主题差异。
3. **严格遵循生成**：按该规范产出 HTML/CSS/组件代码，不擅自更换品牌主色、字体或圆角；若规范指定暗色优先则以暗色为基底。
4. **缺失处理**：若目标品牌不在索引中，明确告知用户「库中暂无该品牌」，并建议用户提供该品牌的 `DESIGN.md` 或参考风格最接近的已有品牌。

## 目录结构
- `设计语言索引.md` — 84 品牌分类索引（含一句话风格 + 本地路径），AI 首选入口。
- `design-md/<品牌>/DESIGN.md` — 单个品牌完整设计规范（配色、字体、间距、组件、主题）。
- `design-md/<品牌>/README.md` — 该品牌来源说明（可选参考）。

## 示例调用
- 「按 Stripe 的设计语言做一个支付卡片组件」
- 「仿 Apple 官网风格落地一个产品介绍页」
- 「用 Linear 的极简风格搭一个后台管理界面」

## 触发词
设计语言 / 按 XX 风格做 / 仿 Apple 视觉 / 用 Stripe 的规范 / 大厂 UI 参考 / DESIGN.md / 品牌视觉规范 / 风格对标竞品

## 注意
- 仅作**风格参考**，不要复制品牌 logo / 商标资产；产出物应合规使用。
- 规范以 `DESIGN.md` 为准；如确需微调，先向用户说明偏离点再改动。
- 索引与 DESIGN.md 中的品牌文件夹名即为读取路径（如 `design-md/stripe/DESIGN.md`）。
- 本技能仅供风格参考，完整法律条款与商标/版权合规要求见随包 `法律免责声明.md`，产出物须自行确保合规。
