# Week 12: Data Analytics and Performance Measurement

[Back to main page](../README.md)

## Quick recap

- SOSTAC: Situation, Objectives, Strategy, Tactics, Actions, Control.
- SWOT: strengths and weaknesses are inside. Opportunities and threats are outside.
- Strategy = long-term direction. Tactics = short-term steps.
- A/B test: change one thing, wait for enough data.
- UTM tags show where visitors came from.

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

### SWOT and the four strategies (TOWS)

| | Helpful | Harmful |
|---|---|---|
| **Inside the company** | Strengths | Weaknesses |
| **Outside the company** | Opportunities | Threats |

After the SWOT, combine the parts to make strategies:

| Strategy | Combine | Idea |
|---|---|---|
| SO | Strength + Opportunity | Attack: use what we do well to grow |
| ST | Strength + Threat | Defend: use what we do well to stay safe |
| WO | Weakness + Opportunity | Improve: use the chance to fix a weakness |
| WT | Weakness + Threat | Protect: reduce weakness and avoid danger |

### KPI pyramid

Different people need different numbers.

| Level | Who reads it | Examples |
|---|---|---|
| Top | Owner, directors | ROI, sales, market share, NPS |
| Middle | Managers | Conversion rate, leads, cost per order |
| Bottom | Analytics team | Page views, time on page, likes, A/B results |

### Sales funnel with numbers

~~~mermaid
flowchart TD
    A["Visitors: 2,000 a month"] -->|10%| B["Leads: 200"] -->|25%| C["Qualified leads: 50"] -->|20%| D["Customers: 10"] --> E["10 x 5,000 Tk = 50,000 Tk a month"]
~~~

Yearly sales = 50,000 x 12 = **600,000 Tk**.

Working backward is very useful for planning. To get 20 customers: 20 / 20% = 100 qualified leads, 100 / 25% = 400 leads, 400 / 10% = **4,000 visitors**.

### Gantt chart

A table that shows which activity runs in which month.

| Tactic | Jan | Feb | Mar | Budget (Tk) |
|---|---|---|---|---|
| Website update | X | X | | 25,000 |
| Social media | X | X | X | 30,000 |
| Email | | X | X | 10,000 |

## Practice problems

Try each one first. Then open the answer.

### Problem 1: SWOT and strategies for FitLife Gym

FitLife Gym is near three universities. It has affordable plans, experienced trainers, links with student clubs and loyal members. Its budget and space are small and its app has few features. Interest in fitness is growing, and it could work with universities and influencers. But big gym chains with discounts and cheap online platforms have arrived.

Make the SWOT and one SO, ST, WO and WT strategy.

<details>
<summary><b>Show answer</b></summary>

**SWOT**

| Strengths | Weaknesses |
|---|---|
| Near three universities | Small marketing budget |
| Experienced trainers | Small space |
| Links with student clubs, loyal members | App has few features |

| Opportunities | Threats |
|---|---|
| Growing interest in fitness | Big chains with heavy discounts |
| Partnership with universities | Cheap online platforms |
| Fitness influencers | Rivals' advanced apps |

**Strategies**

| Type | Strategy |
|---|---|
| SO | Use student club links to run a "Campus Fitness Month" with the universities |
| ST | Offer trainer-made personal plans that discount chains and apps cannot easily copy |
| WO | Work with small local influencers on free membership or commission, to reach people with a small budget |
| WT | Do not fight on price. Focus on small-group classes for students and improve only the most used app feature: booking |

**Tip:** strengths and weaknesses are inside the business. Opportunities and threats are outside. Big gym chains are a threat, not a weakness.

</details>

### Problem 2: Funnel planning

A company has 1,600 visitors a month. 10% become leads, 25% of leads are qualified, and 25% of those buy. The average sale is £10,000. Find monthly customers and yearly sales.

<details>
<summary><b>Show answer</b></summary>

| Step | Calculation | Result |
|---|---|---|
| Leads | 1,600 x 10% | 160 |
| Qualified leads | 160 x 25% | 40 |
| Customers | 40 x 25% | 10 a month |
| Yearly customers | 10 x 12 | 120 |
| Yearly sales | 120 x 10,000 | £1,200,000 |

**Extra thought:** raising the last step from 25% to 30% gives 12 customers a month without any new visitors.

</details>

### Problem 3: Which part of SOSTAC?

(a) "Raise online sales by 15% in 6 months" (b) "Rivals deliver in one day" (c) "Check the conversion rate every Monday" (d) "Post three Reels a week" (e) "Become the first choice for students" (f) "Tania makes the video by 5 March"

<details>
<summary><b>Show answer</b></summary>

| Statement | Part |
|---|---|
| a | Objectives |
| b | Situation |
| c | Control |
| d | Tactics |
| e | Strategy |
| f | Actions |

</details>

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
