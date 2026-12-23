# AfterAudit for coding agents

[Türkçe](README.tr.md)

When your buyers ask ChatGPT, Google AI Mode or Claude for a product like yours, do they get your site or a competitor's? This
plugin asks them, shows which brands and pages they recommend instead, and hands the fixes to your coding agent (Claude Code,
Cursor or Codex) to apply in your own repository. Seven days after the changes are live, ask the same questions again.

Free, no account, read-only: AfterAudit never writes to your site. MIT licensed.

![The result page of a real check: afteraudit.com is not recommended in any of the 5 questions; ChatGPT, AI Mode and Claude recommend ClickUp, Google Search Console and Trello instead](docs/result-en.png)

A real result, and not a flattering one: our own site, afteraudit.com, checked for the US market on 15 Dec 2026. In the 14 answers
that could be read, no engine recommended it. One ChatGPT answer could not be read for brands, so it counts as unknown, not as a no.

## Install

**Claude Code** (skill and MCP server together):

```bash
claude plugin install afteraudit --marketplace behlul-seo/afteraudit-plugin
```

The `--marketplace` flag needs Claude Code 2.1.292 or newer. Or, inside Claude Code: `/plugin marketplace add behlul-seo/afteraudit-plugin`, then `/plugin install afteraudit@afteraudit`.

**Codex**:

```bash
codex mcp add afteraudit --url https://mcp.afteraudit.com/mcp && npx skills add behlul-seo/afteraudit-plugin -a codex
```

**Cursor**: [add the MCP server](cursor://anysphere.cursor-deeplink/mcp/install?name=afteraudit&config=eyJ1cmwiOiJodHRwczovL21jcC5hZnRlcmF1ZGl0LmNvbS9tY3AifQ%3D%3D),
then:

```bash
npx skills add behlul-seo/afteraudit-plugin -a cursor
```

(`npx skills` is the open-source [skills installer](https://github.com/vercel-labs/skills); it needs Node 22.20 or newer.)

## Use

Ask your agent: "Do AI assistants recommend my site?" or "Run the AfterAudit check". The agent:

1. finds your site's address in the repository and asks you to confirm it;
2. calls `check_site`: we read your home page and up to 4 linked pages, write the 5 questions your buyers would ask, and ask
   ChatGPT, Google AI Mode and Claude each one (1-3 minutes);
3. shows the result: in how many questions you are recommended, who is recommended instead, which pages are cited;
4. calls `get_fixes` and lists each fix with its reason (which question, which engine, which competitor page), applies the ones you
   approve, asks you for every fact we cannot know (prices, years, customer counts) and runs your checks;
5. reminds you to ask again 7 days after the changes are live.

## The MCP server

`https://mcp.afteraudit.com/mcp`, Streamable HTTP, no login. Three tools; none of them writes to your site or account:

| Tool                                  | What it does                                                                                                                                                                                                                              |
| ------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `check_site(url, lang, market)`       | Starts the check or returns its progress and result. `lang`: `en` or `tr`. `market`: US, GB, TR, DE.                                                                                                                                      |
| `get_fixes(result_id, tool)`          | Fixes for a finished check, as a coding-agent task (`claude_code`, `cursor`, `codex`), a site-builder prompt (`lovable`, `bolt`, `v0`, `replit`) or a CMS draft (`wordpress`, `other_cms`).                                               |
| `get_page_checklist(page_type, lang)` | A general checklist for one type of page (`home`, `product`, `category`, `service`, `location`, `pricing`, `article`, `comparison`, `about`, `contact`). Each item gives its reason and rests on Google's documentation or good practice. |

## Limits and honesty

You can start 3 new checks a day from one network address, and the form on [afteraudit.com/check](https://afteraudit.com/check)
uses the same allowance. Asking about the same site, language and market again within 24 hours returns the stored result.

There is no score. Counts come only from real answers: an engine that did not answer is "unknown", never "no". AI answers change
from day to day, so every result is a dated snapshot. Fix drafts use only what your own pages say, and anything we do not know is
left in [brackets] for you to fill in.

We keep the site address, the questions and the engines' answers, because the result page shows them. Your network address is used
only for the daily limit, as a hash whose salt changes every day.

Weekly tracking, more questions and Search Console data are in [AfterAudit Pro](https://afteraudit.com/pricing).
