
-----------------------------------------------
## V_C_SalesSummary

**Description:**
 
vw_SalesSummary view aggregates transactional sales data for reporting. It combines primary sales tables with reference data for customers and products. The view is used primarily by finance and BI teams for trend analysis and performance dashboards.</p>


Column Name | Source Transformation | Enterprise Definition | Presentation Notes
-- | -- | -- | --
SaleDate | Converted from OrderDate (datetime → date only) | The calendar date the sale occurred | Displayed in YYYY-MM-DD format
CustomerID | Directly mapped from source Customer.CustomerID | Unique identifier for the customer | Often hidden in reports, used as a key
CustomerName | Concatenation of FirstName + ' ' + LastName | Full name of the customer | Shown in reports as “Customer”
ProductID | Directly mapped from Product.ProductID | Unique identifier for the product | Key for drill-throughs in dashboards
ProductName | Normalized to title case | Name of the product as marketed | Displayed in user-facing reports
QuantitySold | Summed from line-item quantities in SalesDetail | Number of units sold per transaction line | Numeric, aggregated in summaries
NetSalesAmount | Calculated: UnitPrice * Quantity - Discounts | Net sales revenue after discounts | Shown in currency format, 2 decimals
Region | Derived via join with Customer.RegionCode → RegionName | Geographic sales region | Grouping field in dashboards/reports

-------------------------------

