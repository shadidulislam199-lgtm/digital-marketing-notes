# Week 8: Email Marketing

[Back to main page](../README.md)

## Quick recap

- You own your email list. Never buy one.
- Four stages: Data, Design, Delivery, Discovery.
- Good subject line + one message + one clear CTA.
- Segment = groups. Personalize = one person.
- Delivery, open, click, conversion: each step is smaller than the one before.

## What is email marketing?

Sending useful or promotional emails to people who agreed to receive them.

Why it is valuable: you **own** the list. A social platform can change its rules, but your list stays with you.

## Types of email

| Type | When | Example |
|---|---|---|
| Welcome | After sign-up | "Thanks for joining. Here is 10% off." |
| Newsletter | Regularly | Weekly tips |
| Promotional | During offers | "Eid sale starts today" |
| Transactional | After an action | Order confirmation |
| Abandoned cart | Cart left behind | "You left something behind" |
| Re-engagement | Inactive users | "We miss you" |

## Parts of an effective email

| Part | Tip |
|---|---|
| Sender name | Use a name people recognize |
| Subject line | Short, clear and honest |
| Preview text | Support the subject line |
| Body | One main message, easy to scan |
| CTA | One clear button |
| Footer | Address and unsubscribe link |

- Weak subject: "Newsletter 14"
- Better subject: "3 ways to make your laptop faster"

## List building

- Sign-up form on the website
- **Lead magnet**: a free item in exchange for an email, such as an e-book
- Checkout page with a consent box

| Opt-in | Meaning |
|---|---|
| Single | Added right after the form |
| Double | Must also confirm by email. Smaller list, better quality |

Never buy email lists. The people did not agree, so you get complaints and spam problems.

## Segmentation

Segmentation divides the list into groups so each group gets a relevant message.

| Base | Example |
|---|---|
| Demographic | Students vs professionals |
| Behavior | Bought in the last 30 days |
| Interest | Clicked on "shoes" |
| Stage | New subscriber vs loyal customer |

## Personalization vs segmentation

| Segmentation | Personalization |
|---|---|
| Groups | One person |
| "Offer for all students" | "Hi Rafi, your saved laptop is on sale" |

## Automation

Automation sends emails when something happens.

~~~mermaid
flowchart TD
    A["Customer leaves cart"] --> B["After 1 hour: reminder"]
    B --> C{"Bought?"}
    C -->|Yes| D["Stop and send thanks"]
    C -->|No| E["After 24 hours: answer common doubts"]
    E --> F{"Bought?"}
    F -->|Yes| D
    F -->|No| G["After 3 days: small discount"]
~~~

## Email metrics

| Metric | Formula |
|---|---|
| Bounce rate | Bounced / Sent x 100 |
| Open rate | Opens / Delivered x 100 |
| CTR | Clicks / Delivered x 100 |
| CTOR | Clicks / Opens x 100 |
| Unsubscribe rate | Unsubscribes / Delivered x 100 |

Example: 1,000 sent, 50 bounced, 285 opened, 57 clicked.

| Metric | Calculation | Result |
|---|---|---|
| Delivered | 1,000 - 50 | 950 |
| Bounce rate | 50 / 1,000 x 100 | 5% |
| Open rate | 285 / 950 x 100 | 30% |
| CTR | 57 / 950 x 100 | 6% |
| CTOR | 57 / 285 x 100 | 20% |

Open rate is not fully reliable. Some mail apps, such as Apple Mail with privacy protection, load images automatically and count as an open. Clicks and sales are safer numbers.

**Hard bounce**: permanent, such as a wrong address. Remove it.

**Soft bounce**: temporary, such as a full inbox. Try again later.

## Staying out of spam

- Send only to people who agreed
- Set up SPF, DKIM and DMARC (they prove the sender is real)
- Clean inactive addresses
- Make unsubscribing easy

## More from class

### Six qualities of a good email

| Quality | Meaning |
|---|---|
| Timely | Sent when the reader is likely to care |
| Relevant | Matches the group |
| Valuable | Gives information, a discount or help |
| Actionable | Ends with a clear CTA |
| Personal | From a real name, such as "Maria from Tony's Pizza" |
| Readable | Works on mobile and with images turned off |

### The 3i principles

| Principle | Meaning |
|---|---|
| Initiate | Start from the customer and what they need |
| Iterate | Measure each send and improve the next |
| Integrate | Connect email with other marketing |

### The four-stage process

~~~mermaid
flowchart LR
    A["1. Data: collect, segment, manage"] --> B["2. Design: layout, copy, images"] --> C["3. Delivery: ESP and schedule"] --> D["4. Discovery: reports, split tests"]
    D --> A
~~~

An **ESP** (Email Service Provider) sends bulk email and gives reports. Example: Mailchimp.

### Five ways to avoid spam

1. **Avoid filter triggers:** too many images, too many capitals, attachments, suspicious words
2. **Keep the list active:** email people who engaged in the last 12 months
3. **Stay relevant:** write about things they showed interest in
4. **Show who you are:** use a real name and a reply address, not "noreply"
5. **Never buy or share lists**

Words that can hurt a subject line: "Free", "% off", "Reminder", "Fwd:", and big claims such as "perfect". One such word does not always send an email to spam, but use them with care.

