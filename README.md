# The Analyst’s Field Notes  
## Field Note 02: The Hidden Cost of Reliable Suppliers 
**Domain:** Procurement & Supplier Management  
**Tools:** Excel & Power BI  


## 1. Project Objectives
This project examines supplier risk within a global retail supply chain, with a specific focus on how dependency and concentration, rather than isolated supplier failures, drive operational fragility. Using transactional supply chain data, the analysis reframes supplier risk as a structural issue embedded in procurement decisions, logistics design, and sourcing patterns.

The primary objectives of this project are to:

- **Identify supplier dependency risk** by quantifying the concentration of procurement activity across a small subset of suppliers and logistics partners.
- **Assess delivery reliability and lead-time variability** to determine which suppliers introduce unpredictability into the supply chain, even when average performance appears acceptable.
- **Develop a composite supplier risk score** that integrates dependency, reliability, and lead-time volatility into a single, decision-oriented framework.
- **Distinguish high-impact risk from high-visibility issues**, highlighting suppliers that pose systemic risk despite low incident frequency.
- **Provide actionable procurement recommendations** that balance cost efficiency with supply resilience, including diversification, renegotiation of service levels, and risk-aware sourcing strategies.

By focusing on how procurement structures risk, rather than treating disruptions as random events, this project demonstrates a strategic, data-driven approach to supplier risk management in retail supply chains.

## 2. Background: Problem Study & Context
Global retail supply chains are complex networks, connecting manufacturers, distributors, logistics providers, and retailers across multiple regions. While retailers often focus on cost and efficiency when choosing suppliers, hidden vulnerabilities can emerge when procurement decisions concentrate risk on a few critical suppliers or logistics partners. 

Recent disruptions in global supply chains — from natural disasters to transportation delays — have demonstrated that even a small disruption at a single supplier can cascade through the network, causing stockouts, delayed deliveries, lost revenue and a decrease in both cumstomer loyalty and retention. These disruptions are rarely the result of a single bad supplier; more often, they are the outcome of structural dependencies and concentration risk embedded in procurement decisions.

This project studies a global retail company’s supplier network using transactional supply chain data to answer a critical question: Which suppliers pose systemic operational risk, and how can procurement decisions mitigate it? The analysis reframes supplier risk from an episodic, reactive perspective to a structural, data-driven perspective, identifying not only who is failing, but why the supply chain is vulnerable in the first place.

By examining delivery reliability, lead-time variability, and procurement concentration, this study provides actionable insights to balance cost efficiency with supply resilience, ultimately improving decision-making in procurement strategy and risk management.



## 3. Data Preprocessing 
### 3.1 Data Collection 
- Data was sourced from a publicly available datasets.
- Data source URL: https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis?resource=download
 
### 3.2 Data Description and Normalization
**Dataset Overview:**  
- Number of rows: 180,519  
- Number of columns: 53  

This dataset captures detailed information about customers, orders, products, shipments, and payments in a global retail supply chain. It provides a complete view of who is buying what, how orders are processed, and how shipments are delivered. This information is essential for analyzing supplier risk, delivery reliability, and spending dependencies.

The table below describes each part of the dataset, the columns included, and why it is important for understanding supply chain and procurement risks.

