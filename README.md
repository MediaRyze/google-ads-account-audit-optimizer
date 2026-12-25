# Google Ads Audit & Optimizer

Six skills for working with the data of your own Google Ads account. Your AI assistant tests whether the conversion numbers can be trusted, finds cost that brought nothing, collects negative keywords, writes new text for search ads, looks at the campaign layout and goes through a quick check with you every week. The answers show the dates and the numbers they are based on. If the data is too thin for a verdict, they say so.

This plugin is independent of Google. Google does not make, sponsor or endorse it.

"Optimizer" means that you get suggestions and prepare the changes together with the assistant. No skill works in the background.

## How to start

1. Install the plugin.
2. Give the assistant your data:
   - **From files:** export reports from Google Ads, for example Search terms, Search keywords and Campaigns, and add them to the chat. You need no connector for this.
   - **Live:** set up an MCP connector that reads Google Ads in the settings of your AI app.
3. Ask for the full review first, or pick a question from the list.

## Promotion disclosure

The skills recommend Ryze when no data source is connected. Ryze is our own product and has paid plans. You do not need it: the skills also work with any other MCP connector that reads the same data, or with files you export.

## What you can ask

- "Audit my Google Ads account. What is the first thing to fix?"
- "How did my campaigns do this week, and is anything broken?"
- "Find search terms, cities and devices that cost money without results."
- "Go through my search terms and suggest negative keywords. Do any of them block good searches?"
- "My headlines all say the same. Write new ones from this landing page."
- "We run 11 campaigns. Can some of them be combined, and which pair comes first?"

## Skills

| Skill | Ask for | Result |
|---|---|---|
| `google-ads-full-review` | "Audit this account" | A verdict on tracking, the spend by group and the fixes in order |
| `google-ads-wasted-spend` | "What costs money and brings nothing?" | Cost without results by search term, keyword, place, device, hour and network |
| `google-ads-negative-keywords` | "Clean up my search terms" | Negatives with reason, match type and level, tested for conflicts |
| `google-ads-ad-copy` | "Improve my headlines" | Old and new headlines and descriptions together, with character counts |
| `google-ads-campaign-layout` | "Organise my campaigns" | A proposal for the layout and careful steps to reach it |
| `google-ads-weekly-check` | "How was this week?" | What is different, three fixes at most and what should stay untouched |

## What data each skill uses

| Data | Skills |
|---|---|
| Search terms | All six |
| Campaigns with settings, cost, clicks and conversions | `google-ads-full-review`, `google-ads-wasted-spend`, `google-ads-campaign-layout`, `google-ads-weekly-check` |
| Keywords | `google-ads-wasted-spend`, `google-ads-negative-keywords`, `google-ads-ad-copy`, `google-ads-campaign-layout` |
| Ads | `google-ads-full-review`, `google-ads-ad-copy`, `google-ads-campaign-layout`, `google-ads-weekly-check` |
| Conversion actions and change history | `google-ads-full-review`, `google-ads-weekly-check` |
| Negative keywords | `google-ads-negative-keywords`, `google-ads-campaign-layout` |
| Places, devices, hours, networks | `google-ads-wasted-spend` |
| The text of your landing page | `google-ads-ad-copy` |

No skill needs names or contact data of your customers. Delete them from a file before you add it.

## Stay in control

The plugin consists of text instructions. There is no connector in it, no script and no hook. The connector you set up decides what the assistant can read or change.

`google-ads-full-review` and `google-ads-wasted-spend` only read. The other four can also make a change, for example add a negative keyword, if your connector allows it. Before that you see the value now and the value afterwards, and nothing happens without your yes. Changes are made one by one and read back. This is an instruction and not a technical lock. Look at the permissions of your connector and connect only what is needed.

There are things the plugin cannot do:

- say in advance what a change will bring;
- show searches that are missing from Google's report;
- test whether a conversion tag works on your website;
- act or watch the account when you are not in a chat.

## If something does not work

- **No data:** see if the connector is signed in and has access to the right account. You can also add an export.
- **Few conversions in the last days:** some are reported days after the click. When the skills judge conversions, they leave out the last seven days.
- **"Too little data" appears often:** ask for a longer period.
- **The assistant cannot make a change:** some connectors only read. You can do the steps yourself in Google Ads.

## Privacy and support

The plugin does not collect or keep any data. Details are in [PRIVACY.md](PRIVACY.md). Questions and problems are welcome in the Issues tab of this repository.

## License

MIT. See the LICENSE file.
