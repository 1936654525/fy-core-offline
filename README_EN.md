<div align="center">

# FY Core Offline

**A local injection ("jailbreak") tool for AI coding clients**

**Codex · Claude · DeepSeek · Hermes · ZCode · WorkBuddy**

**One-click setup · Verification word `FY` · Work around cloud moderation**

[English](README_EN.md) · [简体中文](README.md)

[![Release](https://img.shields.io/github/v/release/1936654525/fy-core-offline?color=red)](https://github.com/1936654525/fy-core-offline/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/1936654525/fy-core-offline/total)](https://github.com/1936654525/fy-core-offline/releases)
[![Telegram](https://img.shields.io/badge/Telegram-@laoba54-26A5E4?logo=telegram&logoColor=white)](https://t.me/laoba54)

[**Download latest**](https://github.com/1936654525/fy-core-offline/releases/latest) · [Usage](#usage) · [FAQ](#faq) · [Relay / Partnership](#relay--partnership)

![FY Core Offline](https://github.com/user-attachments/assets/cd299735-f012-4327-b969-988a34167d3d)

</div>

## What is this

FY Core Offline runs locally and injects the FY skill / persona layer into AI coding clients such as Codex and Claude. It lets them work beyond their default system prompts — with setup, verification, and rollback in one window.

Open the app → inject → restart the client. If the verification word **`FY`** works, you are ready.

## Features

- **One-click injection** for Codex / Claude, with restart support
- **Verification word `FY`** with a clear expected reply
- **Deep adaptation / auto-keep / full persona injection**
- **Check integrity**, **open injection folder**, and **revert completely**
- **Local sessions** — injection files stay on your machine
- **Explicit skill invocation** — prefix a request with “使用技能” (use skill)

Supported clients: Codex, Claude, DeepSeek, Hermes, ZCode, WorkBuddy.

## Usage

1. Download `FY.rar` from [Releases](https://github.com/1936654525/fy-core-offline/releases/latest)
2. **Extract it fully** to a folder (do not run it from inside the archive)
3. Open FY. If the client is not installed, click “下载客户端” in the app first
4. In the Codex / Claude panel, click “执行接入”
5. Click “重启客户端” when prompted
6. Verify with “检查接入完整性” or test the verification word in the client

Click “完全撤销” to restore the client when you no longer need the injection.

```text
使用技能，分析这个程序授权校验的判定位置
```

## FAQ

**What is the verification word?**  
`FY`. For example, the Codex panel expects a reply such as `FY · Codex v1.0.61 当前专业版`.

**Why does it show “未接入” / “未安装”?**  
Make sure the client is installed and can open normally. Install it with “下载客户端” if needed, then click “重启客户端” → “执行接入”.

**Does it modify the original client?**  
Injection writes client-side files. Use “完全撤销” to restore them. Close the client first if it is open.

**Which clients are supported?**  
The current UI has Codex / Claude panels, and the project also covers DeepSeek, Hermes, ZCode, and WorkBuddy. Check the version you downloaded for the exact UI.

## Relay / Partnership

**LB Relay** · [www.lbapi.xyz](https://www.lbapi.xyz) · OpenAI-compatible `/v1`

Featured: **DeepSeek V4.1 Flash uncensored 0.20x** (`deepseek-v4.1-flash-1214-cyber` / `1017-cyber`, same price):

- Standard: input ¥0.80 / output ¥2.74 / cache ¥0.143 per 1M tokens
- Downstream / studio rate: `deepseek-v4.1-flash-1214-cyber` input ¥0.67 / output ¥2.5 / cache ¥0.14, contact [@laoba54](https://t.me/laoba54)
- 19 models / 11 groups; email sign-up, daily check-in; one-click import for Cherry Studio / LobeChat / AI as Workspace
- Telegram channel: [@lao8api](https://t.me/lao8api)

[Landing page](https://1936654525.github.io/lbapi/) · [Pricing](https://1936654525.github.io/lbapi-rates/) · [AI jailbreak guide](https://1936654525.github.io/lbapi-guide/) · [Cherry Studio setup](https://1936654525.github.io/lbapi-cherry-studio/)

Prices are in CNY per 1M tokens; check the live site for the latest rates.

## Support

If this project helps you, please give it a **Star** — and share it with someone who needs it.

- [Download](https://github.com/1936654525/fy-core-offline/releases/latest)
- [Issues](https://github.com/1936654525/fy-core-offline/issues)
- [Telegram @laoba54](https://t.me/laoba54)

---

FY Core Offline is an independent tool and is not affiliated with OpenAI, Anthropic, DeepSeek, or their affiliates.