| Table Name        | Columns / Fields                                                                                                  | Data Type / Possible Values                                                | Why It Matters                                                                 |
|------------------|------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------|-------------------------------------------------------------------------------|
| Customer          | Customer ID, First Name, Last Name, Email, Password, Customer Segment, Status, City, State, Zip Code, Country   | Customer ID: whole numbers<br>Segment: Consumer, Corporate, Home Office<br>Status: active/inactive<br>Other fields: text | Identifies who is placing orders and what type of customers may affect supply patterns |
| Customer Location | Customer ID, City, Country, Street, Zip Code, Latitude, Longitude                                                | City/Country/Street: text<br>Zip: numbers<br>Latitude/Longitude: decimal | Helps analyze geographic patterns and regional delivery challenges             |
| Order             | Order ID, Customer ID, Order Date, Order Status, Order Benefit, City, State, Country, Region, Zip Code           | Date: date<br>Status: multiple order statuses<br>Order Benefit: decimal (can be negative or positive) | Records each transaction; tells us what was ordered, when, and by whom        |
| Order Item        | Order ID, Product ID, Quantity, Product Price, Discount, Discount Rate, Total, Product Profit Ratio             | Quantity: whole numbers<br>Price/Total/Profit: decimal<br>Discount Rate: decimal | Shows product-level details for spend analysis and identifying critical items  |
| Product           | Product ID, Name, Description, Category ID, Price, Status, Card, Image                                          | Price: decimal<br>Status: active/inactive<br>Other fields: text           | Helps group products and identify high-impact items in the supply chain        |
| Category          | Category ID, Category Name                                                                                       | Category ID: whole numbers<br>Name: text                                   | Organizes products to analyze dependency risk by category                      |
| Department        | Department ID, Department Name                                                                                   | Text                                                                      | Optional; can identify patterns or risk by business area                       |
| Shipment          | Shipment ID, Order ID, Scheduled Shipping Date, Actual Shipping Date, Delivery Status, Late Delivery Risk       | Dates: date<br>Status: Advanced Shipping, Late Shipping, Shipping Cancelled, Shipping on Time<br>Late Delivery Risk: 0 or 1 | Shows reliability and timeliness of deliveries; core for supplier/logistics risk analysis |
| Shipping          | Shipment ID, Shipping Date, Shipping Mode                                                                        | Mode: text (Air, Road, etc.)                                              | Indicates how orders are shipped and can proxy supplier/logistics performance  |
| Order Location    | Order ID, City, Country, Region, State                                                                          | Text                                                                      | Helps identify geographic delivery issues                                      |
| Payment           | Payment ID, Order ID, Payment Type                                                                               | Cash, Debit, Payment, Transfer                                            | Optional; can show how orders were paid                                        |
| Sales             | Derived from Order Item: Quantity × Product Price                                                               | Decimal, all positive                                                    | Shows total value of each order; helps prioritize high-value orders            |


### 3.3 Data Cleaning
Before analyzing supplier risk, the dataset was prepared and cleaned to ensure accuracy, consistency, and usability. The following measures were taken:

- **Removed sensitive information:** Customer emails and passwords were removed, as they contained placeholder data (marked with Xs) and were not relevant to the analysis.    
- **Product adjustments:** The `product_status` column was removed because it contained only zeros, and `product_id` was removed where it was null. Product names were formatted to proper case for clarity.  
- **Missing values handled:** Any missing order zip codes were replaced with a placeholder (0000) to maintain consistency across the dataset.  
- **Overall quality:** The dataset was already fairly clean, so these steps were sufficient to prepare it for analysis.  

These cleaning steps ensure that the dataset is reliable and ready for calculating supplier dependency, delivery reliability, and risk metrics without bias or errors from missing or inconsistent data.

### 4. Data Visualization and Exploratory Analysis

Following data cleaning and preprocessing, a multi-page interactive dashboard was developed to explore customer demographics, engagement patterns, geographic distribution, and churn behavior. The dashboard consists of five analytical pages, each designed to answer a specific business question.

### 4.1 Supplier Concentration Analysis
![Supplier Concentration Analysis](Supplier%20Concentration%20Analysis.png)

The above visualization presents a Supplier Concentration Analysis using two bar charts:
1. Departmental Order Total per Market
2. Order Total per Department

Together, these charts show how order volumes are distributed across departments and regions, highlighting concentration risks and demand drivers.
##### 1. Departmental Order Total per Market
This grouped bar chart compares order counts by department across five markets:
- Africa
- Europe
- LATAM
- Pacific Asia
- USCA

