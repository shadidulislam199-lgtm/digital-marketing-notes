# Week 4: Website Optimization and SEO

[Back to main page](../README.md)

## Quick recap

- Good site: fast, mobile-friendly, simple, one clear CTA.
- UI = how it looks. UX = how it feels to use.
- Four SEO types: on-page, off-page, technical, local.
- For Google Maps, use local SEO and a Google Business Profile.
- CRO = more sales from the same visitors.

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

## More from class

### Types of website by goal

| Type | Main job | Example |
|---|---|---|
| E-commerce | Convert visitors into buyers | Online shop |
| Portfolio | Show work and build authority | Designer's site |
| Lead generation | Collect contacts | Coaching center with a free class form |

### Important pages

| Page | Purpose |
|---|---|
| Home | Says who you are in about 10 seconds |
| About | Builds trust |
| Product or service | Explains the offer |
| Pricing | Makes choosing easy |
| Checkout | Finishes the sale with few steps |
| Thank you | Confirms, and suggests the next step |
| Contact, privacy policy, FAQ | Support and trust |

### Four types of SEO

| Type | Purpose | Key work |
|---|---|---|
| On-page | Make each page clear | Titles, headings, alt text, internal links |
| Off-page | Build authority | Backlinks, guest posts, mentions |
| Technical | Help crawling and indexing | Sitemap, speed, mobile, HTTPS |
| **Local** | Appear in nearby searches and Maps | Google Business Profile, reviews, NAP |

### Local SEO

**NAP** means Name, Address, Phone. It must be the same everywhere.

Setting up a Google Business Profile:

1. Claim and verify the business
2. Fill in NAP, hours and the correct category
3. Add good photos
4. Ask for reviews and reply to all of them
5. Post updates and check the insights

Google ranks local results by **relevance, distance and prominence**.

### Practice: finding the SEO type

A small clinic's website has these problems.

| Problem | Type | Fix |
|---|---|---|
| No title tags | On-page | Write a clear title for each page |
| Slow pages | Technical | Compress images, use caching |
| Hard to use on a phone | Technical | Responsive design |
| No sitemap | Technical | Submit an XML sitemap |
| No backlinks | Off-page | Get listed on trusted health sites |
| Not on Google Maps | Local | Create a Business Profile |

With a small budget, start with the Business Profile, because it is free, quick and brings nearby customers.

### Five principles of good design

| Principle | Meaning |
|---|---|
| Consistency | Same buttons and fonts everywhere |
| Visibility | Main actions are easy to see |
| Feedback | The site responds to each action |
| Simplicity | Few choices, no clutter |
| Accessibility | Usable by everyone |

### Website testing

| Test | Checks |
|---|---|
| Functional | Do buttons, forms and database queries work? |
| Configuration | Does it work on different browsers and devices? |
| Performance | Does it stay fast with many users? |
| Security | Is it safe from SQL injection and XSS? |
| Usability | Can people use it easily? |

Usability testing methods:

| Method | How |
|---|---|
| Hallway testing | Ask a few nearby people to try it |
| Remote testing | Watch users in their own place |
| Usability lab | A controlled session with an observer |
| Heuristic evaluation | An expert checks it against design rules |

### More CRO metrics

| Metric | Meaning |
|---|---|
| Exit rate | Share of visits to a page that ended there |
| Revenue per visitor | Revenue / Visitors |

Bounce is leaving after only one page. Exit is the last page of any visit.

## Practice problems

Try each one first. Then open the answer.

### Problem 1: Restaurant website SEO

A restaurant website has six problems: missing title tags and meta descriptions, slow pages, no XML sitemap, no backlinks, no Google Business Profile, and it is not mobile-friendly.

1. Find the SEO type of each problem.
2. Give one solution for each.
3. Which should be fixed first, and why?
4. Which SEO type helps it appear on Google Maps?

<details>
<summary><b>Show answer</b></summary>

**Parts 1 and 2**

| Problem | SEO type | Solution |
|---|---|---|
| Missing title tags and meta descriptions | On-page | Write one for each page, such as "Biryani Restaurant in Mirpur" |
| Slow pages | Technical | Compress images, use caching |
| No XML sitemap | Technical | Create one and submit it in Search Console |
| No backlinks | Off-page | Ask food bloggers and local sites to link |
| No Google Business Profile | Local | Create, verify and complete it |
| Not mobile-friendly | Technical | Use a responsive design |

**Part 3: what first?**

Start with the **Google Business Profile**. It is free and quick, and people nearby search on Maps when they are hungry.

| Order | Task | Reason |
|---|---|---|
| 1 | Google Business Profile | Free, quick, brings local customers |
| 2 | Mobile-friendly design | Many people search for food on phones |
| 3 | Titles and descriptions | Quick, helps ranking and clicks |
| 4 | Speed | Slow pages lose visitors |
| 5 | Sitemap | Easy, do it along with the others |
| 6 | Backlinks | Important, but takes months |

If the question is only about the website itself, mobile and speed are also good first answers. What matters is a clear reason.

**Part 4**

**Local SEO:** complete the profile, keep Name, Address and Phone the same everywhere, add photos and collect reviews.

</details>

### Problem 2: Which website type?

Choose e-commerce, portfolio or lead generation for: (a) a photographer, (b) an online shoe shop, (c) a coaching center offering a free class.

<details>
<summary><b>Show answer</b></summary>

| Case | Type | Why |
|---|---|---|
| Photographer | Portfolio | Needs to show work |
| Shoe shop | E-commerce | Needs to sell directly |
| Coaching center | Lead generation | Needs contact details first |

</details>

### Problem 3: Many visitors, few buyers

An online shop gets 10,000 visitors a month, but only 100 buy. 400 people add something to the cart. What is wrong and what would you test?

<details>
<summary><b>Show answer</b></summary>

- Conversion rate = 100 / 10,000 x 100 = **1%**
- Cart abandonment = (1 - 100/400) x 100 = **75%**

Two weak points:

1. Only 4% add to cart, so product pages may be weak. Test better photos, reviews and a clearer price.
2. 75% leave the cart. Show delivery cost early, allow guest checkout and add payment options.

Test one change at a time.

</details>

## Interview questions

**1. What is the difference between on-page and off-page SEO?**

On-page is what you change on your own page. Off-page is trust built outside, mainly backlinks.

**2. How does a search engine work?**

It crawls pages, indexes them, then ranks them for each search.

**3. UI or UX: which matters more?**

Both matter, but good looks cannot save a site that is hard to use.

**4. How would you improve a page with a high bounce rate?**

Check speed, mobile view and whether the content matches what the visitor searched for. Then test changes.

**5. What are the four types of SEO?**

On-page, off-page, technical and local.

**6. A restaurant does not appear on Google Maps. What do you do?**

Create and verify a Google Business Profile, keep NAP the same everywhere, choose the right category and collect reviews.

**7. What is hallway testing?**

A quick usability test with a few people nearby to find obvious problems.
