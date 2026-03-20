# SG Event Explorer 🇸🇬

An OpenClaw skill that helps you discover the latest events, exhibitions, food, and deals in Singapore. No more wondering "where to go this weekend".

一个 OpenClaw skill，帮你发现新加坡最新的活动、展览、美食和优惠。不再纠结"周末去哪玩"。

## Features / 功能

- **Quick Recommendations** — Ask "what's fun this weekend?" and get 3-5 curated picks with location, time, and price
- **Full Report** — Say "活动报告" for a comprehensive report with TOP 3 picks + categorized listings
- **Scheduled Digests** — Set up daily or weekly auto-push via WhatsApp, Telegram, Feishu, or any channel
- **Multi-platform** — Works across WhatsApp, Telegram, Discord, Feishu, and all OpenClaw-supported channels

## Activity Categories / 覆盖的活动类型

🎭 Social & Meetups | 🏛 Museums & Exhibitions | 🌿 Nature & Outdoors | 🎢 Theme Parks & Attractions
🎉 Festivals | 🤖 AI & Tech (incl. Luma events) | 🍜 Food | 💰 Deals & Promos

## Sources / 信息源

Covers 30+ sources, including:
- **Official**: VisitSingapore, Esplanade, NParks, museums
- **English media**: TimeOut SG, HoneyCombers, TheSmartLocal, Little Day Out
- **Chinese media**: 新加坡眼, Xiaohongshu (小红书), Lianhe Zaobao
- **Event platforms**: Luma, Eventbrite, Meetup, Peatix, SISTIC
- **Deals**: SINGPromos, Klook
- **Food**: Eatbook, Burpple, Seth Lui

Full source list: [`references/sources.md`](references/sources.md)

## Installation / 安装

### OpenClaw

```bash
# Clone to OpenClaw skills directory
git clone https://github.com/mayimian123/sg-event ~/.openclaw/workspace/skills/sg-event
```

### Claude Code (also compatible)

```bash
git clone https://github.com/mayimian123/sg-event ~/.claude/skills/sg-event
```

## Usage / 使用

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

## Configuration / 配置说明

Auto-guided on first use, saved to `config.json` (not uploaded to GitHub):

| Setting | Options |
|---------|---------|
| Language | 中文 / English / Bilingual |
| Interests | Multi-select, 8 categories |
| Scheduled reports | Daily / Weekly (with time selection) |