The 12-month limit is the rule taught in class. Real laws differ by country, so check the local rule.

### Collecting subscribers

| Offline | Online |
|---|---|
| Cards, flyers, QR codes | Website form with an offer |
| Events and fairs | Social media link or contest |
| Asking in the shop | Pop-up or live chat during buying |

A good form is **not intrusive** and asks only for what is needed. Example from class: Okabashi, a shoe brand, showed its pop-up only after a visitor had looked around, and got about 3 sign-ups per 100 visitors.

### More segmentation bases

| Base | Example |
|---|---|
| Geography | Offer only for Dhaka |
| Relationship | New reader or long-time fan |
| Customer lifecycle | Considering, buying, using, loyal |
| Dynamic | Changes with behavior and purchases |

### Managing the data

- Clean old and wrong addresses
- Update segments regularly
- Prefer quality to quantity

### Email design

| Element | Tip |
|---|---|
| Layout | Put the most important part at the top ("above the fold") |
| Color | Match the brand mood |
| Typography | One or two fonts |
| Animation | A small GIF. Many email apps do not play video |

An **email client** is the app used to read email, such as Outlook or Thunderbird. Each one shows a design differently, so test before sending.

Interactive ideas: live content, a short poll, a small menu.

### Metrics: class version

| Metric | Formula |
|---|---|
| Delivery rate | Delivered / Sent x 100 |
| List growth rate | (New - Lost) / Total subscribers x 100 |
| CTR in class | Clicks / **Opened** x 100 |

The class example divides clicks by opened emails. Many tools call that **CTOR** and divide CTR by delivered emails. Say which one you use.

## Practice problems

Try each one first. Then open the answer.

### Problem 1: All seven email metrics

BookNest sent a "Summer Reading Festival" email to 2,500 subscribers. 50 emails could not be delivered. 980 people opened it, 245 clicked "Shop Now" and 98 bought. 15 unsubscribed. In the same month 120 new people joined.

<details>
<summary><b>Show answer</b></summary>

Delivered = 2,500 - 50 = **2,450**

| Metric | Calculation | Answer |
|---|---|---|
| Delivery rate | 2,450 / 2,500 x 100 | 98% |
| Open rate | 980 / 2,450 x 100 | 40% |
| CTR (class method, from opens) | 245 / 980 x 100 | 25% |
| Conversion rate (from clicks) | 98 / 245 x 100 | 40% |
| Bounce rate | 50 / 2,500 x 100 | 2% |
| Unsubscribe rate | 15 / 2,450 x 100 | 0.61% |
| List growth rate | (120 - 15) / 2,500 x 100 | 4.2% |

**Check:** delivery rate + bounce rate = 98% + 2% = 100%.

**Different methods exist.** The class slide example divides opens and unsubscribes by emails **sent**. That gives an open rate of 39.2% and an unsubscribe rate of 0.6%. Many tools also divide clicks by delivered emails, which gives a CTR of 10%. Write your formula first, so the reader knows which one you used.

</details>

### Problem 2: Only two fixes allowed

A cafe's emails reach the inbox, but few people buy. It can fix only two of these:

- The same email goes to everyone
- Subject line: "FREE!!! AMAZING OFFER TODAY ONLY"
- No clear CTA
- The sign-up form asks for 10 pieces of information

<details>
<summary><b>Show answer</b></summary>

**Choose: a clear CTA and segmentation.** The problem is low conversion, and these two affect it most directly.

| Fix | How it helps |
|---|---|
| Add one clear CTA, such as "Order your coffee" | Readers know exactly what to do, so more of them click and buy |
| Segment the list, such as students and office workers | Each group gets an offer that suits it, so more people act |

**Why not the others first?**

- The subject line is weak and looks like spam. It should be the next fix, because it mainly affects opens.
- The long form affects how many people **join** the list, not how many existing readers buy.

Another choice can also be right if you connect it clearly to conversion.

</details>

### Problem 3: Write a membership email

Write an email for FitLife, an online fitness platform, announcing a new membership offer to students.

<details>
<summary><b>Show answer</b></summary>

**Subject:** Your semester fitness plan, now 30% lower

**Preview:** Workouts that fit between your classes.

Hi Nadia,

Classes start soon, and finding time to exercise is hard. With FitLife you can do 20-minute workouts at home, follow simple meal guides and ask a trainer online.

Join before 15 January and get **30% off** your first three months.

**[Start my plan]**

The FitLife Team
Unsubscribe | Contact us

**Why it works:** a clear benefit in the subject, one offer, a real deadline and one CTA.

</details>

## Interview questions

**1. Why is email still important?**

The company owns the list, the cost is low, and messages can be personal.

**2. Open rate is good but clicks are low. Why?**

The subject works, but the body or CTA does not, or the content does not match the subject.

**3. What is the difference between CTR and CTOR?**

CTR uses delivered emails. CTOR uses opened emails, so it judges the content inside.

**4. How would you reduce unsubscribes?**

Segment the list, send less often, and let people choose the topics they want.

**5. What are the four stages of email marketing?**

Data, Design, Delivery and Discovery.

**6. What are the 3i principles?**

Initiate, Iterate and Integrate.

**7. Why avoid a "noreply" address?**

It looks impersonal, and readers cannot reply or ask to opt out.
