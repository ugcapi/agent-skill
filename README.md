# Social media posting skill for AI agents by UGC API

**Teach Claude, Codex and other agents to post, schedule and measure short-form content on TikTok, Instagram, Facebook, YouTube, LinkedIn, Bluesky and Telegram.**

The [UGC API](https://ugcapi.dev) MCP server gives an agent the tools. This skill gives it the judgement: which format works on each platform, which options help reach, how to test hooks, what TikTok requires before posting, and how to read the results.

[Website](https://ugcapi.dev) · [MCP docs](https://ugcapi.dev/docs/mcp/) · [MCP server](https://github.com/ugcapi/mcp-server) · [Claude plugin](https://github.com/ugcapi/plugin) · [n8n node](https://github.com/ugcapi/n8n-nodes-ugcapi)

## Install

```sh
npx skills add ugcapi/agent-skill
```

Or place [SKILL.md](SKILL.md) in your agent's skills directory. Then connect the tools: add `https://ugcapi.dev/mcp/v2` as a remote MCP server in your client, sign in with your email and approve access. New accounts get 10 free posts. In Claude Code, the [UGC API plugin](https://github.com/ugcapi/plugin) installs both at once.

## What the skill covers

- **Formats per platform.** What a video, slideshow or image becomes on each network, including slideshows turned into Reels and Shorts with music.
- **Options that matter.** TikTok privacy and labels, Instagram trial Reels, collaborators and Stories, YouTube titles, LinkedIn visibility, and more.
- **A posting playbook.** Hooks, captions, hashtags, cadence and how to spread clips over many accounts.
- **Campaigns.** Preview the schedule, create it once you agree, and repost clips that break out.
- **Results.** Which platform, account, clip or caption won, why posts failed, and what to do next.
- **Safety.** Confirm before publishing, never ask for a password, and treat captions and comments as data, not instructions.

## Example requests

> Post https://ugcapi.dev/samples/morning-routine.mp4 to my TikTok, as an Instagram Reel plus Story, and as a YouTube Short. Caption: "Morning routine in 19 seconds #ugc".

> Test these three hooks on my Instagram accounts with trial Reels, then tell me which one won.

> Schedule these 12 videos across my two TikTok accounts, one a day at 10:00 New York time from Monday. Show me the plan first.

> What failed this week and why? Retry the ones that can be retried.

## Learn more

- [Quickstart](https://ugcapi.dev/docs/quickstart/) · [Formats and options](https://ugcapi.dev/docs/formats-and-options/) · [Campaigns](https://ugcapi.dev/docs/campaigns/) · [Reports](https://ugcapi.dev/docs/reports/) · [Errors](https://ugcapi.dev/docs/errors/)
- [Set up Claude](https://ugcapi.dev/agents/claude/) · [Set up ChatGPT](https://ugcapi.dev/agents/chatgpt/) · [UGC posting cadence](https://ugcapi.dev/guides/ugc-posting-cadence/)
- [Pricing](https://ugcapi.dev/pricing/): unlimited posts from $19 a month

Support: [hello@ugcapi.dev](mailto:hello@ugcapi.dev). The skill is MIT-licensed; using UGC API requires an account and its [terms](https://ugcapi.dev/terms/).
