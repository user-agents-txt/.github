<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/user-agents-txt/user.agents.txt/main/assets/logo-dark.svg">
  <img src="https://raw.githubusercontent.com/user-agents-txt/user.agents.txt/main/assets/logo.svg" alt="user-agents.txt logo" width="88" height="88">
</picture>

## user-agents.txt

**Plain-text lists of bot user-agents**

Free, open lists of bot user-agents: AI bots, search engines, SEO tools, monitoring, link previews and more.<br>
One pattern per line. Ready for `grep`, firewalls, WAFs and log filters.

**8 lists** · **TXT & JSON** · **no dependencies** · **AI bots synced from [AI Bots DB](https://aibotsdb.com)**

[GitHub](https://github.com/user-agents-txt/user.agents.txt) · [npm](https://www.npmjs.com/package/user-agents.txt) · 🌐 [aibotsdb.com](https://aibotsdb.com)

</div>

### 🧰 Projects

| Project | What it is |
|---|---|
| [**user.agents.txt**](https://github.com/user-agents-txt/user.agents.txt) | Bot user-agent lists by purpose: AI bots, search engines, SEO tools, monitoring, link previews, feed readers, archivers and HTTP clients. Plain text and JSON, plus a tiny npm package with `isBot()` and `category()`. |
| [**ai-bots-db**](https://github.com/ai-bots-db/ai-bots-db) *(sister project)* | The open database of AI crawlers & bots: who runs each one, its official IP ranges, and how to block it. |

### 🚀 Use it in one minute

| You want | Get it |
|---|---|
| Every bot pattern | [`all-bots.txt`](https://github.com/user-agents-txt/user.agents.txt/blob/main/lists/all-bots.txt) · [`all-bots.json`](https://github.com/user-agents-txt/user.agents.txt/blob/main/lists/all-bots.json) |
| Bots with name and operator | [`bots.json`](https://github.com/user-agents-txt/user.agents.txt/blob/main/lists/bots.json) |
| One kind of bot | [`ai-bots.txt`](https://github.com/user-agents-txt/user.agents.txt/blob/main/lists/ai-bots.txt) · [`search-engines.txt`](https://github.com/user-agents-txt/user.agents.txt/blob/main/lists/search-engines.txt) · [`seo-tools.txt`](https://github.com/user-agents-txt/user.agents.txt/blob/main/lists/seo-tools.txt) · [more](https://github.com/user-agents-txt/user.agents.txt#-the-lists) |
| JavaScript / TypeScript | `npm install user-agents.txt` |
| Count bots in a log | `grep -i -F -f all-bots.txt access.log \| wc -l` |

### 🕵️ Join the bot hunters

Spotted a bot in your logs that isn't listed? [Report it](https://github.com/user-agents-txt/user.agents.txt/issues/new?template=new-bot.yml). A log line is enough. Or add one line to the right file in [`sources/`](https://github.com/user-agents-txt/user.agents.txt/tree/main/sources), see [CONTRIBUTING.md](https://github.com/user-agents-txt/user.agents.txt/blob/main/CONTRIBUTING.md).

### 💖 Support

user-agents.txt is free and always will be. ⭐ [Star the repo](https://github.com/user-agents-txt/user.agents.txt) to follow new bots, or [become a sponsor](https://aibotsdb.com/sponsors) to support the whole AI Bots DB family.

<sub>Lists: CC0 · Code: MIT · Not affiliated with any of the companies whose bots are listed.</sub>
