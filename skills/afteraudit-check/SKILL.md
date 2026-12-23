---
name: afteraudit-check
description: Check whether ChatGPT, Google AI Mode and Claude recommend the user's website when its buyers ask, then apply the fixes in this repository. Use when the user asks if AI assistants or AI search recommend their site, why a competitor shows up instead, how to get cited by AI answers (GEO / AEO / AI SEO), or to run an AfterAudit check. Uses the free AfterAudit MCP server (no login).
license: MIT
---

# AfterAudit check

Ask the AI engines the questions the user's buyers ask, show honestly whether the site is recommended, and turn the result into
changes in the user's own repository. The check is free and read-only: AfterAudit never writes to the site.

## 0. Tools

This skill needs the AfterAudit MCP tools `check_site` and `get_fixes`. If they are not available, stop and give the user the
one line for their agent, then ask them to restart the agent:

- Claude Code: `claude mcp add --transport http afteraudit https://mcp.afteraudit.com/mcp`
- Codex: `codex mcp add afteraudit --url https://mcp.afteraudit.com/mcp`
- Cursor: add `{"mcpServers":{"afteraudit":{"url":"https://mcp.afteraudit.com/mcp"}}}` to `.cursor/mcp.json`

Never imitate the tools with web fetches or guesses.

The same server also has `get_page_checklist(page_type, lang)`: a general checklist for one type of page, for when a fix means
writing or rewriting a page. It looks at no site, so never present an item as a finding about the user's site.

## 1. Which site, which language, which market

1. Find the site's public address in the repository (deploy config, `site` or `homepage` fields, `CNAME`, canonical tags). Ask the
   user to confirm it. Never check a site the user did not confirm.
2. `lang`: `en` or `tr`, the language the site's buyers search in. `market`: the country they buy from (US, GB, TR, DE). Ask if
   unclear. Answer the user in their own language whatever `lang` is.

## 2. Run the check

1. Call `check_site(url, lang, market)`. The first call starts the check (1-3 minutes) and returns progress.
2. While the status is "asking", wait about 30 seconds and call it again with the same arguments. Repeat calls are free. Stop after
   6 minutes and tell the user the result link if there is one.
3. If the tool refuses (daily limit, busy, unreadable site), tell the user its words and stop. Do not retry in a loop.

## 3. Report the result honestly

- Lead with the one line the tool gives ("Recommended in N of M questions") and who is recommended instead.
- Use only the numbers the tool returned. A cell that was not answered is unknown, never a "no". Do not add a score.
- Say that AI answers change from day to day and this is a snapshot with its date.

## 4. Fixes

1. Call `get_fixes(result_id, tool)` with your own tool: `claude_code`, `cursor` or `codex`. (For a site built in Lovable, Bolt, v0,
   Replit or WordPress, call it with that name and give the user the text to paste there instead of editing files.)
2. Show the list first: each fix's title and its "why" (which question, which engine, which competitor page). Ask which ones to
   apply.
3. Apply only the approved fixes, in this repository, in the files the fix names or the closest existing ones. Keep the site's
   voice and design.
4. Facts in [brackets] are unknown to AfterAudit (prices, years, customer counts, names). Ask the user for each one. Never invent
   them and never publish a bracket.
5. Run the project's own checks (build, lint, tests). Show the diff. Do not commit, push or deploy unless the user asks.

## 5. Close the loop

Tell the user: once the changes are live, the same questions can be asked again after 7 days to see what changed. Give the link
the tool returned. On that result page the block "I fixed it, ask again in 7 days" (on a Turkish page: "Düzelttim, 7 gün sonra
tekrar sorun") takes an email address: AfterAudit asks the same engines the same questions 7 days later and mails the before and
after, free once per site. Only the user can fill it in; never enter an email address for them. If the tool returned no result
link, give https://afteraudit.com/check.

## Limits

- 3 new checks a day per network address, shared with the form on afteraudit.com; a check of the same site, language and market
  within 24 hours returns the stored result.
- The free check covers the home page and up to 4 linked pages, 5 questions and 3 engines. Weekly tracking is AfterAudit Pro.
