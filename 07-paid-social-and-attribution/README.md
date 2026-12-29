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

## Interview questions

**1. What is retargeting?**

Showing ads to people who already visited or interacted but did not convert.

**2. What is a lookalike audience?**

New people whose behavior is similar to your existing customers.

**3. What is ad fatigue and how do you fix it?**

People see the same ad too often and stop responding. Change the creative or widen the audience.

**4. What is wrong with last-click attribution?**

It gives all credit to the final step, so channels that create awareness look useless.