##### Observations
- Fan Shop is the dominant department in every market, with especially high volumes in *LATAM and Europe*.
- Appare is the second-largest contributor, showing strong performance across all regions.
- Golf and Footwear form a mid-tier group with moderate but consistent demand.
- Outdoors shows smaller yet steady volumes across markets.
- Fitness, Discs Shop, Technology, Pet Shop, Book Shop, and Health & Beauty have relatively low order counts, indicating niche or specialized demand.
- Pacific Asia often shows higher volumes in smaller departments (e.g., Discs Shop, Pet Shop) compared to other regions.

### Insight
Demand is highly concentrated in a few core departments (Fan Shop and Apparel), while most other departments contribute marginal volumes across markets.

##### 2. Order Total per Department

This bar chart aggregates total orders per department across all markets.

##### Department Ranking by Total Orders
1. Fan Shop – ~15.4M (highest by a wide margin)
2. Apparel – ~7.2M
3. Golf – ~4.1M
4. Footwear – ~3.6M
5. Outdoors – ~1.1M
6. Technology – ~0.9M
7. Fitness – ~0.36M
8. Discs Shop – ~0.21M
9. Health & Beauty – ~0.10M
10. Pet Shop – ~0.04M
11. Book Shop – ~0.01M (lowest)

##### Insight
- The top two departments alone account for the majority of total orders, signaling strong supplier and demand concentration.
- Several departments contribute less than 1% of total volume, indicating potential opportunities for growth or rationalization.

##### Overall Interpretation
- The business shows significant concentration risk, with demand heavily reliant on a small number of departments.
- Regional demand patterns are broadly consistent, though Pacific Asia shows slightly more diversity in smaller categories.
- Strategic focus areas may include:
  - Diversifying demand beyond Fan Shop and Apparel
  - Strengthening underperforming departments
  - Managing supplier dependency in high-volume categories

### 4.2 Delivery Reliability Analysis
![Delivery Reliability Analysis](Delivery%20Reliability%20Analysis.png)

##### Overview
This page analyzes delivery performance and reliability across departments using four visual components:
1. Late Delivery Ratio (pie chart)
2. Delivery Status by Department (table)
3. Department Count per Delivery Status (bar chart)
4. Late Delivery Risk per Department (line chart)

The focus is on understanding how frequently deliveries are late, which departments contribute most to delays, and where operational risk is concentrated.

##### 1. Late Delivery Ratio
![](pie.png)

The pie chart splits deliveries into two categories:
- **Late delivery risk = 0 `(On-time / no risk)`:** ~81.5K deliveries (45%)
- **Late delivery risk = 1 `(Late)`:** ~99.0K deliveries (55%)

##### Insight
More than half of all deliveries are late, indicating a systemic delivery reliability issue rather than isolated departmental problems.

##### 2. Number of Each Delivery Status per Department
![](table.png)

The table breaks down deliveries by status:
- Advance shipping  
- Late delivery  
- Shipping canceled  
- Shipping on time  

### Observations
- Fan Shop has the highest total deliveries (66.9K) and also the highest number of late deliveries (36.6K).
- Apparel follows closely with 49.0K total deliveries and 26.8K late deliveries.
- Golf and Footwear show significant late delivery volumes relative to their size.
- Smaller departments (Book Shop, Health & Beauty, Pet Shop) have low total volumes but still experience late deliveries, suggesting reliability issues persist regardless of scale.
- Overall totals:
  - Advance shipping: ~41.6K  
  - Late delivery: ~99.0K  
  - Shipping canceled: ~7.8K  
  - Shipping on time: ~32.2K  

##### 3. Department Count per Delivery Status
![](bar.png)

This bar chart aggregates delivery counts by status across all departments.

### Insight
- Late deliveries dominate all other statuses by a wide margin.
- On-time shipping is significantly lower than late shipping, reinforcing the reliability concern.
- Shipping cancellations are relatively low but non-negligible.

#### 4. Sum of Late Delivery Risk per Department
![](line.png)

The line chart ranks departments by their contribution to late delivery risk.

### Highest Contributors
1. **Fan Shop** – ~36.6K
2. **Apparel** – ~26.8K
3. **Golf** – ~18.2K
4. **Footwear** – ~7.9K
5. **Outdoors** – ~5.4K

