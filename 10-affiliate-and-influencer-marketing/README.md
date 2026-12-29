# Week 10: Affiliate and Influencer Marketing

[Back to main page](../README.md)

## Quick recap

- Affiliate = paid for results. Influencer = usually paid a fee for reach and trust.
- Four players: merchant, affiliate, network, customer.
- Commission = price x rate.
- EPC = commission / clicks x 100.
- Involved affiliates are trusted most because they use the product.

## Affiliate marketing

A partner promotes your product and earns a commission for each result.

~~~mermaid
flowchart LR
    A["Affiliate shares link"] --> B["Customer clicks"] --> C["Cookie or ID is saved"] --> D["Customer buys"] --> E["Affiliate gets commission"]
~~~

| Player | Role |
|---|---|
| Merchant | Owns the product |
| Affiliate | Promotes it |
| Network | Connects both and tracks sales (optional) |
| Customer | Buys |

## Commission models

| Model | Paid for |
|---|---|
| Pay per sale | A completed sale |
| Pay per lead | A sign-up or form |
| Pay per click | A click |

Pay per sale has the lowest risk for the merchant, because payment comes only after a sale.

## Tracking

| Method | How it works |
|---|---|
| Affiliate link | A unique ID in the URL, such as ?ref=rafi |
| Cookie | Saved in the browser for a set time |
| Coupon code | "RAFI10" shows who sent the buyer |
| Server-side | Sale is recorded by the server, not only the browser |

**Cookie window**: the time in which a sale still counts. With a 30-day window, a purchase on day 20 pays the affiliate, and day 35 does not.

Fraud to watch: fake clicks, cookie stuffing, and bidding on the brand's own name.

## Influencer marketing

Working with people who have a trusted audience.

| Type | Followers (approx.) | Strength |
|---|---|---|
| Nano | 1K-10K | Very close to followers |
| Micro | 10K-100K | Good engagement, niche |
| Macro | 100K-1M | Wide reach |
| Mega | 1M+ | Mass awareness, high cost |

These ranges vary between sources.

## Influencer strategy

~~~mermaid
flowchart TD
    A["Set goal"] --> B["Find matching influencers"] --> C["Check audience and engagement"] --> D["Agree terms and brief"] --> E["Publish with disclosure"] --> F["Measure ROI"]
~~~

What to check before choosing:

- Does the audience match our customer?
- Is the engagement real? Many followers with few comments is a warning sign.
- Does the style fit the brand?
- Has the person had recent problems?

Sponsored posts must be marked clearly, such as #ad.

## Affiliate vs influencer

| Point | Affiliate | Influencer |
|---|---|---|
| Payment | Per result | Usually a fixed fee |
| Main goal | Sales | Awareness and trust |
| Risk for brand | Low | Higher |
| Measuring | Easy | Harder |

A mix is common: a small fixed fee plus commission.

## ROI measurement

Engagement rate = (Likes + Comments) / Followers x 100

Example: 40,000 followers, 1,800 likes, 200 comments. Rate = 2,000 / 40,000 x 100 = **5%**.

ROI = (Profit - Cost) / Cost x 100

Example: an influencer costs 30,000 Tk. The coupon brings 120 sales with 400 Tk profit each.

- Profit = 120 x 400 = 48,000 Tk
- ROI = (48,000 - 30,000) / 30,000 x 100 = **60%**

## More from class

### Short history

| Year | Event |
|---|---|
| 1994 | William J. Tobin's PC Flowers & Gifts runs an early web affiliate program |
| 1996 | Amazon Associates starts |
| 2000s | Affiliate networks grow |
| Today | Bloggers and influencers earn from affiliate links |

It is called **pay-for-performance**: the merchant pays only for a result.

### What each player does

| Player | Tasks |
|---|---|
| Merchant (advertiser) | Sets commission, gives banners and links, delivers the order |
| Affiliate (publisher) | Brings visitors from a blog, page or channel |
| Network | Tracks clicks, reports, and pays affiliates |
| Customer | Buys. Without a sale or lead there is no commission |

