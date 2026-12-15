![Amplify performance analysis: revenue, users and costs of a music streaming service, in three C-level Tableau dashboards built from raw CSV data via SQLite. The right side shows the real Revenue Dashboard](docs/hero-banner.png)

# Mini-project: Amplify performance analysis

> Performance analysis of a music streaming service company.

The company's revenue grows fast, but its costs grow faster, so its quarterly losses deepened through 2022. In Q4 2022 it lost USD 231 M. My team analysed its data, built dashboards for its CxO and wrote the executive summary below.

## Executive summary

### Status quo

* **Strong top-line growth**: Revenue rose from 902 M USD in Q1 2017 to $3.04 B in Q1 2023, an average annual increase of 22.5 %. A growing user base of 515 M and the profitable subscription model drive this growth.
* **Bigger operating losses**: Costs have increased by 25% a year overall, most of all in Research & Development. On average, R&D bears a 37% share of all central costs. Cost of revenue, by contrast, seems well controlled.
* **Quarterly losses deepened**: Gross profit is growing (USD 776 M in Q1 2023), but the cost increase above leads to losses of **USD -231 M in Q4 2022**.

### Areas for improvement

* **R&D spend** has more than doubled since Q1 2021 and now absorbs about half of all central costs. A clear investment road-map with measurable pay-offs is essential to justify this level of spending.
* **Advertising gross profit** swung from a record high of USD 42 M in Q4 2021 to negative territory. Pricing, inventory quality and cost allocation need review.
* **Cost of revenue** is out of balance between Premium users at USD 9 and ad-supported users at USD 1. Investigate licensing terms, payment-processing fees and delivery costs to explain the nine-fold gap.
* **Net losses** have accelerated in the past eight quarters. Without corrective measures, further scaling may erode investor confidence.

[Full report here](deliverables/Amplify_Analysis_Project_Summary.pdf)

## C-level dashboard

Each stakeholder has a specific point of view, so we created three focused dashboards. As this is a small project, I will not address further design and development decisions.

![Dashboard View](images/dashboard_screenshot.jpg)

[Link to Tableau Online](https://public.tableau.com/app/profile/thorsten.weber/viz/amplify_c_levels/RevenueView)

## Project goal

**Support CxO** with data analysis and dashboards. They answer the business questions of the Head of Strategy, the Head of Sales and the Head of Operations. They need a go-to dashboard for strategic and operational information and decision making.

The company is an online music streaming company with a free tier and a subscription model, very similar to Spotify. The analysis uses quarterly data from Q1 2017 to Q1 2023: users, subscriptions, revenue, cost of service and more.

### Milestones of the project

* Exploratory Data Analysis of the raw data
* Create an SQLite database, clean and transform the data, and create new features
* Export the data to Tableau, create dashboards and generate insights
* Write a management summary and present the findings to stakeholders

## Skills built

### Hard skills

* Setup `SQLite` database and migrate data 
* `Answer business questions` with insights based on data and use of `financial KPIs`
* Design a `Tableau` dashboard and conduct `exploratory data analysis`
* Write a concise C-level-oriented `executive summary`

### Soft skills

This was a fast-paced, two-day group task with a clear leader. The more experienced among us, like me, could expect fun, frustration, different behaviour and maybe some chaos. It was fun, and I could apply much of my knowledge about `leading teams`, `remote collaboration`, `integrating introvert` and `assigning tasks`, `aligning on tight timings` and short deadlines.

### My personal takeaway

> Working with state-of-the-art technology on challenging projects is great! But the team, the human factor, makes project work interesting and fun. I thrive in diverse and multinational team environments.
