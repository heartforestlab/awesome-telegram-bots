<div align="center">

# Awesome Telegram Bots

**一份精心整理的开源 Telegram 机器人与开发资源清单**  
*A curated list of open-source Telegram bots, frameworks, and resources.*

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)](CONTRIBUTING.md)
[![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e1a63e154dd8e8829/media/badge.svg)](https://awesome.re)
[![Stars](https://img.shields.io/github/stars/heartforestlab/awesome-telegram-bots?style=social)](https://github.com/heartforestlab/awesome-telegram-bots/stargazers)

<p>⭐ 如果这份清单帮到了你，点个 <b>Star</b> 就是对我最大的鼓励！</p>
<p>⭐ If this list helps you, a <b>Star</b> is the best thank-you!</p>

[English](#english) · [简体中文](#简体中文)

</div>

---

<a name="english"></a>

## English

A hand-picked collection of **open-source Telegram bots, bot frameworks, client libraries, and useful tools** — organized by category to help you discover projects or build your own bot. Only repositories with publicly available source code are listed.

> Star counts are approximate snapshots collected in December 2026 and change over time. Please verify the latest numbers on GitHub.

### Contents

- [Official & Developer Tools](#official--developer-tools)
- [Bot Frameworks & Libraries](#bot-frameworks--libraries)
  - [Python](#python) · [Node.js / TypeScript](#nodejs--typescript) · [Go](#go) · [Java / Kotlin](#java--kotlin) · [PHP](#php) · [C# / .NET](#c--net) · [Other languages](#other-languages)
- [MTProto Client Libraries](#mtproto-client-libraries)
- [AI / LLM Bots](#ai--llm-bots)
- [Group Management Bots](#group-management-bots)
- [Utility & Productivity Bots](#utility--productivity-bots)
- [Media & Download Bots](#media--download-bots)
- [Storage & File Bots](#storage--file-bots)
- [Learning Resources & Starter Kits](#learning-resources--starter-kits)
- [Other Awesome Lists](#other-awesome-lists)
- [⭐ Support This Project](#-support-this-project--支持一下)

---

### Official & Developer Tools

- **[Telegram Bot API](https://core.telegram.org/bots/api)** — The official HTTP API documentation for building bots. ⭐ the starting point for everything.
- **[telegram-bot-api](https://github.com/tdlib/telegram-bot-api)** `C++` ⭐ 4.5k — Official local Bot API server from Telegram, for self-hosting and removing file-size limits.
- **[BotFather](https://t.me/BotFather)** — The official bot for creating and managing your bots and obtaining tokens.
- **[telegram-bot-api local server guide](https://core.telegram.org/bots/api#using-a-local-bot-api-server)** — Docs on running your own Bot API server.

### Bot Frameworks & Libraries

#### Python

- **[python-telegram-bot](https://github.com/python-telegram-bot/python-telegram-bot)** `Python` ⭐ 28k — "A wrapper you can't refuse." Mature, fully async, with extensive examples and great docs.
- **[pyTelegramBotAPI](https://github.com/eternnoir/pyTelegramBotAPI)** `Python` ⭐ 8.6k — Simple yet extensible synchronous/async Bot API implementation.
- **[aiogram](https://github.com/aiogram/aiogram)** `Python` ⭐ 6k — Modern, fully asynchronous framework built on asyncio, with routers, FSM, and i18n.
- **[Telethon](https://github.com/LonamiWebs/Telethon)** `Python` ⭐ 11.5k — Pure-Python MTProto client library (also usable for bots), powerful and widely used.
- **[Pyrogram](https://github.com/pyrogram/pyrogram)** `Python` ⭐ 4.6k — Elegant, async MTProto framework for user accounts and bots, type-hinted and fast (with TgCrypto).

#### Node.js / TypeScript

- **[telegraf](https://github.com/telegraf/telegraf)** `TypeScript` ⭐ 9.2k — Modern Telegram bot framework for Node.js with a middleware system and rich community.
- **[grammY](https://github.com/grammyjs/grammY)** `TypeScript` ⭐ 3.8k — The Telegram Bot Framework for Node.js and Deno; excellent docs, type-safe, rich plugin ecosystem.
- **[node-telegram-bot-api](https://github.com/yagop/node-telegram-bot-api)** `JavaScript` ⭐ 9.5k — Lightweight, promise-based Bot API library, one of the oldest and most popular.

#### Go

- **[go-telegram-bot-api](https://github.com/go-telegram-bot-api/telegram-bot-api)** `Go` ⭐ 4k — Full-featured Go bindings for the Telegram Bot API.
- **[telego](https://github.com/mymmrac/telego)** `Go` ⭐ 630 — Modern Go Bot API library with code-generated methods and a convenient handler/router API.

#### Java / Kotlin

- **[TelegramBots](https://github.com/rubenlagus/TelegramBots)** `Java` ⭐ 5.3k — Java library for creating Telegram bots with an event-based API.

#### PHP

- **[php-telegram-bot/core](https://github.com/php-telegram-bot/core)** `PHP` ⭐ 4k — Pure PHP Telegram Bot, fully extensible via plugins.
- **[Nutgram](https://github.com/nutgram/nutgram)** `PHP` ⭐ 750 — "The Telegram bot framework that doesn't drive you nuts." Modern, Laravel-friendly.

#### C# / .NET

- **[WTelegramClient](https://github.com/wiz0u/WTelegramClient)** `C#` ⭐ 1.2k — Telegram Client API (MTProto) library written 100% in C#/.NET.

#### Other languages

- **[botlib](https://github.com/antirez/botlib)** `C` ⭐ 1.4k — A Telegram bot framework in pure C by Redis creator antirez.
- **[TelegramBots (Ruby)](https://github.com/telegram-bot-rb/telegram-bot)** `Ruby` ⭐ 700 — Ruby wrapper for the Telegram Bot API.

### MTProto Client Libraries

Use these when you need full Telegram client capabilities (not just bots): reading channels, managing chats, etc.

- **[Telethon](https://github.com/LonamiWebs/Telethon)** `Python` ⭐ 11.5k — Pure Python 3 MTProto client library.
- **[Pyrogram](https://github.com/pyrogram/pyrogram)** `Python` ⭐ 4.6k — Elegant async MTProto framework, bot + user accounts.
- **[gotd/td](https://github.com/gotd/td)** `Go` ⭐ 6.6k — Telegram client toolkit in Go (MTProto), actively maintained.
- **[WTelegramClient](https://github.com/wiz0u/WTelegramClient)** `C#` ⭐ 1.2k — Full MTProto client in C#/.NET.
- **[TDLib](https://github.com/tdlib/td)** `C++` ⭐ 5k — Telegram Database Library, the official cross-platform client library.

### AI / LLM Bots

- **[AstrBot](https://github.com/AstrBotDevs/AstrBot)** `Python` ⭐ 27k — Multi-platform AI bot platform (QQ/WeChat/Telegram/etc.) with plugins, WebUI, and 1000+ community plugins.
- **[chatgpt-telegram-bot](https://github.com/n3d1117/chatgpt-telegram-bot)** `Python` ⭐ 3.5k — ChatGPT integration with streaming, voice messages, and group support.
- **[chatgpt_telegram_bot](https://github.com/father-bot/chatgpt_telegram_bot)** `Python` ⭐ 5.5k — Feature-rich ChatGPT bot with admin controls and per-user quotas.
- **[claude-code-telegram](https://github.com/RichardAtCT/claude-code-telegram)** `TypeScript` ⭐ 1.6k — Remotely drive Claude Code from Telegram, with session persistence.
- **[OpenClaw (Clawdbot)](https://github.com/clawdbot/clawdbot)** `TypeScript` ⭐ 31k — Self-hosted personal AI assistant reachable via Telegram, WhatsApp, Slack, Discord, and more.

### Group Management Bots

- **[Group Butler](https://github.com/group-butler/GroupButler)** `Lua` ⭐ 2.4k — Classic all-in-one group management bot with a huge feature set.
- **[MissKatyPyro](https://github.com/yasirarism/MissKatyPyro)** `Python` ⭐ 150 — Multifunctional Pyrogram-based group management and utility bot.
- **[MukeshRobot](https://github.com/noob-mukesh/MukeshRobot)** `Python` ⭐ 113 — Open-source group management + AI bot built with python-telegram-bot, Telethon, and Pyrogram.
- **[Gojo_Satoru](https://github.com/Gojo-Bots/Gojo_Satoru)** `Python` ⭐ 136 — Anime-themed group management bot with anti-spam, built with Pyrogram.
- **[GroupHelp](https://github.com/Sp3rick/GroupHelp)** `JavaScript` ⭐ 39 — Open-source recreation of the Group Help manager bot in Node.js.

### Utility & Productivity Bots

- **[RSS-to-Telegram-Bot](https://github.com/Rongronggg9/RSS-to-Telegram-Bot)** `Python` ⭐ 2.2k — RSS-to-Telegram bot that preserves rich text and media, multi-user and multi-language.
- **[ntfy](https://github.com/binwiederhier/ntfy)** `Go` ⭐ 5k — Simple push-notification service that can send notifications to Telegram via webhooks.
- **[telegram-send](https://github.com/rahiel/telegram-send)** `Python` ⭐ 1k — Send messages and files to Telegram from the command line / scripts.
- **[SkeddyBot-style reminder bots](https://github.com/topics/telegram-bot)** — Search the `telegram-bot` topic for many small reminder/utility bot implementations.

### Media & Download Bots

- **[mirror-leech-telegram-bot](https://github.com/anasty17/mirror-leech-telegram-bot)** `Python` ⭐ 4k — Download links, torrents, Google Drive, and more straight into Telegram.
- **[yt-dlp](https://github.com/yt-dlp/yt-dlp)** `Python` ⭐ 110k — The media download engine powering most video-download bots (1000+ sites).
- **[Stickerify](https://github.com/Stickerifier/Stickerify)** `Java` ⭐ 55 — Convert media (images, GIFs, videos) into Telegram sticker format.

### Storage & File Bots

- **[Teldrive](https://github.com/tgdrive/teldrive)** `TypeScript/Go` ⭐ 3.2k — Telegram-backed file storage with a web UI, HTTP API, and rclone integration.
- **[TeleDrive](https://github.com/senapati484/teledrive)** `TypeScript` ⭐ 880 — Modern cross-platform personal cloud storage built on a private Telegram channel (Tauri + GramJS).

### Learning Resources & Starter Kits

- **[Telegram Bot API docs](https://core.telegram.org/bots/api)** — Official developer documentation.
- **[telegraf examples](https://github.com/telegraf/telegraf/tree/develop/docs/examples)** — Example bots for the Telegraf framework.
- **[grammY examples](https://github.com/grammyjs/examples)** `TypeScript` ⭐ 170 — Runnable example bots for grammY, with an easy setup.
- **[python-telegram-bot examples](https://github.com/python-telegram-bot/python-telegram-bot/tree/master/examples)** — Official PTB example scripts.
- **[How to build a Telegram bot (Python)](https://core.telegram.org/bots/tutorial)** — Official beginner tutorial from BotFather to a working bot.

### Other Awesome Lists

- **[awesome-telegram-bots (YogurtTheHorse)](https://github.com/YogurtTheHorse/awesome-telegram-bots)** — Classic list of examples, libraries, and starter kits by language.
- **[awesome-grammY](https://github.com/grammyjs/awesome-grammY)** ⭐ 283 — Community projects built with the grammY ecosystem.
- **[awesome-telegram](https://github.com/juuuk/awesome-telegram)** — Broad list of Telegram bots, channels, and resources.
- **[TeleBotList](https://github.com/mariomarcolongo/TeleBotList)** — Collection of Telegram bot source code hosted on GitHub.

---

<a name="简体中文"></a>

## 简体中文

本仓库精心整理了一批**开源 Telegram 机器人、机器人框架、客户端库与实用工具**，按类别归纳，帮助你发现优秀项目或快速搭建自己的机器人。这里只收录**源码公开**的仓库。

> Star 数量为 2026 年 12 月采集的近似快照，会随时间变化，请以 GitHub 页面为准。

### 目录

- [官方与开发工具](#官方与开发工具)
- [机器人框架与库](#机器人框架与库)
- [MTProto 客户端库](#mtproto-客户端库-1)
- [AI / 大模型机器人](#ai--大模型机器人)
- [群管理机器人](#群管理机器人-1)
- [工具与效率机器人](#工具与效率机器人)
- [媒体与下载机器人](#媒体与下载机器人)
- [存储与文件机器人](#存储与文件机器人)
- [学习资源与入门模板](#学习资源与入门模板)
- [其他 Awesome 清单](#其他-awesome-清单)
- [⭐ 支持一下](#-support-this-project--支持一下)

---

### 官方与开发工具

- **[Telegram Bot API](https://core.telegram.org/bots/api)** — 官方机器人 API 文档，一切开发的起点。
- **[telegram-bot-api](https://github.com/tdlib/telegram-bot-api)** `C++` ⭐ 4.5k — Telegram 官方本地 Bot API 服务器，可自托管并解除文件大小限制。
- **[BotFather](https://t.me/BotFather)** — 官方机器人，用于创建/管理你的机器人并获取 Token。
- **[本地 Bot API 服务器指南](https://core.telegram.org/bots/api#using-a-local-bot-api-server)** — 官方自托管文档。

### 机器人框架与库

#### Python

- **[python-telegram-bot](https://github.com/python-telegram-bot/python-telegram-bot)** `Python` ⭐ 28k — "一个让你无法拒绝的封装库"，成熟、全异步、示例与文档丰富。
- **[pyTelegramBotAPI](https://github.com/eternnoir/pyTelegramBotAPI)** `Python` ⭐ 8.6k — 简单且易扩展的 Bot API 实现，支持同步/异步。
- **[aiogram](https://github.com/aiogram/aiogram)** `Python` ⭐ 6k — 基于 asyncio 的现代全异步框架，支持路由、状态机（FSM）与国际化。
- **[Telethon](https://github.com/LonamiWebs/Telethon)** `Python` ⭐ 11.5k — 纯 Python MTProto 客户端库（也可用于机器人），功能强大、使用广泛。
- **[Pyrogram](https://github.com/pyrogram/pyrogram)** `Python` ⭐ 4.6k — 优雅的异步 MTProto 框架，支持用户账号与机器人，类型提示完善、速度快。

#### Node.js / TypeScript

- **[telegraf](https://github.com/telegraf/telegraf)** `TypeScript` ⭐ 9.2k — 现代 Node.js 机器人框架，中间件机制完善、社区活跃。
- **[grammY](https://github.com/grammyjs/grammY)** `TypeScript` ⭐ 3.8k — 面向 Node.js 与 Deno 的机器人框架，文档优秀、类型安全、插件生态丰富。
- **[node-telegram-bot-api](https://github.com/yagop/node-telegram-bot-api)** `JavaScript` ⭐ 9.5k — 轻量的 Promise 风格 Bot API 库，历史悠久、流行度高。

#### Go

- **[go-telegram-bot-api](https://github.com/go-telegram-bot-api/telegram-bot-api)** `Go` ⭐ 4k — 功能完整的 Go 版 Bot API 绑定。
- **[telego](https://github.com/mymmrac/telego)** `Go` ⭐ 630 — 现代 Go Bot API 库，方法由代码生成，提供便捷的处理/路由 API。

#### Java / Kotlin

- **[TelegramBots](https://github.com/rubenlagus/TelegramBots)** `Java` ⭐ 5.3k — 基于事件 API 的 Java 机器人开发库。

#### PHP

- **[php-telegram-bot/core](https://github.com/php-telegram-bot/core)** `PHP` ⭐ 4k — 纯 PHP 机器人框架，可通过插件充分扩展。
- **[Nutgram](https://github.com/nutgram/nutgram)** `PHP` ⭐ 750 — "不让人抓狂的 Telegram 机器人框架"，现代、对 Laravel 友好。

#### C# / .NET

- **[WTelegramClient](https://github.com/wiz0u/WTelegramClient)** `C#` ⭐ 1.2k — 100% 由 C#/.NET 编写的 Telegram 客户端 API（MTProto）库。

#### 其他语言

- **[botlib](https://github.com/antirez/botlib)** `C` ⭐ 1.4k — Redis 作者 antirez 用纯 C 编写的 Telegram 机器人框架。
- **[telegram-bot (Ruby)](https://github.com/telegram-bot-rb/telegram-bot)** `Ruby` ⭐ 700 — Ruby 版 Telegram Bot API 封装。

### MTProto 客户端库

当你需要完整的 Telegram 客户端能力（而不只是机器人）时使用，例如读取频道、管理会话等。

- **[Telethon](https://github.com/LonamiWebs/Telethon)** `Python` ⭐ 11.5k — 纯 Python 3 的 MTProto 客户端库。
- **[Pyrogram](https://github.com/pyrogram/pyrogram)** `Python` ⭐ 4.6k — 优雅的异步 MTProto 框架，支持机器人与用户账号。
- **[gotd/td](https://github.com/gotd/td)** `Go` ⭐ 6.6k — Go 语言 Telegram 客户端工具集（MTProto），持续维护。
- **[WTelegramClient](https://github.com/wiz0u/WTelegramClient)** `C#` ⭐ 1.2k — C#/.NET 全功能 MTProto 客户端。
- **[TDLib](https://github.com/tdlib/td)** `C++` ⭐ 5k — Telegram 官方跨平台客户端库。

### AI / 大模型机器人

- **[AstrBot](https://github.com/AstrBotDevs/AstrBot)** `Python` ⭐ 27k — 多平台 AI 机器人平台（QQ/微信/Telegram 等），支持插件、WebUI 与 1000+ 社区插件。
- **[chatgpt-telegram-bot](https://github.com/n3d1117/chatgpt-telegram-bot)** `Python` ⭐ 3.5k — 集成 ChatGPT，支持流式输出、语音消息与群组。
- **[chatgpt_telegram_bot](https://github.com/father-bot/chatgpt_telegram_bot)** `Python` ⭐ 5.5k — 功能丰富的 ChatGPT 机器人，含管理控制与用户配额。
- **[claude-code-telegram](https://github.com/RichardAtCT/claude-code-telegram)** `TypeScript` ⭐ 1.6k — 通过 Telegram 远程操控 Claude Code，支持会话持久化。
- **[OpenClaw (Clawdbot)](https://github.com/clawdbot/clawdbot)** `TypeScript` ⭐ 31k — 自托管个人 AI 助手，可通过 Telegram、WhatsApp、Slack、Discord 等访问。

### 群管理机器人

- **[Group Butler](https://github.com/group-butler/GroupButler)** `Lua` ⭐ 2.4k — 经典的全功能群管理机器人，特性非常丰富。
- **[MissKatyPyro](https://github.com/yasirarism/MissKatyPyro)** `Python` ⭐ 150 — 基于 Pyrogram 的多功能群管理与工具机器人。
- **[MukeshRobot](https://github.com/noob-mukesh/MukeshRobot)** `Python` ⭐ 113 — 使用 python-telegram-bot、Telethon 与 Pyrogram 构建的开源群管理 + AI 机器人。
- **[Gojo_Satoru](https://github.com/Gojo-Bots/Gojo_Satoru)** `Python` ⭐ 136 — 动漫主题的群管理机器人，含反垃圾功能，基于 Pyrogram。
- **[GroupHelp](https://github.com/Sp3rick/GroupHelp)** `JavaScript` ⭐ 39 — 用 Node.js 开源复刻的 Group Help 群管理机器人。

### 工具与效率机器人

- **[RSS-to-Telegram-Bot](https://github.com/Rongronggg9/RSS-to-Telegram-Bot)** `Python` ⭐ 2.2k — RSS 转 Telegram 机器人，保留富文本与媒体，支持多用户、多语言。
- **[ntfy](https://github.com/binwiederhier/ntfy)** `Go` ⭐ 5k — 简单的推送通知服务，可通过 Webhook 向 Telegram 发送通知。
- **[telegram-send](https://github.com/rahiel/telegram-send)** `Python` ⭐ 1k — 从命令行/脚本发送消息与文件到 Telegram。
- **[更多工具机器人](https://github.com/topics/telegram-bot)** — 在 `telegram-bot` 话题下可找到大量提醒/工具类机器人实现。

### 媒体与下载机器人

- **[mirror-leech-telegram-bot](https://github.com/anasty17/mirror-leech-telegram-bot)** `Python` ⭐ 4k — 将链接、种子、Google Drive 等直接下载到 Telegram。
- **[yt-dlp](https://github.com/yt-dlp/yt-dlp)** `Python` ⭐ 110k — 支撑大多数视频下载机器人的媒体下载引擎（支持 1000+ 站点）。
- **[Stickerify](https://github.com/Stickerifier/Stickerify)** `Java` ⭐ 55 — 将图片、GIF、视频等媒体转换为 Telegram 贴纸格式。

### 存储与文件机器人

- **[Teldrive](https://github.com/tgdrive/teldrive)** `TypeScript/Go` ⭐ 3.2k — 基于 Telegram 的文件存储，提供 Web 界面、HTTP API 与 rclone 集成。
- **[TeleDrive](https://github.com/senapati484/teledrive)** `TypeScript` ⭐ 880 — 基于私有 Telegram 频道构建的现代跨平台个人云存储（Tauri + GramJS）。

### 学习资源与入门模板

- **[Telegram Bot API 文档](https://core.telegram.org/bots/api)** — 官方开发文档。
- **[telegraf 示例](https://github.com/telegraf/telegraf/tree/develop/docs/examples)** — Telegraf 框架的示例机器人。
- **[grammY examples](https://github.com/grammyjs/examples)** `TypeScript` ⭐ 170 — grammY 的可运行示例，易于上手。
- **[python-telegram-bot 示例](https://github.com/python-telegram-bot/python-telegram-bot/tree/master/examples)** — PTB 官方示例代码。
- **[如何构建 Telegram 机器人（Python）](https://core.telegram.org/bots/tutorial)** — 官方新手教程，从 BotFather 到可运行的机器人。

### 其他 Awesome 清单

- **[awesome-telegram-bots (YogurtTheHorse)](https://github.com/YogurtTheHorse/awesome-telegram-bots)** — 按语言分类的经典示例/库/入门模板清单。
- **[awesome-grammY](https://github.com/grammyjs/awesome-grammY)** ⭐ 283 — 基于 grammY 生态的社区项目合集。
- **[awesome-telegram](https://github.com/juuuk/awesome-telegram)** — 涵盖机器人、频道与资源的综合清单。
- **[TeleBotList](https://github.com/mariomarcolongo/TeleBotList)** — 托管在 GitHub 上的 Telegram 机器人源码合集。

---

## ⭐ Support This Project / 支持一下

<p align="center">
  <b>这份清单完全免费、持续更新。如果它帮你节省了时间，点个 Star 就是最大的鼓励，请我喝杯咖啡则是对我更新的直接支持。🙌</b><br/>
  <i>This list is free and continuously updated. If it saved you time, a Star means the world — and a coffee directly fuels future updates.</i>
</p>

<p align="center">
  ⭐ <b>点个 Star</b>，让更多开发者发现这份清单 —— 右上角那颗小星星，是我继续维护的动力。<br/>
  ⭐ <b>Star</b> it so more developers can find it — that little star in the top-right corner keeps me going.
</p>

<table align="center">
  <tr>
    <td align="center" width="50%">
      <b>微信支付 / WeChat Pay</b><br/>
      <img src="assets/wechat-pay.jpg" width="260" alt="微信收款码"/><br/>
      <sub>打开微信扫一扫</sub>
    </td>
    <td align="center" width="50%">
      <b>支付宝 / Alipay</b><br/>
      <img src="assets/alipay.jpg" width="260" alt="支付宝收款码"/><br/>
      <sub>打开支付宝扫一扫</sub>
    </td>
  </tr>
</table>

<p align="center">
  ☕ 感谢每一份支持 —— 每一笔打赏都会变成更多优质项目的整理与分享。<br/>
  ☕ Thanks for every bit of support — every coffee turns into more curated projects.
</p>

---

## Disclaimer / 免责声明

- 本清单仅作索引与学习参考，收录不代表背书；使用前请自行核实项目的许可证、安全性与合规性。
- Star 数量为采集时的近似值，会随时间变化。
- 请勿将本项目用于任何违反 Telegram 服务条款或当地法律法规的用途。
- This list is for indexing and learning only. Inclusion does not imply endorsement. Please verify each project's license, security, and compliance before use.

## Contributing / 贡献

欢迎提交优质开源项目！请阅读 [CONTRIBUTING.md](CONTRIBUTING.md)。  
Contributions are welcome — please read [CONTRIBUTING.md](CONTRIBUTING.md).

## License / 许可证

[ MIT © heartforestlab ](LICENSE)
