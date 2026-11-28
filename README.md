# Amazon India Sales Dashboard

**Student:** Anmol Kumar | **Tool used:** Microsoft Excel

## 1. Project overview

Manoj needs to give his manager, Ravi, a performance report on Amazon India orders. Ravi has no technical background, and the raw order data is too large to read directly. I built a one-page Excel dashboard that answers four questions in plain language: how sales and profit are trending, which categories and products drive them, how much revenue is lost to returns and cancellations, and how payment, fulfilment and states perform. This project was built for the Sapphire IQ Data Analytics Internship.

## 2. Dataset

- 10,000 orders and 13 columns, from 1 Jan 2024 to 30 Aug 2026
- 5 categories, 25 products, 10 ship-to states
- Fields: Order ID, Order Date, Category, Product, Quantity, Unit Price (INR), Discount %, Total Sales (INR), Profit (INR), Payment Method, Fulfilment, Order Status, Ship State
- The brief asked for four things: overall sales and profit with a monthly trend, category and product performance, order status and revenue loss, and payment, fulfilment and state performance. All four are on the dashboard page.

## 3. Data preparation

- **Checks done:** No missing values in any column. No duplicate rows and no duplicate Order IDs. No zero or negative quantities or sales values. The date range matches the original file.
- **Fields I created:** Month_Start and Year, added to the Data sheet to build the monthly trend.
- **Date handling:** The Order Date column is kept exactly as received.
- **Cancelled and returned orders:** Total sales and order counts include every order as recorded. Returned and cancelled orders are then shown separately as lost sales in the Order Status section, so the dashboard shows both the headline sales and the real revenue picture.
- **Profit:** The source data records profit only for Delivered and Shipped orders. Returned and cancelled orders have zero profit.
- The original dataset is kept unedited in the repository.

## 4. KPI definitions

- **Total Sales** = SUM of Total Sales (INR)
- **Total Profit** = SUM of Profit (INR)
- **Total Orders** = COUNTA of Order ID (the header row is excluded)
- **Profit Margin %** = Total Profit / Total Sales
- **Average Order Value** = Total Sales / Total Orders
- **Return Rate %** = Returned orders / Total orders (COUNTIF on Order Status)
- **Cancellation Rate %** = Cancelled orders / Total orders
- **Revenue Lost** = Sales value of Returned and Cancelled orders

## 5. Dashboard preview

![Dashboard](dashboard.png)

## 6. Key findings

1. **Healthy margin overall:** Sales are ₹15.58 Cr and profit ₹3.32 Cr, a 21.3% profit margin.
2. **Growth is real:** The latest 6 months average ₹53.5 lakh a month, up 13.9% on the previous 6 months. Sales are up 7.5% and profit up 9.6% versus the same months last year.
3. **Heavy concentration risk:** Electronics & Mobiles generates 79.3% of sales and 79.3% of profit. The top 5 products make up 79.3% of sales, and Laptop Backpack alone is 17.0%.
4. **Returns and cancellations cost 10.0% of sales:** 4.9% of orders are returned and 5.0% are cancelled, losing ₹156.5 lakh. 81.5% of orders were delivered and 8.7% are still in transit.
5. **Losses cluster in specific places:** Electronics & Mobiles has the highest return rate (5.4%) and Apparel & Fashion the highest cancellation rate (5.7%).

Also worth noting: Filter Coffee Powder and Assorted Dry Fruits 500g have the lowest sales (about ₹2.5 lakh and ₹2.9 lakh). UPI accounts for 50.4% of sales and Amazon FBA for 69.0%. Maharashtra is the top state at 19.0% of sales, followed by Karnataka and Delhi.

## 7. Recommendations

1. **Reduce dependence on Electronics & Mobiles.** With 79.3% of sales in one category, a supply or demand shock would hit the whole business. Grow the other four categories, starting with products that already sell steadily.
2. **Cut returns in Electronics & Mobiles.** It has the highest return rate (5.4%) in the category that earns the most, so each point of reduction recovers the most revenue. Review product descriptions, packaging and quality for the most-returned items.
3. **Fix the weak spots.** Decide whether to promote, reprice or drop Filter Coffee Powder and Assorted Dry Fruits 500g, and investigate why Apparel & Fashion orders are cancelled at 5.7%.

## 8. How to use the dashboard

The Dashboard sheet shows results for all orders, from Jan 2024 to Aug 2026, on one page: KPI cards, the monthly trend, category and product charts, order status, and payment, fulfilment and state views. Each section has a written insight underneath that is calculated from the data. The supporting tables are on the Sales_Profit, Category_Product, Order_Status and Pay_Fulfil_Geo sheets, and the source data is on the Data sheet.

## 9. Limitations

- The dashboard shows all years together and has no working filter, so it cannot be narrowed to one year or category.
- Profit is recorded only for Delivered and Shipped orders, so the margin on total sales is slightly understated, because returned and cancelled sales carry no profit.
- The dataset covers only 10 states and 25 products, so it may not represent all of Amazon India.
- The dashboard describes what happened. It does not forecast future sales.

## Files

- [Amazon_India_Dashboard.xlsx](Amazon_India_Dashboard.xlsx): full workbook with the dashboard and analysis sheets
- [Amazon_India_Dashboard_Sapphire_IQ.pdf](Amazon_India_Dashboard_Sapphire_IQ.pdf): original project brief from Sapphire IQ
- [Amazon_Sales_Data_India.xlsx](Amazon_Sales_Data_India.xlsx): original dataset
- [dashboard.png](dashboard.png): screenshot of the finished dashboard



## Author

**Anmol Kumar**, Data Analyst | [LinkedIn](https://www.linkedin.com/in/anmol-kumar-245493425) | [Portfolio](https://anmolswebiste.lovable.app)