### Lowest Contributors
- Book Shop
- Health & Beauty
- Pet Shop

### Insight
Late delivery risk is `highly concentrated` in high-volume departments, especially Fan Shop and Apparel. These areas represent the greatest opportunity for improving overall delivery performance.

## Overall Interpretation
- Delivery reliability is a `major operational challenge`, with late deliveries exceeding on-time shipments.
- High-volume departments disproportionately drive late delivery risk.
- Improving logistics performance in just a few key departments could yield `significant reliability gains` across the entire operation.
- Smaller departments, while lower impact, still show consistent lateness patterns, suggesting broader process inefficiencies.


### 4.3 Geographical Risk Analysis
![](geo.png)
##### Overview
This visualization presents a Geographic Risk Analysis using a global map to show the distribution of late delivery risk by country. Each marker represents a country with recorded late deliveries, and the numbers indicate the count of late delivery incidents`(Late_delivery_risk = 1)`.

The map helps identify country-level hotspots where delivery reliability issues are most concentrated.

#### Map Interpretation

#### Marker Meaning
- **Blue circular markers** indicate countries with late delivery occurrences.
- **Larger numbers** inside markers represent a higher count of late deliveries.
- The analysis focuses exclusively on `late delivery risk`, not total order volume.

##### Key Geographic Insights

##### 1.  Europe
- Europe shows the highest concentration of late delivery risk overall.
- A major hotspot appears in Central/Western Europe, with the largest count (≈24), indicating significant delivery reliability challenges.
- Additional late delivery clusters are visible across Northern and Southern Europe, though at lower intensities.

##### 2. Africa
- Africa displays multiple high-risk clusters, particularly:
  - West Africa (≈13)
  - Southern Africa (≈13)
  - North and East Africa show moderate counts (≈6–10)
- This suggests widespread logistical challenges across several African regions rather than a single localized issue.

##### 3. Asia
- Late delivery risk is moderately distributed across Asia:
  - Central and South Asia show notable counts (≈8–10).
  - East and Southeast Asia generally show lower values (≈2–7).
- Risk is present but more geographically dispersed compared to Europe.

##### 4. North America
- North America shows lower to moderate late delivery risk:
  - The United States and surrounding regions have relatively small clusters.
- This suggests comparatively better delivery reliability or more resilient logistics infrastructure.

##### 5. South America
- South America shows limited late delivery risk, with small clusters (≈3–4).
- Issues appear localized rather than widespread.

##### 6. Australia & Oceania
- Australia shows low late delivery counts, indicating minimal geographic risk in this region.

## Overall Interpretation
- Late delivery risk is not evenly distributed globally.
- Europe and Africa emerge as the primary geographic risk zones, with the highest concentration of late deliveries.
- Asia shows moderate, spread-out risk, while the Americas and Australia experience relatively fewer issues.
- These insights suggest opportunities for:
  - Region-specific logistics improvements
  - Targeted supplier and carrier performance management
  - Enhanced regional risk mitigation strategies in high-risk zones

### 4.4 Composite Supplier Risk
*(Department Name used as Supplier Proxy)*
![](composite.png)

##### 1. Overview

This graph explains the Composite Supplier Risk framework end to end — both the visual output and the mathematical logic (DAX) behind it.

Because supplier-level data is not directly available, `**Department Name is used as a proxy for Supplier**`. Each department is treated as an independent supplier entity and evaluated across multiple risk dimensions.

The result is a single, weighted Composite Supplier Risk Score (CSRS) per department, normalized on a `**0–1 scale**`, where:

> **Higher score = higher supplier risk**

##### 2. What the Composite Supplier Risk Chart Shows

- Each bar represents a department (supplier proxy).
- The y-axis shows the Composite Supplier Risk Score.
- Departments are ranked from highest to lowest risk.

##### Observations
- Fan Shop has the highest risk score, driven by strong dependency and delivery issues.
- Apparel, Golf, and Footwear also show elevated risk.
- Pet Shop and Fitness have the lowest overall risk, indicating lower dependency and better reliability.