Well-known programs: Amazon Associates, CJ Affiliate, Rakuten Advertising, ShareASale (part of Awin).

### Three types of affiliate

| Type | Connection to the product | Trust |
|---|---|---|
| Unattached | None, only runs ads | Low |
| Related | Knows the topic but does not use the product | Medium |
| Involved | Uses and recommends it | High |

### Types of affiliate site

| Type | Idea |
|---|---|
| Shopping | Many brands in one place |
| Coupon or deal | Discounts |
| Comparison | Prices side by side |
| Loyalty or rewards | Gives part of the commission back to the buyer |
| Content | People come to read or watch |
| Blog or forum | Reviews with links |

### The math

| Name | Formula |
|---|---|
| Commission | Sale price x Commission rate |
| Conversion rate | Sales / Clicks x 100 |
| EPC (per 100 clicks) | Total commission / Total clicks x 100 |
| Merchant ROI | (Revenue - Commission) / Commission x 100 |

Example: a bag costs 1,500 Tk, the commission is 10%, and 2,500 clicks bring 50 sales.

| Step | Calculation | Result |
|---|---|---|
| Commission per sale | 1,500 x 10% | 150 Tk |
| Total commission | 50 x 150 | 7,500 Tk |
| Conversion rate | 50 / 2,500 x 100 | 2% |
| EPC | 7,500 / 2,500 x 100 | 300 Tk per 100 clicks |
| Revenue | 50 x 1,500 | 75,000 Tk |
| Merchant ROI | (75,000 - 7,500) / 7,500 x 100 | 900% |

This class ROI looks very high because it leaves out the cost of the product. Real profit is lower.

**Why EPC matters:** an offer with a lower commission rate can still earn more per click if it converts better.

### Advantages and disadvantages

| Side | Advantages | Disadvantages |
|---|---|---|
| Merchant | Pays for results, reaches niche audiences, gains visibility | Hard to control, false claims, brand damage |
| Affiliate | Low start cost, no stock, flexible work | High competition, no control of price, income not certain |

### Protecting the brand

- Check affiliates before accepting them
- Write clear rules on what they may say
- Require disclosure of affiliate links
- Watch for strange clicks and remove bad partners

## Practice problems

Try each one first. Then open the answer.

### Problem 1: Commission practice

1. A course costs $200 with 25% commission. Find the commission per sale, and for 15 sales.
2. An affiliate sends 4,500 clicks and gets 90 sales. Find the conversion rate. How many sales would 9,000 clicks bring at the same rate?

<details>
<summary><b>Show answer</b></summary>

1. 200 x 25% = **$50** per sale. 15 x 50 = **$750**.
2. 90 / 4,500 x 100 = **2%**. 9,000 x 2% = **180 sales**.

</details>

### Problem 2: GreenLeaf case

GreenLeaf sells home products. 10 affiliates bring 8,500 clicks and 170 sales. The average order is $60 and commission is 12%. Find everything you can.

<details>
<summary><b>Show answer</b></summary>

| Item | Calculation | Answer |
|---|---|---|
| Conversion rate | 170 / 8,500 x 100 | 2% |
| Commission per sale | 60 x 12% | $7.20 |
| Total commission | 170 x 7.20 | $1,224 |
| Revenue | 170 x 60 | $10,200 |
| EPC | 1,224 / 8,500 x 100 | $14.40 per 100 clicks |
| Merchant ROI | (10,200 - 1,224) / 1,224 x 100 | 733.3% |

Remember that product cost is not included, so the real profit is lower.

</details>

### Problem 3: Quick math

1. A $45 product pays 20%. Commission?
2. 3,000 clicks, 90 sales. Conversion rate?
3. Total commission is $540 for those clicks. EPC?
4. Revenue $12,000, commissions $1,800. Merchant ROI?

<details>
<summary><b>Show answer</b></summary>

