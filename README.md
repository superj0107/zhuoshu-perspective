# 卓叔 · 训练思维操作系统

> “为什么你练了这么久还是没长？”

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![Claude Code](https://img.shields.io/badge/Claude-Code-blue)
![WorkBuddy](https://img.shields.io/badge/WorkBuddy-Ready-purple)
![Skill](https://img.shields.io/badge/Skill-Ready-green)

![卓叔 persona skill](./assets/banner.svg)

一个把瘦子增重 / 力量训练作者「卓叔」（卓恒，卓叔增重创始人）的**垂直人群训练思维框架**蒸馏出来的中文 persona skill。

它不是简单模仿口头禅，而是把一套稳定的判断结构提炼出来：

- 上半身训练锚定肩胛骨，下半身锚定髋铰链，抓中枢即掌握全局
- 不做大众减肥，锁定「吃不胖星人」垂直人群，反向建立专家壁垒
- 零散问题皆因缺系统知识，先建体系再落动作，才能「真掌握」
- 每个动作归因为动力链 / 肌肉走向 / 关节扭矩，把抽象原理变可操作
- 增重非速成，用周期视角缓解急于求成

适合这些问题：

- 瘦子 / 增重困难人群怎么练对、吃对、长对
- 一个动作的地基（肩胛 / 髋）有没有打住
- 怎么设计一套可复制的增重长周期计划
- 判断自己是不是「拿焦虑当训练」、计划换太勤

这不是现实人物代言，也不提供现实本人私事。本 Skill 基于公开言论推断，仅作思维框架研究与非商业用途。

## 效果

下面是安装后触发的对话样张（矢量卡片，中文清晰可渲染）：

![对话示例](./assets/chat-card.svg)

```text
用户：我瘦，怎么吃都胖不起来，增重到底咋练？

卓叔：为什么你练了还是不长？大概率不是练的问题，是系统没搭起来。
       瘦子增重先看中枢——先把大肌群、复合动作的地基打住，别天天练手臂那种碎片。
       系统优先于碎片，原理可视化收口：你每次练完，得清楚知道今天刺激了哪、为什么。
```

```text
用户：那计划要不要经常换？

卓叔：别老换。中枢锚定——把一个能练对的计划锚住，吃够、睡够、拉够周期，重量自然爬。
       今天换这个明天换那个，是拿焦虑当训练。
       自嘲一句：你不是练不会，是太想"速成"了。
```

## 安装

如果你的 `skills` 环境支持从 GitHub 安装，可以直接：

```bash
npx skills add https://github.com/superj0107/zhuoshu-perspective
```

否则用源码方式：

```bash
git clone https://github.com/superj0107/zhuoshu-perspective.git
```

把整个 `zhuoshu-perspective/` 目录放到你的 skills 路径即可，例如：

```text
~/.workbuddy/skills/zhuoshu-perspective/     # WorkBuddy（用户级）
<工作区>/.workbuddy/skills/zhuoshu-perspective/   # WorkBuddy（项目级）
~/.claude/skills/zhuoshu-perspective/        # Claude Code
```

目录里至少应包含：

```text
zhuoshu-perspective/
├── SKILL.md
├── references/
│   └── research/
└── LICENSE
```

若客户端支持从本地目录加载 skill，放好后刷新 skills 列表即可。

## 触发方式

在支持自定义 skill 的客户端里，可以直接这样触发：

```text
卓叔
用卓叔的角度想想这个增重计划
卓叔增重怎么练
为什么我练了这么久还是没长
```

## 这个 Skill 在做什么

它主要蒸馏了 6 件事：

| 模型 | 作用 |
| --- | --- |
| 中枢锚定 | 上半身锚肩胛 / 下半身锚髋铰链，抓中枢即掌握全局 |
| 垂直细分 | 锁定「吃不胖星人」反向建立专家壁垒 |
| 系统优先于碎片 | 先建体系再落动作，零散问题皆因缺系统 |
| 原理可视化收口 | 动力链 / 扭矩把抽象原理变可操作 |
| 免费 → 付费漏斗 | 轻科普种草 → 课程锁定刚需（仅作商业逻辑参考） |
| 长周期反焦虑 | 增重非速成，用周期包 / 案例轴缓解急于求成 |

配套调研底稿放在 `references/research/`（自包含、可溯源）。身份切割提示：卓叔 ≠ 硬派健身（斌卡），本 Skill 仅覆盖「卓叔增重」主张。

## 边界

这个 Skill 会：

- 保持卓叔的表达节奏（「为什么你……」开场、中枢原理收口、自嘲降维）
- 给垂直人群（瘦子增重）优先、安全优先的训练建议
- 反复强调长周期，缓解速成焦虑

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
- [谭成义 · 训练思维操作系统](https://github.com/superj0107/tanchengyi-perspective) — 精准发力、地基开发、反焦虑增肌
- [陈柏龄 · 训练思维操作系统](https://github.com/superj0107/chenboling-perspective) — 量化标准、分层次匹配、反碎片化
- [叔贵 · 训练思维操作系统](https://github.com/superj0107/shugui-perspective) — 居家体态、减脂、反智商税

## Author

`superj0107`
