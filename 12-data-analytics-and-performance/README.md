# Week 12: Data Analytics and Performance Measurement

[Back to main page](../README.md)

## Why analytics?

It shows what happened, why it happened and what to do next.

| Type | Question | Example |
|---|---|---|
| Descriptive | What happened? | Sales fell 10% |
| Diagnostic | Why? | Mobile checkout had an error |
| Predictive | What may happen? | Sales will rise before Eid |
| Prescriptive | What should we do? | Fix checkout, raise the Eid budget |

## Tools

| Tool | Used for |
|---|---|
| Google Analytics 4 | Website and app behavior |
| Google Search Console | Search performance |
| Google Tag Manager | Adding tracking tags without editing code each time |
| Looker Studio | Dashboards |
| Meta Ads Manager | Facebook and Instagram ads |
| Hotjar, Microsoft Clarity | Heatmaps and session recordings |

GA4 is **event-based**: page views, clicks and purchases are all recorded as events.

## UTM tags

UTM tags are added to a link to show where the visitor came from.

~~~text
https://shop.com/?utm_source=facebook&utm_medium=paid&utm_campaign=eid_sale
~~~

| Tag | Shows |
|---|---|
| utm_source | Where: facebook |
| utm_medium | How: paid |
| utm_campaign | Which campaign: eid_sale |

## KPIs by goal

| Goal | KPIs |
|---|---|
| Awareness | Reach, impressions, CPM |
| Engagement | CTR, engagement rate |
| Conversion | Conversion rate, CPA, ROAS |
| Loyalty | Repeat purchase rate, CLV |

## Reporting

A good report has five parts:

1. Goal
2. Result compared with the target
3. Main reason
4. What we learned
5. Next action

- Weak: "CTR was 1.2%."
- Better: "CTR fell from 2% to 1.2% because the same image ran for 6 weeks. We will test 2 new images."

Two warnings:

- **Correlation is not causation.** Ice cream sales and swimming both rise in summer, but one does not cause the other.
- **Averages hide details.** Split by device, channel and new or returning visitors.

## A/B testing

Compare two versions with similar groups at the same time, changing one thing.

~~~mermaid
flowchart LR
    A["Visitors"] --> B["50% see version A"]
    A --> C["50% see version B"]
    B --> D["Compare conversion rate"]
    C --> D
    D --> E["Use the winner"]
~~~

| Version | Visitors | Sales | Rate |
|---|---|---|---|
| A: "Submit" | 5,000 | 150 | 3% |
| B: "Get my discount" | 5,000 | 200 | 4% |

Lift = (4 - 3) / 3 x 100 = **33.3%**

For this test the p-value is about 0.007. That is below 0.05, so the difference is **statistically significant**, meaning it is unlikely to be only luck.

Rules:

- Decide the goal and sample size first
- Change one thing at a time
- Run for full weeks
- Do not stop early because one side is ahead

## Multi-channel attribution

Journey with 4 steps and a sale of 1,000 Tk: Facebook, Google search, Blog, Email.

| Model | Facebook | Google | Blog | Email |
|---|---|---|---|---|
| First-click | 1,000 | 0 | 0 | 0 |
| Last-click | 0 | 0 | 0 | 1,000 |
| Linear | 250 | 250 | 250 | 250 |
| Position-based (40-20-40) | 400 | 100 | 100 | 400 |

| Model | Idea |
|---|---|
| Time decay | More credit to steps closer to the sale |
| Data-driven | Uses your real data to share the credit |

Google Analytics 4 now uses data-driven and last-click models. It removed first-click, linear, time decay and position-based in 2023, but the ideas are still asked about.

## Interview questions

**1. How do you run an A/B test?**

Make a hypothesis, change one thing, split visitors randomly, wait for enough data, check significance, use the winner.

**2. What are UTM tags?**

Labels in a link that show the source, medium and campaign of a visitor.

**3. Traffic went up but sales did not. What do you check?**

Traffic quality by channel, landing page match, device problems and whether tracking works.

**4. Which attribution model is best?**

It depends on the goal. Data-driven is useful with enough data. Compare models before cutting any budget.
