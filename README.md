# Brazilian E-Commerce Analytics Dashboard (Olist)

End-to-end analysis of the [Olist Brazilian E-Commerce dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce): data cleaning and EDA in Python, then a 6-page Power BI dashboard covering sales, customers, products, sellers, delivery and reviews.

**Headline finding:** late delivery is the clearest driver of unhappy customers. Orders delivered after the estimated date average **2.6 stars vs 4.3** for on-time orders, and **54% of them get a 1–2 star review vs 9%**.

## Dataset

| | |
|---|---|
| Orders | 99,441 (2016-09 → 2018-08; 97% delivered) |
| Unique customers | 96,096 |
| Order items | 112,650 |
| Products / categories | 32,951 / 71 |
| Sellers | 3,095 |

Nine relational CSV tables (orders, items, payments, reviews, customers, sellers, products, geolocation, category translation).

## Dashboard

Dashboard KPIs: **16.01M** total revenue (price + freight), **99K** orders, **96K** customers, average order value **160.99**, average rating **4.09**.

| Executive Summary | Products & Sales |
|---|---|
| ![Executive summary](images/01_executive_summary.png) | ![Products and sales](images/03_products_sales.png) |

| Sellers | Logistics & Delivery |
|---|---|
| ![Sellers](images/04_sellers.png) | ![Logistics and delivery](images/05_logistics_delivery.png) |

### Reviews & Payments

![Reviews and payments](images/06_reviews_payments.png)

## Key Insights

Figures below are computed in pandas on delivered orders (item prices, freight excluded) unless noted.

- **Customers rarely come back.** 96.9% of customers placed exactly one order; only 3.1% ordered again. Retention, not acquisition, is the biggest growth lever.
- **Late delivery hurts ratings.** About 8% of delivered orders arrive after the estimated date. Their average rating is 2.57 vs 4.29 for on-time orders, and 54% of late orders get a 1–2 star review (9% for on-time).
- **Delivery speed improved, but distance matters.** Average delivery time is about 12 days overall and fell from ~20 days in 2016 to ~12 in 2018. Northern states (RR, AP, AM) wait roughly 25–30 days versus ~9 days in São Paulo.
- **Revenue is geographically concentrated.** São Paulo state generates 38% of revenue; SP, RJ and MG together generate 63%.
- **Seller revenue is concentrated too.** The top 10% of sellers account for 67.5% of item revenue, and sellers based in São Paulo generate the bulk of seller revenue (see the Sellers page).
- **Categories are fairly spread out.** The top five (health & beauty 9.3%, watches & gifts 8.8%, bed/bath/table 7.7%, sports & leisure 7.2%, computer accessories 6.7%) make up about 40% of revenue.
- **Credit card dominates payments.** 78% of payment value (77% of orders) goes through credit card, followed by boleto at 18%.
- **Strong growth.** Monthly orders grew from ~750 (Jan 2017) to 7,000+ in early 2018, with a spike in November 2017 (7,289, Black Friday).

## Workflow

1. **Cleaning** – missing values, duplicates, data types, date parsing.
2. **Feature engineering** – revenue per order, delivery days, late-delivery flag, customer type.
3. **EDA** – orders, customers, products, sellers, delivery, reviews, payments (Python: pandas, NumPy, Matplotlib).
4. **Dashboard** – Power BI with DAX measures, 6 report pages.

## Tools

Python (pandas, NumPy, Matplotlib), Power BI, DAX.

## Repository contents

- `Barzilin E-Commerce By Olist(cleaning & preprocessing& EDA).ipynb` – cleaning, preprocessing and EDA notebook.
- `images/` – dashboard screenshots.

## Limitations

- The dataset covers a single marketplace from 2016–2018 and there is no information on customer acquisition cost or margins, so revenue is gross sales, not profit.
- Late delivery and rating are correlated here; this analysis does not prove causality (late orders may also differ in product type, seller or region).
- The notebook reads the CSVs from a local path; update the path at the top of the notebook to where you saved the Kaggle files.

## Author

Mohamed Salama – [GitHub](https://github.com/mohamedsal100)
