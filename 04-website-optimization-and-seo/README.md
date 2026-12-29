# Week 4: Website Optimization and SEO

[Back to main page](../README.md)

## A user-friendly website

- Loads fast
- Works well on mobile
- Has simple menus
- Has clear headings and readable text
- Has one clear CTA on each page
- Looks safe (HTTPS, contact details, reviews)

## UI vs UX

| Point | UI (User Interface) | UX (User Experience) |
|---|---|---|
| Meaning | How it looks | How it feels to use |
| Focus | Colors, buttons, fonts | Flow, ease, speed |
| Example | A clear green "Buy" button | Buying in 3 steps instead of 8 |

A site can look beautiful (good UI) and still be hard to use (bad UX).

## Conversion Rate Optimization (CRO)

CRO means getting more visitors to take action without buying more traffic.

Example: 1,000 visitors with a 2% rate give 20 sales. At 3%, the same visitors give 30 sales.

~~~mermaid
flowchart LR
    A["Study data"] --> B["Find problem"] --> C["Make a hypothesis"] --> D["A/B test"] --> E["Keep the winner"]
    E --> A
~~~

Common CRO changes: shorter forms, clearer CTA, faster pages, reviews near the button, guest checkout.

## Useful page metrics

| Metric | Formula |
|---|---|
| Bounce rate | Single-page visits / Total visits x 100 |
| Cart abandonment rate | (1 - Purchases / Carts created) x 100 |

Example: 200 carts and 60 purchases. Abandonment = (1 - 60/200) x 100 = **70%**.

In Google Analytics 4, bounce rate is the share of sessions that were **not engaged**, so it differs from the classic formula.

## What is SEO?

SEO (Search Engine Optimization) means improving a website so it ranks higher in unpaid search results.

~~~mermaid
flowchart LR
    A["Crawling: bot finds the page"] --> B["Indexing: page is stored"] --> C["Ranking: page is ordered in results"]
~~~

## Types of SEO

| Type | Where | Examples |
|---|---|---|
| On-page | Content on your page | Title tag, headings, keywords, image alt text, internal links |
| Off-page | Outside your site | Backlinks, brand mentions, reviews |
| Technical | How the site is built | Speed, mobile-friendly, sitemap, HTTPS |

## On-page checklist

- Main keyword in the title tag and H1
- Clear meta description (it helps clicks, not ranking directly)
- Short, readable URL
- Headings in order (H1, H2, H3)
- Alt text on images
- Internal links to related pages
- Content that fully answers the search

## Backlinks

A backlink is a link from another site to yours. It works like a vote of trust. One link from a respected, related site is worth more than many weak ones.

## White hat vs black hat

| Point | White hat | Black hat |
|---|---|---|
| Method | Follows search engine rules | Breaks the rules |
| Examples | Useful content, natural links | Keyword stuffing, hidden text, buying links |
| Result | Slow but lasting | Fast but risks a penalty |

## Core Web Vitals

| Metric | Measures | Good score |
|---|---|---|
| LCP | Loading speed | 2.5 seconds or less |
| INP | Response to clicks and taps | 200 ms or less |
| CLS | Layout movement | 0.1 or less |

## Interview questions

**1. What is the difference between on-page and off-page SEO?**

On-page is what you change on your own page. Off-page is trust built outside, mainly backlinks.

**2. How does a search engine work?**

It crawls pages, indexes them, then ranks them for each search.

**3. UI or UX: which matters more?**

Both matter, but good looks cannot save a site that is hard to use.

**4. How would you improve a page with a high bounce rate?**

Check speed, mobile view and whether the content matches what the visitor searched for. Then test changes.
