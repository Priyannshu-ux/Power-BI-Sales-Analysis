**Power BI Sales \& Order Analysis Dashboard**



&#x20;Project Overview



This project focuses on analyzing sales performance, profitability, and customer trends using (Power BI). The dataset consists of two Excel files: Details and Orders, which are combined to generate meaningful business insights.



The dashboard helps stakeholders understand:



\* Revenue \& profit trends

\* Customer purchasing behavior

\* Regional performance

\* Category-wise sales insights



**--**

&#x20;**Dataset Description**



&#x20;**Details File**



Contains transactional-level sales data:



| Column Name  | Description                            |

| ------------ | -------------------------------------- |

| Order ID     | Unique identifier for each order       |

| Amount       | Total sales amount                     |

| Profit       | Profit earned from the order           |

| Quantity     | Number of items sold                   |

| Category     | Product category                       |

| Sub-Category | Product sub-category                   |

| PaymentMode  | Mode of payment (e.g., COD, UPI, Card) |



\---



&#x20;**Orders File**



Contains customer and location details:



| Column Name  | Description                          |

| ------------ | ------------------------------------ |

| Order ID     | Unique identifier (used for joining) |

| Order Date   | Date of order                        |

| CustomerName | Name of customer                     |

| State        | Customer state                       |

| City         | Customer city                        |



\---



**Data Model**



Primary Key: Order ID

\* Relationship:



&#x20; \* Orders (1) → Details (Many)

\* Join Type: One-to-Many using \*Order ID\*



\---

&#x20;**Dashboard Features**



\# **Key KPIs**



\* Total Sales (Amount)

\* Total Profit

\* Total Quantity Sold

\* Profit Margin %



\# **Visualizations**



\*  Sales Trend Over Time (Line Chart)

\*  State-wise Sales (Map / Bar Chart)

\*  Category \& Sub-Category Analysis (Bar Chart)

\*  Payment Mode Distribution (Donut Chart)

\*  Customer-wise Sales (Table/Matrix)



\---



&#x20;**Tools \& Technologies**



\* Power BI (Data Visualization)

\* Microsoft Excel (Data Source)

\* Power Query (Data Cleaning \& Transformation)

\* DAX (Calculated Measures)



\---

&#x20;**Sample DAX Measures**



```DAX

Total Sales = SUM(Details\[Amount])



Total Profit = SUM(Details\[Profit])



Profit Margin % = DIVIDE(\[Total Profit], \[Total Sales], 0)



Total Quantity = SUM(Details\[Quantity])

```



\---



&#x20;**Key Insights**



\* Identified top-performing states and cities

\* Analyzed most profitable product categories

\* Found preferred payment methods

\* Tracked monthly sales growth trends













