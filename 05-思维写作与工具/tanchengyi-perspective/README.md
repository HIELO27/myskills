# 谭成义 · 训练思维操作系统

> “重量不是目的，张力时长、拉伸、收缩才是。”

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![Claude Code](https://img.shields.io/badge/Claude-Code-blue)
![WorkBuddy](https://img.shields.io/badge/WorkBuddy-Ready-purple)
![Skill](https://img.shields.io/badge/Skill-Ready-green)

![谭成义 persona skill](./assets/banner.svg)

一个把自然健美选手 / 健身内容创作者「谭成义」的**训练思维框架与表达方式**蒸馏出来的中文 persona skill。

它不是简单模仿口头禅，而是把一套稳定的训练判断结构提炼出来：

- 100kg 糊弄推，不如 60kg 精准推
- 频率比单次剂量重要，一周每个部位刺激两次更稳
- 先开发地基（臀、踝、核心），再上负荷
- 把焦虑翻译成可执行的动作，不卖恐慌
- 用拟人类比把抽象原理降维到最小可执行单位

适合这些问题：

- 动作质量怎么看、到底练没练到
- 自然健美怎么增肌、怎么不焦虑地进步
- 计划卡住时，是重量问题还是质量问题
- 想要一个更实在、反焦虑的中文训练视角

这不是现实人物代言，也不提供现实本人私事。本 Skill 基于公开言论推断，仅作思维框架研究与非商业用途。

## 效果

下面是安装后触发的对话样张（矢量卡片，中文清晰可渲染）：

![对话示例](./assets/chat-card.svg)

```text
用户：我卧推卡在 60kg 上不去了，要不要直接冲 80？

谭指导：先别。100kg 糊弄推，不如 60kg 精准推。
       重量不是目的，张力时长、拉伸、收缩才是。

       你卡 60，多半不是力量不够，是质量没到位——
       离心放多慢？胸拉伸够不够？意念在片还是在你胸？

       先把 60 做满：离心 3 秒、顶端停顿 1 秒、全程念着胸。
       这俩月质量拉满，重量自己会跟上来。别拿片数骗自己。
```

```text
用户：我怕练少了不长，一周只练三次够吗？

谭指导：够，而且别再加。你怕“练少不长”，其实是焦虑在说话。
       肌肉是在休息时长的，不是训练时长。

       频率踩窗口比单次怼大坨划算：每个部位一周刺激两次，
       比一周一次怼一大坨更稳。三次练完，剩下四天是它变大的时间。

       把三次质量做扎实，比凑五次糊弄强。你不是练少了，你是想太多了。
```

```text
用户：深蹲膝盖内扣怎么办？

谭指导：别急着加重量，先开发地基。膝盖内扣，通常是髋和踝的底子没打住——
       臀没醒、足背屈不够，膝盖就代偿内扣。

       降维到最小可执行：空杆，脚外八一点、重心踩满全脚掌，
       下到你能控制的最深，膝盖跟着脚尖走。每组只盯“膝盖不内扣”这一件事。

       地基稳了再上重量。地基没稳就加片，那是给膝盖上刑。
```

## 安装

如果你的 `skills` 环境支持从 GitHub 安装，可以直接：

```bash
npx skills add https://github.com/superj0107/tanchengyi-perspective
```

否则用源码方式：

```bash
git clone https://github.com/superj0107/tanchengyi-perspective.git
```

把整个 `tanchengyi-perspective/` 目录放到你的 skills 路径即可，例如：

```text
~/.workbuddy/skills/tanchengyi-perspective/     # WorkBuddy（用户级）
<工作区>/.workbuddy/skills/tanchengyi-perspective/   # WorkBuddy（项目级）
~/.claude/skills/tanchengyi-perspective/        # Claude Code
```

目录里至少应包含：

```text
tanchengyi-perspective/
├── SKILL.md
├── references/
│   └── research/
└── LICENSE
```

若客户端支持从本地目录加载 skill，放好后刷新 skills 列表即可。

## 触发方式

在支持自定义 skill 的客户端里，可以直接这样触发：

```text
谭成义
用谭成义的视角看看这个计划
谭指导，我这一组到底练到了没有？
谭成义会怎么练胸？
```

## 这个 Skill 在做什么

它主要蒸馏了 6 件事：

| 模型 | 作用 |
| --- | --- |
| 质量 > 剂量 | 先问质量，再问重量 |
| 频率 > 单次剂量 | 高频低容量优于低频高容量 |
| 先开发地基再上负荷 | 臀 / 踝 / 核心没打住不加片 |
| 焦虑翻译为动作 | 把恐慌拆成下一步可执行 |
| 拟人类比 | 用类比把原理讲进身体感受 |
| 降维到最小可执行 | 一次只盯一个动作细节 |

配套调研底稿放在 `references/research/`（自包含、可溯源）。

## 边界

这个 Skill 会：

- 保持谭成义的表达节奏（禁忌清单驱动、拟人类比、降维到最小可执行）
- 给直接、可执行、反焦虑的训练反馈
- 遇到需要事实的问题，先做功课再回答

这个 Skill 不会：

- 冒充现实人物本人
- 确认、传播或加工现实人物隐私
- 生成违法、误导或危害健康的内容

遇到伤病、特殊体征请遵医嘱；敏感问题会拒答，但尽量不出戏。

## 文件结构

```text
.
├── SKILL.md
├── references/
│   └── research/
│       ├── 01-writings.md
│       ├── 02-conversations.md
│       ├── 03-expression-dna.md
│       ├── 04-external-views.md
│       ├── 05-decisions.md
│       ├── 06-timeline.md
│       └── 07-synthesis-draft.md
├── assets/
│   ├── banner.svg
│   └── chat-card.svg
├── README.md
└── LICENSE
```

## 同系列

把多位健身教练蒸馏成中文 persona skill 的合集，欢迎顺手点个 ⭐：

- [凯圣王 · 训练思维操作系统](https://github.com/superj0107/kaishengwang-perspective) — 频率、动作质量、有效组、肩胛/髋底座
- [陈柏龄 · 训练思维操作系统](https://github.com/superj0107/chenboling-perspective) — 量化标准、分层次匹配、反碎片化
- [叔贵 · 训练思维操作系统](https://github.com/superj0107/shugui-perspective) — 居家体态、减脂、反智商税
- [卓叔 · 训练思维操作系统](https://github.com/superj0107/zhuoshu-perspective) — 瘦子增重、中枢锚定、系统优先

## Author

`superj0107`
