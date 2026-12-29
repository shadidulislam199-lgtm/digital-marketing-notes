# Week 5: Keyword Research and SEM

[Back to main page](../README.md)

## What is a keyword?

A keyword is the word or phrase people type into a search engine. Keyword research finds which ones your customers use.

## Short-tail vs long-tail

| Point | Short-tail | Long-tail |
|---|---|---|
| Length | 1-2 words | 3 or more words |
| Example | "shoes" | "running shoes for flat feet" |
| Search volume | High | Low |
| Competition | High | Low |
| Intent | Unclear | Clear |
| Conversion | Usually lower | Usually higher |

A new website should usually start with long-tail keywords, because it can rank for them sooner.

## Search intent

| Intent | The person wants to | Example |
|---|---|---|
| Informational | Learn | "how to clean shoes" |
| Navigational | Find a site | "Daraz login" |
| Commercial | Compare | "best running shoes 2026" |
| Transactional | Buy | "buy running shoes online" |

Match the page to the intent. A blog post fits "how to", and a product page fits "buy".

## Keyword research process

~~~mermaid
flowchart TD
    A["List seed topics"] --> B["Expand with tools"] --> C["Check volume and difficulty"] --> D["Check search intent"] --> E["Group and map to pages"] --> F["Track and update"]
~~~

A good keyword has enough searches, difficulty you can beat, the right intent and value for the business.

## SEO tools

| Tool | Used for |
|---|---|
| Google Keyword Planner | Keyword ideas and volume |
| Google Search Console | Your clicks, impressions and indexing problems |
| Google Analytics | What visitors do on the site |
| Google Trends | Interest over time |
| Ahrefs, Semrush | Backlinks and competitor research |
| PageSpeed Insights | Page speed |

Search Console shows what happens **before** the click. Analytics shows what happens **after** it.

## SEM and PPC

In this course, SEM (Search Engine Marketing) means paid search ads. PPC (Pay Per Click) means you pay when someone clicks.

| Point | SEO | SEM / PPC |
|---|---|---|
| Cost | No cost per click, but needs work | Pay per click |
| Speed | Months | Same day |
| When you stop | Traffic can continue | Traffic stops |
| Best for | Long-term growth | Launches and quick offers |

## How the ad auction works

A simple version used for learning:

**Ad Rank = Bid x Quality Score**

| Advertiser | Bid | Quality Score | Ad Rank | Position |
|---|---|---|---|---|
| A | 20 Tk | 4 | 80 | 2 |
| B | 12 Tk | 8 | 96 | 1 |

B bids less but wins because its ad is better. The real Google auction also looks at things such as the search context, ad assets and minimum thresholds.

Quality Score has three parts:

- Expected CTR
- Ad relevance
- Landing page experience

## Keyword match types

| Type | Written as | Ad can show for |
|---|---|---|
| Broad | running shoes | Related searches |
| Phrase | "running shoes" | Searches that include the meaning |
| Exact | [running shoes] | Searches with the same meaning |

**Negative keywords** stop the ad from showing. Example: a shop selling new shoes adds "free" and "used".

## More from class

### Why SEO matters

- More visibility and organic traffic
- Better user experience
- Lower ad cost over time
- More local visits
- An advantage over slower competitors

### White hat vs black hat in detail

| White hat | Black hat |
|---|---|
| Original, useful content | Copied (duplicate) content |
| Alt text that describes the image | Invisible text in the background color |
| Natural, relevant links | Bought spam links |
| Unique page titles | Keyword stuffing |
| Same page for users and bots | **Cloaking**: showing bots a different page |

**Recovering from a penalty:** remove the hidden text and bad links, fix the content, then ask Google to review the site in Search Console.

### Branded vs non-branded keywords

| Type | Example | Who searches |
|---|---|---|
| Branded | "Bata shoes price" | People who know you |
| Non-branded | "comfortable office shoes" | People who do not know you yet |

### Three filters for choosing a keyword

~~~mermaid
flowchart LR
    A["Search volume: enough people?"] --> B["Competition: can we rank?"] --> C["Relevance: right audience?"] --> D["Use it"]
~~~

Example for a new plant shop:

| Keyword | Searches | Competition | Decision |
|---|---|---|---|
| plants | 40,000 | High | Later |
| indoor plants for low light rooms | 1,500 | Low | Start here |

The numbers are for practice. The second keyword has fewer searches but clear intent and a real chance to rank.

### Choosing a tool

| Stage | Tool |
|---|---|
| Beginner | Google Keyword Planner, Ubersuggest |
| Growing team | Semrush, Ahrefs |

### SEO audit

An SEO audit checks the health of a site and lists what to fix. Tools include SEOptimer, SEOmator and Ubersuggest.

| Area | What is checked |
|---|---|
| On-page | Titles, meta descriptions, headings, word count |
| Performance | Load speed, image size |
| Usability | Mobile view |
| Links | Broken links, backlinks |
| Security | SSL, HTTPS redirect |
| Social | Linked social profiles |

### robots.txt: a common mistake

robots.txt controls **crawling**. It does not reliably keep a page out of search results. To keep a page out, use a **noindex** tag.

## Interview questions

**1. Why choose long-tail keywords?**

Less competition and clearer intent, so they often convert better.

**2. SEO or PPC for a new shop?**

Use PPC for quick sales and to learn which keywords convert. Build SEO at the same time for the long term.

**3. How can a lower bid win a higher position?**

A better Quality Score raises Ad Rank.

**4. What are negative keywords?**

Words that block your ad from irrelevant searches, which saves budget.

**5. How do you select a keyword?**

Check three things: search volume, competition and relevance to the business.

**6. What is cloaking?**

Showing search engines a different page from the one users see. It is black hat and can cause a penalty.

**7. What is an SEO audit?**

A health check of a website that finds problems in content, speed, links, mobile use and security.
