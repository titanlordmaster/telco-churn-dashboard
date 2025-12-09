# Telco Customer Churn Analysis & Dashboard Report

## 1. Purpose and Business Context

This project analyzes customer churn for a telecommunications provider and presents the results in an executive-facing Tableau dashboard. The goal is to give leaders a clear, data-driven view of **who is churning, when they churn, and which factors drive that behavior**, so they can design targeted retention strategies and protect recurring revenue. 

The dashboard focuses on:

* Overall churn rate and churn distribution across key segments
* Customer tenure (how long a customer has been with the company)
* Service subscriptions and product bundles
* Demographic signals that correlate with churn

By aligning visuals to these variables, the dashboard directly supports the organization’s objective: **reduce customer churn and improve retention**.

---

## 2. Data Sources

### 2.1 Primary Dataset

The core dataset is a standard Telco Customer Churn table that includes: 

* **Churn status** (Yes/No)
* **Customer tenure** (months)
* **Monthly charges and total charges**
* **Service subscriptions**

  * Internet service
  * Streaming TV
  * Online security
  * Tech support, etc.
* **Payment method and contract type**
* **Basic demographics** (e.g., gender)

These fields are sufficient to analyze churn over time, across products, and by basic customer characteristics.

### 2.2 Additional Demographic Dataset

To deepen the demographic view, an additional dataset was integrated, contributing two important fields: 

* **Senior Citizen** – indicator for older customers
* **Children** – count of children in the household

These added variables reveal age- and family-related patterns:

* Senior citizens show **slightly higher churn rates**, suggesting a need for age-appropriate support and simpler offerings.
* Households with children are more likely to keep **entertainment and security services**, indicating that family dynamics influence which services feel “essential.”

Together, the combined data produces a richer understanding of **who** is at risk and **why**.

---

## 3. Dashboard Design & Key Views

The dashboard is designed around a small set of visuals that directly answer the questions executives care about. Two of the most important views are **Churn by Tenure** and **Churn by Service Subscription**. 

### 3.1 Churn by Tenure (Line Graph)

This line chart plots churn against customer tenure, highlighting how likely customers are to leave at different points in their lifecycle.

Key patterns:

* Churn is **highest in the first 3–5 months** of service.
* After the early period, churn **declines and stabilizes** among longer-tenure customers.

**How leaders can use it**

* Recognize that the **onboarding window is critical**: the first few months require special attention.
* Justify investment in **early-stage retention programs**:

  * Welcome/onboarding campaigns
  * Proactive check-ins
  * Short-term loyalty perks or discounts
  * Setup/education support so customers actually use the services they pay for

### 3.2 Churn by Service Subscription (Stacked Bar Chart)

This stacked bar chart compares churn across customers with different service bundles (e.g., Streaming TV, Tech Support, Online Security vs. basic packages). 

Key patterns:

* Customers with **value-add services** (e.g., Streaming TV, Tech Support) churn **less** than those with minimal services.
* Bare-bones plans correlate with **higher churn**, especially in early tenure.

**How leaders can use it**

* Identify services that act as **“stickiness boosters”** and lean into them:

  * Promote bundles featuring high-retention services.
  * Offer targeted upsell campaigns to at-risk customers with thin bundles.
* Align marketing with what the data shows: **more engaged, multi-service customers are less likely to leave.**

---

## 4. Interactivity & Exploration

The dashboard includes interactive controls so executives can slice the data without needing to write queries.

### 4.1 Gender Filter

A filter allows users to toggle the entire dashboard between male and female customers. 

Executive value:

* Compare churn patterns by gender to see whether one segment is at consistently higher risk.
* If a gap exists, design **gender-specific campaigns** or outreach (e.g., offers, communication styles, channels).

### 4.2 Range Sliders for Monthly Charge and Tenure

Two key sliders let users limit the analysis to specific ranges: 

* **Monthly Charge range** – focus on low, mid, or high spenders.
* **Tenure range** – focus on new customers vs. long-tenure customers.

Executive value:

