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

## More from class: the digital marketing plan

The class slides for this week focused on writing a full plan with **SOSTAC**, a planning system created by PR Smith.

~~~mermaid
flowchart LR
    S["Situation"] --> O["Objectives"] --> T["Strategy"] --> C["Tactics"] --> A["Actions"] --> K["Control"]
    K --> S
~~~

| Letter | Question |
|---|---|
| S: Situation analysis | Where are we now? |
| O: Objectives | Where do we want to go? |
| S: Strategy | How do we get there? |
| T: Tactics | What exactly will we use? |
| A: Actions | Who does what, and when? |
| C: Control | Are we on track? |

The digital plan must support the marketing plan, and the marketing plan must support the business plan.

### 1. Situation analysis

Study customers, competitors, partners, your own skills, past results and market trends. A **SWOT** table (strengths, weaknesses, opportunities, threats) is a useful summary.

### 2. Objectives

**The Big 4:** sales, profit, customer satisfaction and brand value.

**The 5 Ss:**

| S | Goal | Example |
|---|---|---|
| Sell | Grow sales | 15% more online orders |
| Serve | Add value | Live order tracking |
| Speak | Talk with customers | Polls, chat |
| Save | Cut cost | FAQ page reduces calls |
| Sizzle | Build the brand online | A fun product quiz |

**The RACE framework:**

~~~mermaid
flowchart LR
    R["Reach: get seen"] --> A["Act: interact"] --> C["Convert: buy"] --> E["Engage: stay loyal"]
~~~

| Objective type | About | Example |
|---|---|---|
| Marketing objective | What people do | Sales, visits, conversions |
| MarComms objective | What people think or feel | Awareness, preference, NPS |

**NPS** (Net Promoter Score) = % promoters - % detractors. Promoters score 9-10 and detractors score 0-6 when asked if they would recommend you. If 60% are promoters and 15% are detractors, NPS = 45.

### 3. Strategy

Strategy is the big picture. The memory list is **TOPPP SITE**:

| Letter | Part |
|---|---|
| T | Target markets |
| O | Objectives |
| P | Positioning |
| P | Processes |
| P | Partnership |
| S | Sequence |
| I | Integration |
| T | Tactical tools |
| E | Engagement |

Digital channels are more likely to **replace** older ones when customers have good internet access, the internet offers better value, and the product can be delivered online and standardized. Music is a good example.

### 4. Tactics

| Strategy | Tactics |
|---|---|
| Long-term | Short-term |
| Direction | Tools and details |
| "Become the first choice for students" | "Run Reels every Tuesday in January" |

### 5. Actions

- Make a small project plan for each tactic: task, person, date, cost
- **Internal marketing:** motivate and train your own staff
- **Risk plan:** list what could go wrong, rate its chance and impact, prepare a backup
- After the campaign, review what was learned

| Risk | Chance | Impact | Backup |
|---|---|---|---|
| Website goes down on sale day | Medium | High | Test the load, keep a backup host |
| Influencer cancels | Low | Medium | Keep a second name ready |

### 6. Control

Decide what is measured, who measures it, how often, and who acts on it. If results miss the target, take **corrective action**: change the tactics or the strategy.

### The 3 Ms (resources)

| M | Meaning |
|---|---|
| Men (and women) | People, inside or outsourced |
| Money | Budget and expected ROI |
| Minutes | Time, including testing |

### Short SOSTAC example: online bookshop

| Step | Plan |
|---|---|
| Situation | 2,000 visits a month, 1% buy, rivals deliver faster |
| Objective | Raise the conversion rate from 1% to 2% in 4 months |
| Strategy | Target university students as the "next-day book" shop |
| Tactics | SEO for book titles, Instagram Reels, cart reminder emails |
| Actions | Rafi: SEO by week 2. Tania: 3 Reels a week |
| Control | Check the conversion rate every Monday, change what is weak |

### Analytics terms from class

| Term | Meaning |
|---|---|
| Referring site | The site a visitor came from |
| Stickiness | How long or how often people stay and return |
| Repeat visits | Visitors who come back |
| Multivariate test | Tests several changes together, needs more traffic than A/B |
| Feedback tools | Surveys, page ratings, satisfaction forms |

## Interview questions

**1. How do you run an A/B test?**

Make a hypothesis, change one thing, split visitors randomly, wait for enough data, check significance, use the winner.

**2. What are UTM tags?**

Labels in a link that show the source, medium and campaign of a visitor.

**3. Traffic went up but sales did not. What do you check?**

Traffic quality by channel, landing page match, device problems and whether tracking works.

**4. Which attribution model is best?**

It depends on the goal. Data-driven is useful with enough data. Compare models before cutting any budget.

**5. What is SOSTAC?**

A planning system: Situation, Objectives, Strategy, Tactics, Actions, Control.

**6. What is the difference between strategy and tactics?**

Strategy is the long-term direction. Tactics are the short-term tools and steps.

**7. What are the 5 Ss?**

Sell, Serve, Speak, Save and Sizzle.

**8. What does RACE stand for?**

Reach, Act, Convert, Engage.

**9. A/B or multivariate test?**

A/B compares two versions and is good for most sites. Multivariate tests many combinations and needs much more traffic.
