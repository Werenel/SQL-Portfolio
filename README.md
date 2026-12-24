# 🗄 SQL Portfolio: Email Activity, Revenue and User Analytics

BigQuery queries that turn raw e-commerce tables (sessions, accounts, emails, orders) into business metrics.

🛠 **Tools:** BigQuery (GoogleSQL) · Looker Studio

🧩 **Techniques:** CTEs · window functions · multi-table joins · `UNION ALL` · conditional aggregation

## 📂 Queries

### 🌍 1. Which countries bring the most accounts and emails?
**File:** [`Top_10_Countries_Email_Metrics.sql`](Top_10_Countries_Email_Metrics.sql)

Combines account creation and email activity (sent, opened, visited) in one table, then ranks countries by accounts and by emails sent.

**How:** accounts and emails have different dates, so each metric is calculated separately and combined with `UNION ALL`. `SUM() OVER` and `DENSE_RANK()` then keep the countries that are in the top 10 by either metric.

📊 **[Open the interactive dashboard](https://datastudio.google.com/reporting/43c2984a-854f-448b-8026-40b54131ade8)**

### 💰 2. How is revenue split by continent and device?
**File:** [`Revenue_by_Device_and_Continent_with_Sessions.sql`](Revenue_by_Device_and_Continent_with_Sessions.sql)

Returns revenue, mobile and desktop revenue, share of total, accounts, verified accounts and sessions for each continent.

**How:** each metric is aggregated in its own CTE before joining, which prevents duplicated rows from inflating revenue.

### 📧 3. What share of monthly emails goes to each account?
**Files:** [`Emails_Sent_by_Month.sql`](Emails_Sent_by_Month.sql) (window functions) · [`Emails_Sent_by_Month_with_CTEs.sql`](Emails_Sent_by_Month_with_CTEs.sql) (CTEs)

Calculates each account's share of all emails sent in a month, with its first and last email date. Solved in two ways to compare the approaches.

## 📊 Data

The queries use an e-commerce training dataset in a private BigQuery project. Comments inside the files are in Ukrainian.

---
👤 **Bohdan Chopovskyi** · [LinkedIn](https://www.linkedin.com/in/bohdan-chopovskyi-2b678242b) · [Tableau Public](https://public.tableau.com/app/profile/bohdan.chopovskyi/vizzes)
