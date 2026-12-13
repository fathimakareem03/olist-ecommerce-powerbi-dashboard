# Olist E-Commerce Sales \& Customer Satisfaction Dashboard

An interactive 4-page Power BI dashboard built on the **Olist Brazilian E-Commerce dataset**, a real dataset of about 99,000 orders from 2016 to 2018. The project asks one business question: **what really drives customer satisfaction, and where should the company act?**

!\[Dashboard preview](01-INTRODUCTION.png)

## Key findings

* **Delivery drives reviews.** On-time orders average about **4.3 stars**. Late orders average about **2.6 stars**.
* **Power BI's Key Influencers (AI) visual confirms it.** On-time delivery lifts the average review score by about **1.65 points**, the strongest factor tested.
* **Late deliveries cluster in Brazil's Northeast states**, which are far from the main hub in the Southeast. A region-specific logistics fix would be more effective than a company-wide one.
* **Product category does not explain satisfaction.** Average review scores stay close to 4 stars across categories, so the problem is operational, not product-related.
* **Business snapshot:** 99,441 orders, R$13.59M in sales, 4.09 average rating, 91.9% on-time delivery.

## Dashboard pages

|Page|What it answers|
|-|-|
|**Introduction**|Project context, headline stats, and clickable navigation|
|**Overview**|How big is the business, which categories sell most, and how sales trend over time|
|**Delivery Performance**|How often and where orders arrive late, and what that does to reviews|
|**Customer Satisfaction**|What drives review scores (AI Key Influencers), plus 5-star and 1-star share|

## Screenshots

|Overview|Delivery Performance|Customer Satisfaction|
|-|-|-|
|!\[Overview](02-OVERVIEW.png)|!\[Delivery](03-DELIVERY%20PERFORMANCE.png)|!\[Satisfaction](04-CUSTOMER%20SATISFACTION.png)|

## Data model

Eight tables are connected with seven one-to-many relationships, with **Orders** at the centre.

```
Customers → Orders → Order Items → Products → Category Translation
                ├──→ Reviews          └──→ Sellers
                └──→ Payments
```

The 1M-row geolocation table was left out on purpose, because state-level mapping did not need it.

## DAX measures

|Name|Type|Purpose|
|-|-|-|
|`Delivery Status`|Calculated column|Labels each order Late or On Time by comparing actual and estimated delivery dates|
|`Late Delivery %`|Measure|Late orders divided by delivered orders|
|`On Time Delivery %`|Measure|1 minus Late Delivery %|
|`Avg Delivery Days`|Measure|Average days from purchase to delivery|
|`Five Star %` / `One Star %`|Measures|Share of reviews with 5 or 1 stars|

## Tools and skills

Power BI Desktop, Power Query, DAX, data modeling, conditional formatting, a custom JSON theme, the AI Key Influencers visual, and filled map visuals.

## Data preparation

* Set data type detection to the entire dataset instead of the first 200 rows.
* Checked and corrected column types.
* Fixed the broken headers on the category translation table.
* Investigated missing values before keeping them. For example, about 2% of orders have no delivery date because they were cancelled or never delivered.

## Known limitations

* The dataset ends around September 2018, so the drop at the end of the sales trend is a data cutoff, not a real decline.
* The 15% late-delivery target on the gauge is an assumed threshold, not a company figure.
* `Delivery Status` labels orders with no delivery date as "On Time". `Late Delivery %` is unaffected because it counts delivered orders only, but the donut chart includes them. A "Not Delivered" label would fix this.
* The analysis shows association, not proof of causation.
* There is no cost or profit data, so profitability is not analysed.

## Files

|File|Description|
|-|-|
|`OLIST DASHBOARD.pbit`|Power BI template. Open it and point it at the CSV files|
|`olist\_theme.json`|Custom colour theme (navy, teal, coral)|
|`01` to `04` PNG files|Page previews|

## How to run it

1. Download the dataset from Kaggle: [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce).
2. Open `OLIST DASHBOARD.pbit` in Power BI Desktop and point it to your downloaded CSV folder when prompted.
3. If the map shows as disabled, go to *File → Options and settings → Options → Global → Security* and enable map visuals.

## Data source

Olist Brazilian E-Commerce Public Dataset on Kaggle. The dataset belongs to Olist, and this project is an independent analysis of it.

## Author

**Fathima Abdul Kareem**

