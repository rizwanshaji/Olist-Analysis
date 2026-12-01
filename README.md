 Improving Customer Satisfaction at Olist
 Business Analysis & Data Analytics Portfolio Project

1. Project Overview

This independent portfolio project explores customer satisfaction within the Brazilian e-commerce marketplace Olist.

The project investigates factors associated with low customer ratings, with a particular focus on delivery performance, product categories and seller performance.

Using Power Query and Power BI, I examined customer review data, assessed data quality, analysed relationships between datasets and developed practical recommendations to support better customer experience and business decision-making.

Project type: Business Analysis / Data Analytics  
Dataset: Public Olist Brazilian E-commerce Dataset  
Tools: Microsoft Power BI, Power Query  
Analysis focus: Customer satisfaction, delivery performance, product categories and seller performance

---

 2. Business Problem

Some customers were dissatisfied with their shopping experience and left low ratings.

However, the business needed a clearer understanding of the factors associated with this dissatisfaction.

The key business problem was:

> What factors are associated with low customer satisfaction, and how can the business use these insights to improve the customer experience?

The analysis focused on investigating whether delivery performance, product categories and seller performance were associated with lower customer ratings.


3. Project Objectives

The main objectives were to:

- Investigate customer review ratings and identify patterns in customer satisfaction.
- Analyse the relationship between delivery performance and low customer ratings.
- Identify product categories with higher proportions of low ratings.
- Examine seller-level customer satisfaction patterns.
- Assess data quality issues that could affect the reliability of analysis.
- Develop practical, data-driven recommendations to support customer experience improvement.



4. Customer Satisfaction Measurement

Customer review scores were grouped into three categories:

| Review Score | Satisfaction Category |
| 1–2 stars | Low customer satisfaction |
| 3 stars | Neutral or mixed satisfaction |
| 4–5 stars | Higher customer satisfaction |

The primary focus of the project was on reviews scoring **1 or 2 stars**, as these represented low customer satisfaction.

 5. Dataset Overview

Five datasets from the public Olist dataset were selected for the analysis.

| Dataset | Original Rows | Purpose |
| Order Reviews | 99,224 | Analyse customer ratings and satisfaction |
| Orders | 99,441 | Examine order status and delivery timestamps |
| Order Items | 112,650 | Connect orders with products and sellers |
| Products | 32,951 | Analyse product categories |
| Sellers | 3,095 | Support seller-level analysis |

These datasets provided information about customer reviews, orders, delivery performance, products and sellers.


 6. Data Relationships

The datasets were connected using the following key fields:

- Order Reviews → Orders using `order_id`
- Orders → Order Items using `order_id`
- Order Items → Products using `product_id`
- Order Items → Sellers using `seller_id`

The order items dataset was important because it connected individual orders with the products and sellers involved.

Care was required when analysing these relationships because an order could contain multiple products or involve multiple sellers. Joining datasets without considering the correct level of analysis could result in duplicated records or misleading counts.


7. Data Quality Assessment

Data quality checks were performed before interpreting the analysis.

Key issues identified included:

| Data Quality Issue | Records |
| Missing review titles | 87,656 |
| Missing review messages | 58,247 |
| Review IDs associated with multiple orders | 789 review IDs |
| Missing customer delivery timestamps | 2,965 |
| Missing product categories | 610 |
| Carrier delivery timestamps before purchase timestamps | 166 |
| Customer delivery timestamps before carrier delivery timestamps | 23 |
| Orders marked as delivered without a customer delivery timestamp | 8 |

Additional checks identified:

- 1,603 review records were associated with the 789 repeated review IDs.
- 547 orders had multiple reviews.
- 202 of those orders had different review scores.
- No exact duplicate rows were reported in the selected datasets.

These issues were considered when defining the analysis and interpreting the results.

Missing review comments did not necessarily mean that a review record was missing. The review score was available for analysis even when the title or message was blank.


8. Analytical Approach

The project followed a structured Business Analysis framework.

### Stage 1: Business Needs Assessment & Project Planning

Defined the business problem, project objectives, scope and key business questions.

Stage 2: Stakeholder Engagement & Requirements Elicitation

Identified potential stakeholders and considered their information needs, including customer experience, operations and seller performance.

This was a portfolio exercise; formal stakeholder interviews were not conducted.

Stage 3: Business Process Modelling, Data Analysis & Gap Analysis

Examined the selected datasets, assessed data quality and explored relationships between customer reviews, orders, products and sellers.

Stage 4: Requirements Analysis & Solution Design

Translated the business questions into analytical requirements and prepared the data for analysis using Power Query.

Stage 5: Solution Evaluation & Recommendations

Evaluated the findings and developed recommendations based on the observed patterns.

Stage 6: Solution Validation & Implementation Support

Documented the findings, assumptions and limitations, and identified areas for future monitoring and validation.

Implementation and post-implementation testing were outside the scope of this project.


9. Key Findings

Finding 1: Overall Customer Satisfaction

The review dataset contained 99,224 review records.

| Review Score | Number of Reviews | Percentage |
| 1 star | 11,424 | 11.51% |
| 2 stars | 3,151 | 3.18% |
| 3 stars | 8,179 | 8.24% |
| 4 stars | 19,142 | 19.29% |
| 5 stars | 57,328 | 57.78% |

Key observations:

- 77.07% of reviews were rated 4 or 5 stars.
- 14.69% of review records were rated 1 or 2 stars.
- The average review score was approximately 4.09 out of 5.

For the order-level analysis, repeated review IDs associated with multiple orders were excluded.

