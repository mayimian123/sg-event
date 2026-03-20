# SG Event Explorer 🇸🇬

一个 Claude Code skill，帮你发现新加坡最新的活动、展览、美食和优惠。不再纠结"周末去哪玩"。

## 功能

- **快速推荐**：问"这周末有什么好玩的"，直接给你 3-5 个精选推荐，带地点/时间/价格
- **完整报告**：说"给我出一份活动报告"，按类别输出精选 TOP 3 + 分类列表
- **定时汇报**：配置每天或每周自动推送活动摘要
- **飞书文档**：可选同步到飞书文档

## 覆盖的活动类型

🎭 社交 & 聚会 | 🏛 博物馆 & 展览 | 🌿 自然 & 户外 | 🎢 主题乐园 & 景点
🎉 节日 & 庆典 | 🤖 AI & 科技（含 Luma 活动）| 🍜 美食 | 💰 薅羊毛 & 优惠

## 信息源

覆盖 30+ 个来源，包括：
- 官方：VisitSingapore、Esplanade、NParks、各大博物馆
- 英文媒体：TimeOut SG、HoneyCombers、TheSmartLocal、Little Day Out
- 中文媒体：新加坡眼、小红书、联合早报
- 活动平台：Luma、Eventbrite、Meetup、Peatix、SISTIC
- 优惠：SINGPromos、Klook
- 美食：Eatbook、Burpple、Seth Lui

完整来源列表见 [`references/sources.md`](references/sources.md)。

## 安装

将 `sg-event` 文件夹放入你的 Claude Code skills 目录：

```bash
# 克隆到 Claude skills 目录
git clone https://github.com/zarazhangrui/sg-event ~/.claude/skills/sg-event
```

## 使用

在 Claude Code 中直接说触发词：

```
这周末新加坡有什么好玩的？
```

首次使用会引导你完成配置（语言、兴趣、定时汇报、飞书）。

**触发词示例：**
- `这周末有什么活动？`
- `新加坡有什么展览？`
- `帮我找薅羊毛的机会`
- `给我出一份活动报告`
- `Singapore events this weekend`

## 文件结构

```
sg-event/
├── SKILL.md              # 主 skill 文件
└── references/
    └── sources.md        # 30+ 新加坡活动信息源（按类别）
```

## 配置说明

首次使用时自动引导配置，保存在 `~/.claude/skills/sg-event/config.json`（不上传到 GitHub）：

| 配置项 | 选项 |
|--------|------|
| 语言 | 中文 / English / 双语 |
| 兴趣标签 | 多选，8 个类别 |
| 定时汇报 | 每天 / 每周（可选时间）|
| 飞书文档 | 可选开启 |