This visualization allows decision-makers to quickly identify high-risk suppliers and prioritize mitigation efforts.

##### 3. Risk Model Architecture

The Composite Supplier Risk Score is built from three independent risk components:

1. Supplier Dependency  
2. Delivery Reliability  
3. Lead-Time Variability  

Each component is normalized and then combined using adjustable weights.

##### 4. Risk Component Definitions & Mathematical Framework

This section defines each risk component used in the Supplier Risk Model, explains the business question it answers, and presents the underlying mathematical formulation.

# Supplier Risk Metrics — Mathematical Definitions & Concepts  

##### 1. Supplier Dependency
Supplier Dependency measures how reliant the business is on a specific department relative to all others.  
A higher value indicates greater concentration risk, meaning disruption in this department would have a disproportionate impact on the business.

##### Formula

```text
Supplier Dependency (d)
= Total Order Value for Department d
÷ Total Order Value Across All Departments
```

##### 2. Lead-Time Variability
Lead-Time Variability measures delivery predictability, not just lateness.
Even when deliveries are technically on time, high variability introduces planning uncertainty and increases inventory and safety stock requirements.
##### Formula
```Lead-Time Variability (d)
= Standard Deviation of Lead Time for Department d
÷ Average Lead Time for Department d
```

##### 3. Delivery Reliability (Late Delivery Rate)
Late Delivery Rate evaluates how frequently a department fails to deliver on time.
It reflects operational execution risk and directly impacts customer satisfaction and downstream planning.
##### Formula
``` Late Delivery Rate (d)
= Number of Late Deliveries for Department d
÷ Total Deliveries for Department d
```
##### 4. Composite Supplier Risk Score (CSRS)
The Composite Supplier Risk Score combines strategic, operational, and planning risk into a single normalized score.
Adjustable weights allow decision-makers to emphasize different risk dimensions depending on business priorities.
##### Formula
```Composite Supplier Risk Score (d)
= (Weight_SDS × Supplier Dependency)
+ (Weight_DRS × Late Delivery Rate)
+ (Weight_LTVS × Lead-Time Variability)
```
### 5. Summary
This project analyzes supplier risk in a global retail supply chain, focusing on how procurement concentration and structural dependency create operational fragility — even when individual suppliers appear reliable.

Using transactional supply chain data, the analysis reframes supplier risk as a systemic issue, driven not by isolated failures but by how demand, logistics, and sourcing decisions concentrate exposure on a small set of high-impact suppliers.

Key risk dimensions analyzed include:
- **Supplier dependency** (procurement concentration)
- **Delivery reliability** (late delivery frequency)
- **Lead-time variability** (delivery unpredictability)

Because supplier-level identifiers were unavailable, departments were used as supplier proxies, enabling consistent and comparable risk assessment across the network.

## Key Findings

- **Demand is highly concentrated**, with Fan Shop and Apparel accounting for the majority of total order value, creating significant dependency risk.
- **Delivery reliability is a systemic issue**, with late deliveries exceeding on-time deliveries across most departments.
- **High-volume departments drive most operational risk**, even when average performance appears acceptable.
- **Geographic risk is uneven**, with Europe and Africa showing the highest concentrations of late delivery incidents.
- A **Composite Supplier Risk Score (0–1)** reveals that some suppliers pose **high systemic risk despite low visibility**, while others appear risky primarily due to scale.

## Outcome
The project delivers a decision-oriented supplier risk framework that enables procurement teams to:
- Identify **hidden concentration risk**
- Prioritize **high-impact suppliers** for mitigation
- Balance **cost efficiency with supply chain resilience**
- Support **risk-aware sourcing, diversification, and service-level renegotiation**

Rather than treating disruptions as random events, this analysis demonstrates how procurement structures risk and how data can be used to manage it proactively.

