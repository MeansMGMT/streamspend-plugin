# StreamSpend for Claude

StreamSpend by MeansMGMT helps independent artists, labels and music marketers decide where ad money goes. This plugin connects Claude to the StreamSpend app and adds a skill that shows Claude how to use it well.

You can check how a music ad campaign did, for free and with no account. Share the ad results for a song as a screenshot, an export or typed numbers. StreamSpend compares the price per result with ranges from past MeansMGMT campaigns. The card shows streams before, during and after the ads, streams per click, saves and one next step.

The ranges cover Meta campaigns for streaming, pre-saves, playlist growth and ticket or merch sales. For social growth they cover Instagram follows from Meta ads, YouTube views and subscribers, and TikTok views. When a campaign has no matching range, the card says so instead of guessing.

## Install

In Claude Code:

```
/plugin marketplace add MeansMGMT/streamspend-plugin
/plugin install streamspend@streamspend
```

In Claude on the web or desktop, add StreamSpend from the directory once it is listed. You can also add a custom connector with this address: `https://mcp.streamspend.net/mcp`. The connector gives you the tools. The plugin adds the skill.

## Try it

- "How did this campaign do?" with an Ads Manager screenshot or export.
- "Check my campaign" to get a setup card for your Ads Manager and Spotify for Artists exports.

## Tools

| Tool | Sign-in | What it does |
| --- | --- | --- |
| `start_campaign_check` | No | Shows a setup card for an Ads Manager export and a Spotify for Artists song export. |
| `analyze_campaign` | No | Runs the check and shows the result card. |
| `inspect_campaign_csv` | No | Reads export text into campaign or listening rows. |

## Skill

`campaign-check` tells Claude where to find the numbers and how to keep the check honest. Claude reads what you shared first. If a Meta Ads, Google Ads, TikTok Ads or Spotify for Artists app is already connected in Claude, it may read missing numbers from it. It reads only and tells you what it pulled. Otherwise it shows the setup card.

In the campaign check, unknown numbers stay unknown and are never counted as zero. Countries and result types are never guessed from campaign names. Feature.fm clicks count clicks to every streaming service, not only Spotify. The check describes what happened alongside the ads and never claims the ads caused it.

## Data and privacy

Every tool call goes to `mcp.streamspend.net`, the StreamSpend MCP server run by MeansMGMT.

The tools read only and need no account. Claude sends the numbers the check needs: campaign names, spend, currency, result counts and what they counted, dates, platform and countries. It may also send the genre, the song title, the release date and other ad numbers such as impressions, clicks and follows. If you share them, it sends follower counts and daily Spotify streams, saves and listeners too.

Export files you drop into the card are read inside the card, and only those numbers are sent. If Claude sends an export's text for the server to read instead, the server reads the same numbers from it. Either way, the server keeps nothing after it answers and never adds your numbers to its benchmarks.

Neither the plugin nor the server can reach your ad accounts or Spotify for Artists. When Claude reads an app you already connected, it does so through your own connection in Claude, and it never changes a campaign.

To limit abuse, the server counts requests per network address, in memory only and in one-minute windows. Railway, which hosts the server, may keep basic request records such as the time, network address and status code.

Read the full policies: [StreamSpend MCP privacy](https://mcp.streamspend.net/privacy) and [StreamSpend privacy](https://www.streamspend.net/privacy).

## Support

Questions or problems: contact@streamspend.net. More about StreamSpend at [streamspend.net](https://www.streamspend.net) and about MeansMGMT at [meansmgmt.com](https://www.meansmgmt.com).

## License

MIT. See [LICENSE](LICENSE).
