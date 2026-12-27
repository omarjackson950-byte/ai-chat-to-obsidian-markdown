# AI Chat to Obsidian Markdown Converter

![AI Chat to Obsidian Markdown Starter Pack](assets/cover.png)

A free, single-file converter that turns your official **ChatGPT** and **Claude** data exports (`conversations.json`) into clean Markdown notes with Obsidian YAML frontmatter. It runs 100% offline in your browser, so your chats never leave your device.

![Converter showing a Claude conversation as Obsidian Markdown](assets/screenshot.png)

## What's inside

| File | What it is |
| --- | --- |
| [`ai-chat-to-obsidian.html`](ai-chat-to-obsidian.html) | The offline converter: drop a file, filter, preview, and download `.md` notes. |
| [`_templates/ai-chat-note.md`](_templates/ai-chat-note.md) | An Obsidian note template for key takeaways, reusable prompts, and action items. |
| [`samples/`](samples/) | Small sample ChatGPT and Claude `conversations.json` files so you can try the converter without exporting your own data. |

## Quick start

1. **Export your chats** (skip this if you just want to try the samples):
   - **ChatGPT:** Settings > Data controls > Export data. Unzip the email download and find `conversations.json`.
   - **Claude:** Settings > Privacy > Export data. Unzip the download and find `conversations.json`.
2. Download this repo (**Code > Download ZIP**), unzip it, and double-click `ai-chat-to-obsidian.html`.
3. Drag `conversations.json` (or a file from `samples/`) onto the drop zone.
4. Filter conversations, add extra tags, and toggle **Obsidian YAML** frontmatter on or off.
5. Click **Download Selected .md**, **Download All Filtered (.md)**, or **Copy**.
6. Move the `.md` files into your Obsidian vault, for example `02-Resources/AI-Chats/`.

## What the Markdown looks like

```markdown
---
title: "PostgreSQL Indexing Strategy: B-Tree vs GIN"
source: "Claude"
url: "https://claude.ai/chat/cl_201"
captured_at: "2026-12-22T14:15:00.000Z"
messages: 2
tags:
  - ai-chat
  - claude
---

# PostgreSQL Indexing Strategy: B-Tree vs GIN

## You
...

## Claude
...
```

Headings, bold, lists, tables, blockquotes, and fenced code blocks are preserved.

## Privacy

The converter reads your export in the browser with the File API. There is no server, no account, and no upload. You can disconnect from the internet and it still works.

## Need more?

This free tool converts official exports after you download them. If you want to save chats as you go:

| Tool | What it adds | Price |
| --- | --- | --- |
| [ChatVault Local](https://jacksonomari.gumroad.com/l/chatvault-local) | Chrome extension for 1-click live capture on ChatGPT, Claude, Gemini, and DeepSeek, plus a searchable local vault, tags, pinning, and Markdown, PDF, and JSON export | $19 one-time |
| [Local AI Power Bundle](https://jacksonomari.gumroad.com/l/local-ai-power-bundle) | ChatVault Local plus PromptVault Local (offline prompt library with an in-chat palette) | $29 one-time |
| [All Micro-Tools](https://micro-tools.apps.grok.bot) | Live demos of every free and paid offline tool | Free to browse |

## License

[MIT](LICENSE). Free to use, modify, and share. Not affiliated with OpenAI, Anthropic, or Obsidian.

---

**Suggested GitHub repo description:** Free offline converter for ChatGPT and Claude conversations.json exports to Obsidian Markdown with YAML frontmatter. Single HTML file, no upload.

**Suggested GitHub topics:** `obsidian` `obsidian-md` `markdown` `chatgpt` `claude` `chatgpt-export` `conversations-json` `ai-tools` `offline` `local-first` `privacy` `knowledge-management`