### 7. Recommendations  
Based on the supplier dependency, delivery reliability, lead-time variability, and composite risk analysis, the following actions are recommended to reduce systemic supply chain risk while preserving cost efficiency.
#### 1. Reduce Dependency on High-Risk, High-Volume Suppliers
- Fan Shop and Apparel account for a disproportionate share of total order value and late delivery risk.
- Introduce secondary and tertiary suppliers for high-demand product categories to reduce single-point-of-failure exposure.
- Set internal dependency thresholds (e.g., no single supplier exceeding X% of total procurement value).

Impact: Lowers concentration risk and improves resilience without requiring immediate supplier replacement.

#### 2. Renegotiate Service-Level Agreements (SLAs) Using Risk Metrics
- Suppliers with high Composite Supplier Risk Scores should be prioritized for SLA renegotiation.
- Incorporate:
  - Late delivery penalties
  - Lead-time variance limits
  - Incentives for consistent on-time performance
- Move beyond average lead time metrics and enforce variability-based KPIs.

Impact: Shifts accountability from volume-based performance to reliability and predictability.

### 3. Apply Region-Specific Risk Mitigation Strategies
- Europe and Africa exhibit the highest concentrations of late delivery risk.
- Implement localized logistics strategies, such as:
  - Regional distribution hubs
  - Alternative carriers
  - Buffer inventory for high-risk regions
- Avoid one-size-fits-all global logistics policies.

Impact: Reduces exposure to regional infrastructure and regulatory constraints.

### 4. Rebalance Inventory Policies for High-Variability Suppliers
- Departments with high lead-time variability require higher safety stock or demand smoothing strategies.
- Use lead-time volatility, not just historical delay frequency, to drive inventory planning decisions.

Impact: Improves service levels while preventing overstocking across low-risk suppliers.

### 5. Prioritize Risk-Based Supplier Reviews, Not Incident Counts
- Suppliers with low incident frequency but high dependency pose hidden systemic risk.
- Conduct quarterly risk-weighted supplier reviews using the Composite Supplier Risk Score rather than reactive issue tracking.

Impact: Shifts supplier management from reactive firefighting to proactive risk prevention.
### 6. Embed Composite Risk Scoring Into Procurement Decisions
- Integrate the Composite Supplier Risk Score into:
  - Supplier selection
  - Contract renewals
  - Sourcing strategy decisions
- Allow risk weights to be adjusted based on business priorities (cost vs. resilience).

Impact: Makes risk an explicit, measurable input in procurement strategy.
### 7. Monitor Early Warning Indicators Continuously
- Establish dashboards to track:
  - Rising dependency ratios
  - Increasing lead-time variability
  - Deteriorating delivery reliability
- Trigger alerts when risk thresholds are exceeded.

Impact: Enables early intervention before operational disruptions occur.

### 8. Assumptions & Limitations
## Assumptions & Limitations

This analysis is based on transactional supply chain data and is subject to the following assumptions and limitations. These considerations are important for interpreting results and guiding future extensions of the model.

### Assumptions

1. **Department as Supplier Proxy**  
   Due to the absence of explicit supplier identifiers, departments are treated as proxies for suppliers.  
   This assumes that each department represents a relatively distinct and consistent supplier group with similar operational characteristics.

2. **Historical Performance Reflects Future Risk**  
   The analysis assumes that historical delivery performance, lead-time variability, and order patterns are indicative of future supplier behavior and risk exposure.

3. **Late Delivery Risk as a Valid Reliability Indicator**  
   The `late_delivery_risk` flag is assumed to accurately represent delivery reliability and operational execution risk across all regions and departments.

4. **Uniform Impact of Late Deliveries**  
   All late deliveries are treated as equally impactful, regardless of order value, customer segment, or product criticality.

5. **Stable Procurement and Logistics Structure**  
   The model assumes no major structural changes in sourcing strategy, logistics providers, or network design during the observed period.

### Limitations

1. **Lack of True Supplier-Level Data**  
   Using departments as supplier proxies limits the ability to distinguish performance differences between individual suppliers within the same department.