1. 45 x 20% = **$9**
2. 90 / 3,000 x 100 = **3%**
3. 540 / 3,000 x 100 = **$18 per 100 clicks**
4. (12,000 - 1,800) / 1,800 x 100 = **566.7%**

</details>

### Problem 4: Affiliate proposal

FitLife, an online fitness platform for students and young professionals, wants an affiliate partner. Choose one type and explain.

<details>
<summary><b>Show answer</b></summary>

| Part | Proposal |
|---|---|
| Affiliate type | Involved affiliate: a fitness blogger or YouTuber who uses FitLife |
| Approach | A 30-day "I tried FitLife" video series with a tracking link and code |
| Payment | 15% for each paid membership |
| Rule | Must say clearly that the link is an affiliate link |

**Two reasons**

1. **Trust:** followers see real use, so they believe it.
2. **Low risk:** FitLife pays only when someone joins.

</details>

## Group work and discussion

These have no single correct answer. The answers below are samples.

**1. What can go wrong if a merchant does not check its affiliates?**

<details>
<summary><b>Show sample answer</b></summary>

- False claims, such as "100% cure"
- Fake clicks or fake leads
- The brand appears on bad websites
- Customers lose trust, and the merchant may face legal trouble

**Prevention:** check the affiliate first, write clear rules, and review the traffic every month.

</details>

**2. Could affiliate marketing work for a brand you follow?**

<details>
<summary><b>Show sample answer</b></summary>

Sample: an online bookshop. **Yes**, because book reviewers already recommend books, the product is easy to link, and the shop pays only after a sale.

It fits less well when the profit per sale is very small or the sale happens only by phone, because tracking is hard.

</details>

**3. Which affiliate type would you trust most: unattached, related or involved?**

<details>
<summary><b>Show sample answer</b></summary>

**Involved**, because this person has used the product and can speak about good and bad sides. It is still important that they say they earn a commission.

</details>

**4. As a merchant, would you pay per sale, per lead or per click?**

<details>
<summary><b>Show sample answer</b></summary>

| Model | Best when | Risk for the merchant |
|---|---|---|
| Per sale | You sell online directly | Lowest |
| Per lead | You sell services, such as coaching | Medium: leads may be weak |
| Per click | You want traffic quickly | Highest: clicks may not buy |

For a new shop, pay per sale is usually the safest.

</details>

**5. Activity: Design your own affiliate program.**

<details>
<summary><b>Show sample answer</b></summary>

| Part | Sample |
|---|---|
| Business | "Pora Lekha", an invented shop selling study planners at 500 Tk |
| Payment model | Pay per sale |
| Commission | 12% = 60 Tk per sale. Enough to interest affiliates, and it still leaves profit |
| Affiliate 1 | Student YouTubers (involved) |
| Affiliate 2 | Study-tips blogs (related) |
| Expected clicks | 3,000 a month |
| Conversion rate | 2% = 60 sales |
| Revenue | 60 x 500 = 30,000 Tk |
| Commission cost | 60 x 60 = 3,600 Tk |
| Merchant ROI | (30,000 - 3,600) / 3,600 x 100 = 733.3% (product cost not included) |

**Rules:** affiliates must show that the link is an affiliate link, and must not promise better grades.

</details>

## Interview questions

**1. How does affiliate marketing work?**

A partner shares a unique link, the sale is tracked, and the partner earns a commission.

**2. Micro or mega influencer for a small brand?**

Usually micro: lower cost, a focused audience and often better engagement.

**3. How do you measure an influencer campaign?**

Use unique links and coupon codes, then compare profit with cost.

**4. What is a cookie window?**

The period after a click in which a sale still earns the affiliate a commission.

**5. What is EPC?**

Earnings per click, often shown per 100 clicks. It lets affiliates compare offers fairly.

**6. Which type of affiliate is most trusted?**

The involved affiliate, because they really use the product.

**7. What is the main risk for a merchant?**

Bad affiliates who make false claims or send fake traffic. Vetting and clear rules reduce it.
