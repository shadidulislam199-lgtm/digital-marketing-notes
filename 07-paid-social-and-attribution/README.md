# Week 7: Paid Social, Analytics and Attribution

[Back to main page](../README.md)

## Why pay on social media?

Organic posts reach only part of your followers. Paid ads reach chosen people quickly and at a larger scale.

## Structure of a campaign

~~~mermaid
flowchart TD
    A["Campaign: objective"] --> B["Ad set: audience, budget, schedule, placement"]
    B --> C["Ad 1: image"]
    B --> D["Ad 2: video"]
~~~

## Objectives

| Funnel stage | Objective | Main KPI |
|---|---|---|
| Top | Awareness | Reach, CPM |
| Middle | Traffic, engagement, leads | CTR, CPC, cost per lead |
| Bottom | Sales | CPA, ROAS |

## Targeting

| Audience | Meaning | Example |
|---|---|---|
| Core | Chosen by age, place, interest | Women 20-35 in Dhaka who like baking |
| Custom | People who already know you | Website visitors, customer list |
| Lookalike | New people similar to your customers | People similar to past buyers |

**Retargeting** means showing ads to people who visited but did not buy. It often converts well because they already know the brand.

## Ad formats

| Format | Good for |
|---|---|
| Image | A simple, clear offer |
| Video | Showing how it works |
| Carousel | Many products |
| Story / Reel | Full-screen mobile view |
| Lead form | Collecting contacts without leaving the app |

## Bidding types

| Type | You pay for |
|---|---|
| CPM | 1000 impressions |
| CPC | A click |
| CPA | An action, such as a sale |

## Social media metrics

| Metric | Formula |
|---|---|
| Engagement rate | Engagements / Reach x 100 |
| Frequency | Impressions / Reach |
| CTR | Clicks / Impressions x 100 |

Some teams divide engagements by followers instead of reach. Always say which one you used.

Example: 60,000 impressions and 20,000 reach give a frequency of **3**. If frequency keeps rising while CTR falls, people are tired of the ad. This is **ad fatigue**, so change the creative.

## Attribution

Attribution decides which channel gets credit for a sale.

Example journey, sale value 1,000 Tk:

~~~mermaid
flowchart LR
    A["Facebook ad"] --> B["Google search"] --> C["Email"] --> D["Sale: 1,000 Tk"]
~~~

| Model | Credit |
|---|---|
| First-click | Facebook gets 1,000 Tk |
| Last-click | Email gets 1,000 Tk |

| Model | Good side | Weak side |
|---|---|---|
| First-click | Shows what brings new people | Ignores what closes the sale |
| Last-click | Simple, shows what closes | Ignores what started the interest |

If this shop used only last-click, it might stop the Facebook ads and later lose its email sales too. Week 12 covers models that share the credit.

## More from class

### Organic vs paid reach

| Point | Organic | Paid |
|---|---|---|
| Who sees it | Mostly followers | People you choose |
| Speed | Slow | Fast |
| Cost | Time and content | Ad budget |

Organic reach on many platforms has fallen, so brands often need some paid support.

### Ads by platform

| Platform | Formats | Good for |
|---|---|---|
| Facebook, Instagram | Image, video, carousel, collection | B2C, awareness |
| YouTube | Skippable and non-skippable video | Stories, demos |
| LinkedIn | Sponsored content, message ads | B2B |
| TikTok | In-feed short video | Young audience |

### Four kinds of targeting

| Kind | Based on |
|---|---|
| Demographic | Age, gender, place, job |
| Interest | Pages and topics they like |
| Behavioral | Purchases, device use |
| Custom audience | Your customer list or website visitors |

### Budget control

- **Daily budget:** about how much to spend each day
- **Lifetime budget:** total for the whole campaign

### Improving with data

~~~mermaid
flowchart LR
    A["Measure"] --> B["Analyze"] --> C["Adjust"] --> A
~~~

Adjust the audience, the creative, then the bid and budget. Compare results with the goal and with past campaigns.

### Attribution practice

A customer sees a shop on Instagram, later reads its blog, then clicks a Google ad and buys.

| Model | Credit | Best for | Weak point |
|---|---|---|---|
| First-click | Instagram | Judging awareness ads | Ignores later steps |
| Last-click | Google ad | Judging closing ads | Ignores earlier steps |

### Planning a simple ad campaign

| Part | Example |
|---|---|
| Product | Online spoken English course |
| Audience | Students 18-25 in Bangladesh who want jobs |
| Platform | Facebook, because many of them use it |
| Objective | 60 sign-ups in 20 days |
| Headline | "Speak English with confidence in 60 days" |
| Message and CTA | "Live classes in the evening. Book a free trial." |
| Budget | 12,000 Tk, 600 Tk per day for 20 days |
| Expected CPA | 12,000 / 60 = 200 Tk |

## Interview questions

**1. What is retargeting?**

Showing ads to people who already visited or interacted but did not convert.

**2. What is a lookalike audience?**

New people whose behavior is similar to your existing customers.

**3. What is ad fatigue and how do you fix it?**

People see the same ad too often and stop responding. Change the creative or widen the audience.

**4. What is wrong with last-click attribution?**

It gives all credit to the final step, so channels that create awareness look useless.

**5. What is the difference between organic and paid reach?**

Organic is seen naturally, mostly by followers. Paid is shown to chosen people for money.

**6. When would you use CPM, CPC and CPA?**

CPM for awareness, CPC for traffic, CPA for sales or sign-ups.