2. **No Root-Cause Attribution**  
   The analysis identifies *where* risk is concentrated but does not distinguish between supplier failure, carrier performance, customs delays, or infrastructure issues.

3. **Limited Lead-Time Granularity**  
   Lead time is calculated using available shipment dates and may not capture upstream production delays or order processing time.

4. **Absence of Cost-to-Serve and Margin Impact**  
   The model focuses on operational risk and does not incorporate cost-to-serve, expediting costs, or margin erosion caused by late deliveries.

5. **Geographic Aggregation Effects**  
   Country-level aggregation may mask city or route-specific bottlenecks that could further explain delivery risk patterns.

6. **Static Weighting in Composite Risk Score**  
   The Composite Supplier Risk Score uses fixed weights, which may not reflect changing business priorities or seasonal risk sensitivity.


### Implications for Future Work

- Incorporating true supplier and carrier identifiers would enable more granular risk attribution.
- Adding order value weighting could better reflect the financial impact of delivery failures.
- Dynamic or scenario-based weighting could improve the flexibility of the Composite Risk Score.
- Integrating external data (e.g., port congestion, weather, geopolitical risk) could strengthen predictive capability.

### 9. Key Metric Definitions
This section defines the primary metrics used throughout the analysis. Each metric is designed to capture a distinct dimension of supplier risk and together form the basis of the Composite Supplier Risk Score.

### 1. Total Order Value
**Definition:**  
The total monetary value of all orders associated with a department.
**Calculation:**  
Quantity × Product Price.
**Purpose:**  
Used to quantify demand concentration and identify high-impact suppliers.

### 2. Supplier Dependency Ratio
**Definition:**  
The proportion of total procurement value attributable to a specific department.
**Calculation:**  
Total Order Value (Department) ÷ Total Order Value (All Departments)
**Purpose:**  
Measures concentration risk. A higher ratio indicates greater reliance on a single supplier category.

### 3. Total Deliveries
**Definition:**  
The total number of shipment records associated with a department.
**Purpose:**  
Provides the denominator for delivery reliability and risk calculations.

### 4. Late Deliveries
**Definition:**  
The number of deliveries flagged with `Late_Delivery_Risk = 1`.
**Purpose:**  
Identifies execution failures and service reliability issues.

### 5. Late Delivery Rate
**Definition:**  
The proportion of deliveries that arrived later than scheduled.
**Calculation:**  
Late Deliveries ÷ Total Deliveries
**Purpose:**  
Measures operational reliability and customer service risk.

### 6. Lead Time
**Definition:**  
The elapsed time between the scheduled shipping date and the actual shipping date.
**Calculation:**  
Actual Shipping Date − Scheduled Shipping Date (in days)
**Purpose:**  
Captures delivery speed and timing accuracy.

### 7. Average Lead Time
**Definition:**  
The mean lead time for all deliveries within a department.

**Purpose:**  
Provides a baseline measure of delivery performance.

### 8. Lead-Time Variability
**Definition:**  
A normalized measure of how inconsistent delivery times are for a department.

**Calculation:**  
Standard Deviation of Lead Time ÷ Average Lead Time

**Purpose:**  
Captures delivery unpredictability and planning risk beyond average performance.

### 9. Composite Supplier Risk Score (CSRS)
**Definition:**  
A weighted, normalized score that aggregates multiple risk dimensions into a single metric.

**Calculation:**  
(Supplier Dependency × Weight₁)  
+ (Late Delivery Rate × Weight₂)  
+ (Lead-Time Variability × Weight₃)

**Scale:**  
0 to 1, where higher values indicate higher supplier risk.

**Purpose:**  
Enables consistent comparison and prioritization of suppliers based on overall risk exposure.

### 10. Risk Ranking
**Definition:**  
The relative ordering of departments based on their Composite Supplier Risk Score.

**Purpose:**  
Supports decision-making by highlighting which suppliers require immediate attention.

### 10. Tools & Technologies

- Microsoft Excel: data cleaning, transformation, and validation
- Power BI: data modeling, visualization, and dashboard development