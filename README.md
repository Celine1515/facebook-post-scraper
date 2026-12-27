<p align="center"><a href="https://apify.com/social_developer/facebook-posts-links-scraper"><img src="assets/logos/facebook.webp" alt="Facebook Posts and Reels Scraper logo" width="120"></a></p>

<p align="center"><a href="https://celine1515.github.io/facebook-post-scraper/"><img src="assets/banner.jpg" alt="Facebook Post Scraper for Posts, Reels and Share Links" width="100%"></a></p>

# Facebook Post Scraper for Posts, Reels and Share Links

Turn a list of Facebook post and reel links into a table of captions and engagement.

[![Apify](https://img.shields.io/badge/Apify-Run%20scraper-246DFF?style=for-the-badge)](https://apify.com/social_developer/facebook-posts-links-scraper) [![Website](https://img.shields.io/badge/Website-Live%20guide-111827?style=for-the-badge)](https://celine1515.github.io/facebook-post-scraper/) [![Price](https://img.shields.io/badge/Price-%244.00%20per%201K-0F9D58?style=for-the-badge)](https://apify.com/social_developer/facebook-posts-links-scraper/pricing) [![Login](https://img.shields.io/badge/Login-Not%20required-6B7280?style=for-the-badge)](https://celine1515.github.io/facebook-post-scraper/#faq) [![MCP](https://img.shields.io/badge/MCP-Ready-7C3AED?style=for-the-badge)](https://celine1515.github.io/facebook-post-scraper/#api)

**[Try the Facebook Posts and Reels Scraper free on Apify](https://apify.com/social_developer/facebook-posts-links-scraper)** or **[open the interactive website](https://celine1515.github.io/facebook-post-scraper/)**.


## Contents

* [What is the Facebook Posts and Reels Scraper?](#what-is-the-facebook-posts-and-reels-scraper)
* [Why use this Facebook post scraper](#why-use-this-facebook-post-scraper)
* [What data the Facebook post scraper extracts](#what-data-the-facebook-post-scraper-extracts)
* [How to scrape Facebook posts from a list of links](#how-to-scrape-facebook-posts-from-a-list-of-links)
* [Input options](#input-options)
* [Ready to use examples](#ready-to-use-examples)
* [Facebook Posts and Reels Scraper use cases](#facebook-posts-and-reels-scraper-use-cases)
* [Facebook post scraper API for Python, JavaScript and cURL](#facebook-post-scraper-api-for-python-javascript-and-curl)
* [Use the Facebook post scraper with ChatGPT, Claude, Cursor and Codex](#use-the-facebook-post-scraper-with-chatgpt-claude-cursor-and-codex)
* [Automation with n8n, Make, Zapier and Google Sheets](#automation-with-n8n-make-zapier-and-google-sheets)
* [Facebook post scraper pricing](#facebook-post-scraper-pricing)
* [Facebook post scraper online or a Chrome extension](#facebook-post-scraper-online-or-a-chrome-extension)
* [Scraping Facebook posts with Python](#scraping-facebook-posts-with-python)
* [Reading the engagement numbers correctly](#reading-the-engagement-numbers-correctly)
* [Limitations](#limitations)
* [Facebook post scraper FAQ](#facebook-post-scraper-faq)
* [More scrapers by Celine](#more-scrapers-by-celine)
* [Related searches](#related-searches)
* [Contact](#contact)


## What is the Facebook Posts and Reels Scraper?

> The Facebook Posts and Reels Scraper is a Facebook post scraper on Apify that works from links. Paste public Facebook post, reel, Watch or share links and it returns the caption, author, play count, reactions, comments, shares, date and thumbnail for each one. No Facebook login is required.

If you already have the Facebook links and only need the numbers behind them, this is the Facebook post scraper to use. Campaign teams usually collect links from creators, clients or a monitoring tool. Someone then has to open each one and write down the reactions, comments and shares. This FB post scraper does that for the whole list in one run.

It accepts the messy links people actually share. Short share links copied from the Facebook app are resolved to the public post, and reels, Watch videos and normal posts can all go in the same batch. The output is one row per link, ready for Excel, Google Sheets or a dashboard.

There are only two settings. One box takes your links and the other sets how many run in parallel. That keeps it simple for a social media manager and just as simple for a script or an AI agent calling it as a Facebook post data API.

| Quick facts | |
| --- | --- |
| Platform | Facebook |
| Runs on | Apify cloud |
| Actor name | `social_developer/facebook-posts-links-scraper` |
| Actor ID | `fRmlsQqW3Klcf6HB8` |
| Price | $4.00 per 1,000 results plus platform usage |
| Free trial | Yes, with the free Apify plan |
| Facebook login | Not required |
| Export formats | JSON, CSV, Excel, XML, HTML |
| Integrations | API, Python, JavaScript, MCP, n8n, Make, Zapier, Google Sheets |
| Publisher | [Celine on Apify](https://apify.com/social_developer) |

## Why use this Facebook post scraper

| Feature | What it means for you |
| --- | --- |
| **Share links supported** | Facebook share links for posts, reels and videos are resolved automatically. |
| **Full engagement set** | Reactions, comments, shares and play count sit side by side in every row. |
| **Caption and author** | Get the post text, the author and the page handle along with the metrics. |
| **Parallel processing** | Sixteen links run at once by default and you can go up to 48. |
| **No login** | Public posts are read without a Facebook account or cookies. |
| **One row per link** | Failed links are reported in the same table with a reason. |

## What data the Facebook post scraper extracts

Every result is one row in an Apify dataset. These are the main fields you will work with.

| Field | Description |
| --- | --- |
| `url` | The link you pasted |
| `finalUrl` | The resolved public link |
| `postId` | The Facebook post ID |
| `author` | Name of the author |
| `pageHandle` | Handle of the page |
| `caption` | Text of the post |
| `playCount` | Plays for reels and videos |
| `reactions` | Total reactions |
| `comments` | Number of comments |
| `shares` | Number of shares when Facebook shows it |
| `durationSec` | Video length in seconds |
| `postDate` | When the post was published |
| `thumbnail` | Preview image link |
| `status` | ok or the reason it failed |

### Sample output

This sample shows the shape of a result. The values are illustrative.

```json
{
  "url": "https://www.facebook.com/reel/1234567890",
  "author": "Example Page",
  "caption": "Our new product is here",
  "playCount": 482311,
  "reactions": 1200,
  "comments": 84,
  "shares": 41,
  "status": "ok"
}
```

## How to scrape Facebook posts from a list of links

1. **Gather the links.** Copy your Facebook post, reel or share links from a sheet or a chat.
2. **Open the scraper.** Open the Facebook Posts and Reels Scraper on Apify.
3. **Paste and run.** Paste one link per line and press Start.
4. **Export.** Download the table as CSV, Excel or JSON.

Open the scraper here: [https://apify.com/social_developer/facebook-posts-links-scraper](https://apify.com/social_developer/facebook-posts-links-scraper)

## Input options

| Option | Type | Description |
| --- | --- | --- |
| `urls` | Text | Facebook links, one per line. Posts, reels, Watch videos and share links are supported. |
| `parallel` | Number | How many links to process at once. Default 16, maximum 48. |

### Example input

```json
{
  "urls": "https://www.facebook.com/reel/1234567890\nhttps://www.facebook.com/share/r/AbCdEf123/",
  "parallel": 16
}
```

## Ready to use examples

### Mix share links and reels

Different link types can share one run.

```json
{
  "urls": "https://www.facebook.com/share/p/AbCdEf123/\nhttps://www.facebook.com/share/r/GhIjKl456/\nhttps://www.facebook.com/watch/?v=9876543210",
  "parallel": 16
}
```

### Faster run for a big batch

Increase the number of parallel workers for long lists.

```json
{
  "urls": "https://www.facebook.com/reel/1234567890\nhttps://www.facebook.com/reel/9876543210",
  "parallel": 40
}
```


## Facebook Posts and Reels Scraper use cases

### Influencer reporting

Collect the reels your creators posted and pull plays and reactions for the wrap up report.

### Brand monitoring

Enrich a list of Facebook mentions with captions and engagement before your team reviews them.

### Content research

Compare which captions and formats earned the most shares across a fixed set of posts.

### Data enrichment

Feed Facebook URLs from your CRM or monitoring tool into the scraper and store the metrics.


## Facebook post scraper API for Python, JavaScript and cURL

You can run the Facebook Posts and Reels Scraper from your own code with the Apify API. Create a token in your Apify account settings and keep it in an environment variable called `APIFY_TOKEN`.

### Python

Install the client with `pip install apify-client`.

```python
import os
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("social_developer/facebook-posts-links-scraper").call(run_input={
    "urls": "https://www.facebook.com/reel/1234567890\nhttps://www.facebook.com/share/r/AbCdEf123/",
    "parallel": 16
})

for item in client.dataset(run.default_dataset_id).iterate_items():
    print(item)
```

### JavaScript and Node.js

Install the client with `npm install apify-client`.

```javascript
import { ApifyClient } from "apify-client";

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor("social_developer/facebook-posts-links-scraper").call({
  "urls": "https://www.facebook.com/reel/1234567890\nhttps://www.facebook.com/share/r/AbCdEf123/",
  "parallel": 16
});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

### cURL

This request runs the scraper and returns the results in one response. It suits smaller jobs.

```bash
curl -X POST "https://api.apify.com/v2/actors/social_developer~facebook-posts-links-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"urls": "https://www.facebook.com/reel/1234567890\nhttps://www.facebook.com/share/r/AbCdEf123/", "parallel": 16}'
```

## Use the Facebook post scraper with ChatGPT, Claude, Cursor and Codex

The Facebook Posts and Reels Scraper is available as a tool through the Apify MCP server. Add the address below to any client that supports remote MCP servers and sign in with your Apify account when asked.

```json
{
  "mcpServers": {
    "facebook-post-scraper": {
      "type": "http",
      "url": "https://mcp.apify.com/?tools=social_developer/facebook-posts-links-scraper"
    }
  }
}
```

Then ask your assistant in plain language. For example:

```text
Use the Apify Actor social_developer/facebook-posts-links-scraper with this input and summarise the results in a table: {"urls": "https://www.facebook.com/reel/1234567890\nhttps://www.facebook.com/share/r/AbCdEf123/", "parallel": 16}
```

Coding agents such as Codex, Claude Code and Cursor can also call it from a script with the Python or JavaScript examples above. The exact Actor name to give an agent is `social_developer/facebook-posts-links-scraper`.

## Automation with n8n, Make, Zapier and Google Sheets

Apify has ready integrations for n8n, Make and Zapier, so you can add this Facebook post scraper to a workflow without writing code. A common setup is a scheduled run that appends new rows to Google Sheets and posts a short summary to Slack or email. Inside Apify you can also save tasks, set schedules and attach webhooks that fire when a run finishes.

## Facebook post scraper pricing

It costs $4.00 per 1,000 results, plus the Apify platform usage of the run. A very small start fee also applies to each run. You can start for free with the monthly credit included in the free Apify plan, and there is no subscription for this scraper.

| Results | Cost |
| --- | --- |
| 100 | $0.40 |
| 1,000 | $4.00 |
| 10,000 | $40.00 |
| 100,000 | $400.00 |

Platform usage is added on top of these figures and depends on how long the run takes.

Prices were checked on December 27, 2026. The [pricing tab on Apify](https://apify.com/social_developer/facebook-posts-links-scraper/pricing) always shows the current rate.

## Facebook post scraper online or a Chrome extension

Many people start with a Facebook post scraper extension. Extensions are convenient for a single page, but they run inside your browser and often rely on your logged in account. A cloud Facebook scraper keeps the work off your machine. You can schedule it, call it from code and share the results with a colleague without sending files around.

## Scraping Facebook posts with Python

If you were about to write your own Facebook scraper in Python, consider how much upkeep that brings. Facebook changes its pages often and a homemade script breaks quietly. With this tool your Python code is a few lines that send the links and read back the results. The scraping itself is maintained on Apify.

## Reading the engagement numbers correctly

Reactions is the total across all reaction types. Comments and shares are counts, and the text of individual comments is not included. Shares can come back empty when Facebook does not show that number publicly, so treat an empty value as unknown and not as zero. Play count only applies to reels and videos.

## Limitations

* Public posts and reels only.
* Comment counts are returned. The text of each comment is not.
* It does not crawl a whole page. Use the Facebook Profile and Page Scraper for timelines.
* Share counts may be empty when Facebook hides them.

## Facebook post scraper FAQ

### How can I scrape Facebook posts for free?

Create a free Apify account and run this Facebook post scraper with the monthly free credit. Larger jobs cost 4 dollars per 1,000 results plus Apify platform usage.

### Does this Facebook reels scraper need a login?

No. It reads public Facebook content without an account or cookies.

### Can it read Facebook share links?

Yes. Share links for posts, reels and videos are resolved to the original public link.

### Is there a Facebook post scraper API?

Yes. Every Apify Actor has an API. Send your links to social_developer/facebook-posts-links-scraper and receive JSON.

### Does it extract the text of Facebook comments?

No. It returns the number of comments. It is built for post level metrics.

### Why is the shares value empty?

Facebook does not always expose shares publicly. An empty value means the number was not available.

### Can I export Facebook post data to Excel?

Yes. Download the dataset as Excel, CSV or JSON from the Apify console or through the API.

### How many links can I scrape at once?

You can paste a long list in one run. Up to 48 links are processed in parallel.

### Can I schedule the Facebook post scraper to run automatically?

Yes. Save your input as a task in Apify and add a schedule, for example every morning or once a week. Each run creates a new dataset that you can download or send on to another app.

### Which file formats can I export?

Apify datasets can be downloaded as JSON, CSV, Excel, XML, HTML or RSS. You can also send them to Google Sheets, a database or a webhook.

### Does this GitHub repository contain the scraper code?

No. This repository is the documentation and guide for the Facebook Posts and Reels Scraper. The scraper itself is hosted and maintained on Apify, where you can run it in your browser or through the API.

### Is it legal to scrape Facebook data?

The scraper only collects publicly available data. Public data can still include personal information, which is protected by laws such as the GDPR. Make sure you have a legitimate reason to collect it, respect the terms of Facebook and ask a lawyer if you are unsure.


## More scrapers by Celine

| Scraper | Guide | Run |
| --- | --- | --- |
| <img src="assets/logos/facebook.webp" alt="" width="28" align="absmiddle"> Facebook Reels Play Count Scraper | [Website](https://celine1515.github.io/facebook-reels-play-count-scraper/) and [GitHub](https://github.com/Celine1515/facebook-reels-play-count-scraper) | [Apify](https://apify.com/social_developer/facebook-playcount-scraper) |
| <img src="assets/logos/facebook.webp" alt="" width="28" align="absmiddle"> Facebook Profile and Page Scraper | [Website](https://celine1515.github.io/facebook-page-scraper/) and [GitHub](https://github.com/Celine1515/facebook-page-scraper) | [Apify](https://apify.com/social_developer/facebook-profile-page-scraper) |
| <img src="assets/logos/instagram.webp" alt="" width="28" align="absmiddle"> Instagram Reels Scraper | [Website](https://celine1515.github.io/instagram-reels-scraper/) and [GitHub](https://github.com/Celine1515/instagram-reels-scraper) | [Apify](https://apify.com/social_developer/instagram-reels-scraper) |
| <img src="assets/logos/instagram.webp" alt="" width="28" align="absmiddle"> Instagram Post Scraper | [Website](https://celine1515.github.io/instagram-post-scraper/) and [GitHub](https://github.com/Celine1515/instagram-post-scraper) | [Apify](https://apify.com/social_developer/instagram-post-link-scraper) |
| <img src="assets/logos/instagram.webp" alt="" width="28" align="absmiddle"> Instagram Follower Count Scraper | [Website](https://celine1515.github.io/instagram-follower-count-scraper/) and [GitHub](https://github.com/Celine1515/instagram-follower-count-scraper) | [Apify](https://apify.com/social_developer/instagram-follower-count-scraper) |
| <img src="assets/logos/x.webp" alt="" width="28" align="absmiddle"> X Scraper Studio | [Website](https://celine1515.github.io/twitter-x-scraper/) and [GitHub](https://github.com/Celine1515/twitter-x-scraper) | [Apify](https://apify.com/social_developer/x-scraper-studio) |
| <img src="assets/logos/x.webp" alt="" width="28" align="absmiddle"> X Twitter Profile Timeline Scraper | [Website](https://celine1515.github.io/twitter-profile-scraper/) and [GitHub](https://github.com/Celine1515/twitter-profile-scraper) | [Apify](https://apify.com/social_developer/x-twitter-profile-timeline-scraper) |
| <img src="assets/logos/reddit.webp" alt="" width="28" align="absmiddle"> Reddit Scraper | [Website](https://celine1515.github.io/reddit-scraper/) and [GitHub](https://github.com/Celine1515/reddit-scraper) | [Apify](https://apify.com/social_developer/reddit-scraper) |
| <img src="assets/logos/reddit.webp" alt="" width="28" align="absmiddle"> Reddit Post and Comment Scraper | [Website](https://celine1515.github.io/reddit-comment-scraper/) and [GitHub](https://github.com/Celine1515/reddit-comment-scraper) | [Apify](https://apify.com/social_developer/reddit-post-scraper) |
| <img src="assets/logos/threads.webp" alt="" width="28" align="absmiddle"> Threads Profile and Posts Scraper | [Website](https://celine1515.github.io/threads-scraper/) and [GitHub](https://github.com/Celine1515/threads-scraper) | [Apify](https://apify.com/social_developer/threads-profile-scraper) |
| <img src="assets/logos/youtube.webp" alt="" width="28" align="absmiddle"> YouTube Video and Shorts Scraper | [Website](https://celine1515.github.io/youtube-video-scraper/) and [GitHub](https://github.com/Celine1515/youtube-video-scraper) | [Apify](https://apify.com/social_developer/youtube-video-link-scraper) |
| India Instagram Influencer Scraper | Search Indian Instagram creators | [Apify](https://apify.com/social_developer/india-instagram-influencer-scraper-modashs) |

## Related searches

People find this page when they look for facebook post scraper, facebook reels scraper, facebook scraper, fb scraper, fb post scraper, scrape facebook posts, facebook post data extractor, facebook post scraper api, facebook post scraper python, facebook post scraper free, facebook reels scraper apify, facebook share link scraper, facebook engagement scraper, fb data scraper or facebook scraper online.

## Contact

Questions, custom scrapers and partnerships are welcome at [socialdeveloperx@gmail.com](mailto:socialdeveloperx@gmail.com). For a problem with a specific run, open an issue on the [Apify page](https://apify.com/social_developer/facebook-posts-links-scraper/issues) and include the run link.

<sub>This is an independent tool built by Celine. It is not affiliated with or endorsed by Facebook. Last updated December 27, 2026.</sub>