* Inspect churn behavior among **high-value customers** and ensure they’re properly protected.
* See how churn behaves across **early**, **mid**, and **late** tenure windows.
* Support decisions like:

  * “Do we need a save-team for high-charge new customers?”
  * “Do long-tenure customers deserve loyalty rewards?”

---

## 5. Accessibility & Inclusive Design

Accessibility was built in from the start so that the dashboard is usable by people with different visual abilities, especially colorblindness. 

Key steps:

1. **Colorblind-friendly palette**

   * Used Tableau’s Color Blind palette, avoiding problematic red/green contrasts.
   * Ensured churn vs. non-churn and other categories remain distinguishable under common color-vision deficiencies.

2. **Labels and tooltips**

   * All major marks (bars, lines, KPIs) include labels or rich tooltips with numeric values.
   * Users never have to rely on color alone to interpret the visuals.

This combination makes the dashboard **readable and trustworthy** for a broad audience, not just those with typical color vision.

---

## 6. Story & Insights

The presentation builds a narrative around two main dimensions: **time (tenure)** and **who the customer is (demographics and services).** 

### 6.1 Early Tenure Risk

* The **Churn by Tenure** view shows that new customers are far more likely to leave in the first few months.
* The story: “If we don’t win them early, we probably lose them entirely.”
* Implication: invest in **onboarding**, **education**, and **early check-ins**.

### 6.2 Demographic Risk Segments

Using Senior Citizen and Dependents/Children fields:

* **Senior citizens** show somewhat higher churn than younger customers.
* Customers **without dependents** churn more often than those with children, who tend to keep entertainment and security services. 

Implications:

* Tailor “senior-friendly” packages and support (simpler options, clearer instructions, more guidance).
* Consider **family-oriented bundles** and promotions that resonate with households that rely on connectivity and streaming for children.

### 6.3 Service Subscriptions and Retention

* Customers with multiple services, especially **Streaming TV** and **Tech Support**, have **lower churn**.
* These services appear to make the relationship “stickier” and harder to cancel. 

Implications:

* Push bundles that include these sticky services, especially for at-risk segments.
* Treat add-on services not just as revenue drivers but as **retention levers**.

---

## 7. Audience Targeting & Communication

The report and presentation were designed for a **mixed audience** of data analysts and business executives. 

Adjustments made:

* For **analysts**:

  * Clear metrics (churn rate, tenure, monthly charges).
  * Interactive filters and sliders to support deeper self-service exploration.

* For **executives**:

  * Minimized jargon; focused on **business impact**, not algorithms.
  * Framed visuals around questions like “Where are we losing customers?” and “Which levers actually retain them?”
  * Used a **problem → insight → action** pattern so every chart leads to a concrete recommendation.

This balance ensures the same dashboard can support both **exploration** and **decision-making**.

---

## 8. Recommendations

Based on the analysis, the following actions are recommended:

1. **Early-Stage Retention Program**

   * Target customers in the **first 3–6 months** with proactive outreach, onboarding help, and small loyalty perks.
   * Monitor churn in this window as a key KPI.

2. **Service Bundling Strategy**

   * Promote bundles including **Streaming TV**, **Tech Support**, and similar high-retention services.
   * Offer upsells to at-risk customers with minimal service bundles.

3. **Segment-Specific Offers**

   * Design **senior-friendly** options (simplified plans, more support) for older customers.
   * Offer **family-oriented bundles** and discounts that appeal to households with children.

4. **Ongoing Dashboard Use**

   * Encourage leaders to use the interactive filters regularly to track churn across tenure bands, price bands, and demographics.
   * Treat the dashboard as a **living monitoring tool**, not a one-time report.

---

## 9. Conclusion

The Telco churn dashboard brings together churn status, tenure, services, and demographics into a single, accessible view that executives can use to **see the problem, understand its drivers, and act on it.** 

By emphasizing:

* Early-tenure risk
* Demographic hotspots
* The retention impact of specific services

…the analysis delivers a clear roadmap: **focus on onboarding, smart bundling, and targeted offers.** Combined with accessible design and interactive exploration, this project demonstrates how thoughtful data visualization can translate complex churn patterns into practical, revenue-saving decisions.
