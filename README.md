# SG Event Explorer 🇸🇬

[English](#english) · [中文](#中文)

<a id="english"></a>

An OpenClaw skill that helps you discover the latest events, exhibitions, food, and deals in Singapore. No more wondering "where to go this weekend".

## Features

- **Quick Recommendations** — Ask "what's fun this weekend?" and get 3-5 curated picks with location, time, and price
- **Full Report** — Say "活动报告" for a comprehensive report with TOP 3 picks + categorized listings
- **Scheduled Digests** — Set up daily or weekly auto-push via WhatsApp, Telegram, Feishu, or any channel
- **Multi-platform** — Works across WhatsApp, Telegram, Discord, Feishu, and all OpenClaw-supported channels

## Activity Categories

🎭 Social & Meetups | 🏛 Museums & Exhibitions | 🌿 Nature & Outdoors | 🎢 Theme Parks & Attractions
🎉 Festivals | 🤖 AI & Tech (incl. Luma events) | 🍜 Food | 💰 Deals & Promos

## Sources

Covers 30+ sources, including:
- **Official**: VisitSingapore, Esplanade, NParks, museums
- **English media**: TimeOut SG, HoneyCombers, TheSmartLocal, Little Day Out
- **Chinese media**: 新加坡眼, Xiaohongshu (小红书), Lianhe Zaobao
- **Event platforms**: Luma, Eventbrite, Meetup, Peatix, SISTIC
- **Deals**: SINGPromos, Klook
- **Food**: Eatbook, Burpple, Seth Lui

Full source list: [`references/sources.md`](references/sources.md)

## Installation

### OpenClaw

```bash
# Clone to OpenClaw skills directory
git clone https://github.com/mayimian123/sg-event ~/.openclaw/workspace/skills/sg-event
```

### Claude Code (also compatible)

```bash
git clone https://github.com/mayimian123/sg-event ~/.claude/skills/sg-event
```

## Usage

Send a message to your OpenClaw agent on any channel:

```
这周末新加坡有什么好玩的？
```

First-time use will guide you through configuration (language, interests, scheduled reports).

**Trigger phrases:**
- `这周末有什么活动？`
- `新加坡有什么展览？`
- `帮我找薅羊毛的机会`
- `给我出一份活动报告`
- `Singapore events this weekend`
- `what to do in SG this week?`

## File Structure

```
sg-event/
├── SKILL.md              # Main skill file
└── references/
    └── sources.md        # 30+ Singapore event sources by category
```

## Configuration

Auto-guided on first use, saved to `config.json` (not uploaded to GitHub):

| Setting | Options |
|---------|---------|
| Language | 中文 / English / Bilingual |
| Interests | Multi-select, 8 categories |
| Scheduled reports | Daily / Weekly (with time selection) |

---

<a id="中文"></a>

## 中文

一个 OpenClaw Skill，帮助你发现新加坡最新的活动、展览、美食和优惠。不再纠结“周末去哪玩”。

## 功能

- **快速推荐** — 问“这周末有什么好玩的？”，即可获得 3–5 个精选推荐，并附上地点、时间和价格
- **完整报告** — 说“活动报告”，即可获得包含 TOP 3 推荐和分类列表的完整报告
- **定时摘要** — 通过 WhatsApp、Telegram、飞书或任意渠道设置每日或每周自动推送
- **多平台支持** — 可在 WhatsApp、Telegram、Discord、飞书及所有 OpenClaw 支持的渠道中使用

## 活动类型

🎭 社交与聚会 | 🏛 博物馆与展览 | 🌿 自然与户外 | 🎢 主题乐园与景点
🎉 节庆活动 | 🤖 AI 与科技（包括 Luma 活动） | 🍜 美食 | 💰 优惠与促销

## 信息源

覆盖 30 多个信息源，包括：
- **官方渠道**：VisitSingapore、Esplanade、NParks、各博物馆
- **英文媒体**：TimeOut SG、HoneyCombers、TheSmartLocal、Little Day Out
- **中文媒体**：新加坡眼、小红书、联合早报
- **活动平台**：Luma、Eventbrite、Meetup、Peatix、SISTIC
- **优惠信息**：SINGPromos、Klook
- **美食信息**：Eatbook、Burpple、Seth Lui

完整信息源列表：[`references/sources.md`](references/sources.md)

## 安装

### OpenClaw

```bash
# Clone to OpenClaw skills directory
git clone https://github.com/mayimian123/sg-event ~/.openclaw/workspace/skills/sg-event
```

### Claude Code（同样兼容）

```bash
git clone https://github.com/mayimian123/sg-event ~/.claude/skills/sg-event
```

## 使用方法

在任意渠道向你的 OpenClaw 智能体发送消息：

```
这周末新加坡有什么好玩的？
```

首次使用时，系统会引导你完成语言、兴趣和定时报告配置。

**触发语示例：**
- `这周末有什么活动？`
- `新加坡有什么展览？`
- `帮我找薅羊毛的机会`
- `给我出一份活动报告`
- `Singapore events this weekend`
- `what to do in SG this week?`

## 文件结构

```
sg-event/
├── SKILL.md              # Main skill file
└── references/
    └── sources.md        # 30+ Singapore event sources by category
```

## 配置说明

首次使用时自动引导配置，并保存至 `config.json`（不会上传到 GitHub）：

| 设置项 | 可选项 |
|---------|---------|
| 语言 | 中文 / English / 双语 |
| 兴趣 | 8 个类别，可多选 |
| 定时报告 | 每日 / 每周（可选择时间） |