After this exclusion, 97,530 unique orders were linked to the remaining review records. Of these, 14,212 orders were classified as having low customer satisfaction, representing 14.57% of reviewed orders.

The review-level and order-level percentages are different because they use different units of analysis.

Finding 2: Delivery Performance and Low Customer Ratings

Delivery performance was one of the strongest patterns identified in the analysis.

The delivery analysis included 94,780 eligible unique orders with valid purchase, customer delivery and estimated delivery timestamps.

Orders were classified as:

- On-time or early: Customer delivery date was on or before the estimated delivery date.
- Late: Customer delivery date was after the estimated delivery date.

| Delivery Performance | Eligible Orders | Low-Rating Orders | Low-Rating Rate 
| On-time or early | 88,472 | 8,116 | 9.17% |
| Late | 6,308 | 3,933 | 62.35% |

The low-rating proportion for late orders was 53.18 percentage points higher than for on-time or early orders.

Average purchase-to-delivery duration was:

| Delivery Performance | Average Duration |
| On-time or early | 10.98 days |
| Late | 33.79 days |

This indicates a strong association between late delivery and low customer ratings.

The analysis does not establish that late delivery alone caused low satisfaction. Other factors may also influence customer experience.

Finding 3: Product Categories

Product category analysis identified categories with higher proportions of low ratings.

Examples included:

| Product Category | Low-Rating Order-Category Pairs | Reviewed Order-Category Pairs | Low-Rating Rate |
| Men's Fashion | 29 | 110 | 26.36% |
| Office Furniture | 282 | 1,249 | 22.58% |
| Audio | 76 | 347 | 21.90% |
| Construction Tools & Safety | 34 | 166 | 20.48% |
| Home Comfort | 75 | 390 | 19.23% |

The analysis used distinct reviewed order-category pairs and included categories with at least 100 reviewed pairs.

Orders containing multiple categories could contribute to more than one category.

These results highlight categories that may require further investigation, rather than proving that the category itself caused dissatisfaction.

Finding 4: Seller Performance

Seller-level analysis identified differences in low-rating proportions across sellers.

Examples included:

| Seller | Low-Rating Orders | Reviewed Orders | Low-Rating Rate |
| Seller A | 69 | 113 | 61.06% |
| Seller B | 99 | 197 | 50.25% |

These examples were anonymised.

Seller analysis used distinct reviewed order-seller pairs and a minimum of 100 reviewed orders.

The results suggest that seller performance should be monitored alongside delivery performance, product category and review volume.

They should not be used to make conclusions about a seller without further investigation.


 10. Business Recommendations

Based on the findings, the following recommendations were developed.

 1. Investigate Late Deliveries

- Identify recurring delivery delays.
- Monitor late delivery rates and delivery duration.
- Investigate patterns by seller, product category and time period.
- Consider earlier identification of delayed orders.
- Provide customers with timely delivery updates when delays occur.

2. Monitor Seller Performance

- Track seller-level low-rating proportions.
- Use consistent definitions and minimum review volumes.
- Consider delivery performance, product categories and customer comments.
- Investigate recurring issues before taking action.
- Support sellers in identifying and addressing operational problems.

3. Investigate Product Categories with Higher Low-Rating Rates

- Review customer comments for recurring issues.
- Examine product descriptions and customer expectations.
- Investigate packaging, product quality and fulfilment concerns where relevant.
- Monitor category-level satisfaction consistently over time.

4. Improve Customer Feedback Monitoring

- Monitor the number and proportion of 1–2-star reviews.
- Track average review scores.
- Review recurring themes in customer comments.
- Distinguish review-level measures from order-level measures.

5. Strengthen Data Quality and Reporting

- Establish clear definitions for business metrics.
- Validate order and review identifiers.
- Investigate missing and inconsistent delivery timestamps.
- Monitor missing product category information.
- Apply consistent rules when handling repeated reviews and multiple products or sellers.



11. Tools & Technical Skills

 Microsoft Power Query

Used to examine and prepare the selected datasets for analysis.

Microsoft Power BI

Used to analyse customer satisfaction patterns and present findings through visualisations and dashboard-style reporting.

Business Analysis

Applied business problem definition, analytical requirements, data quality assessment, stakeholder consideration, findings evaluation and recommendation development.

 12. Project Limitations

The project has several limitations:

- The dataset is historical and represents a specific Brazilian e-commerce marketplace.
- The analysis identifies associations, not proven causes of customer dissatisfaction.
- Missing review comments limited the ability to analyse customer feedback themes comprehensively.
- Missing and inconsistent timestamps affected the number of orders eligible for delivery analysis.
- Repeated review IDs and multiple products or sellers per order required careful treatment of the analysis unit.
- Seller and category examples were based on a minimum review volume and should not be treated as definitive performance rankings.
- Formal stakeholder interviews, implementation, user acceptance testing and post-implementation evaluation were not conducted.


 13. Project Outcome

This project demonstrated how a Business Analyst can approach a business problem using structured analysis and data-driven evidence.

The most significant finding was the strong association between late deliveries and low customer ratings:

- Late delivery low-rating rate: 62.35%
- On-time or early delivery low-rating rate: 9.17%
- Difference: 53.18 percentage points

The findings were translated into recommendations focused on delivery monitoring, seller performance, product categories, customer feedback and data quality.

The project helped develop my understanding of how to move from a business problem to data analysis and then translate findings into practical recommendations that support better business decisions.

14. Disclaimer

This is an independent portfolio project completed using a publicly available dataset. It is not commissioned by, affiliated with or endorsed by Olist.

The findings and recommendations are based on the selected data and the analytical approach described in this project.


