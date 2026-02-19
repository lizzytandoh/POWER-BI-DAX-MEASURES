# Order KPI DAX Measures
These formulas power the SwiftBuy Sales Dashboard.

## Data Model (Star Schema)
![SwiftBuy Sales Data Model](DATA MODELLING SCREENSHOT OF SWIFTBUY SALES.png)

*Power BI Star schema for organizing data.*

---

##  Measures

Average Cancellation Rate = DIVIDE(CALCULATE(COUNTROWS('Fact table'),'Fact table'[OrderStatus]="cancelled"),COUNTROWS('Fact table', 0)
Average Completion Rate = DIVIDE(CALCULATE(COUNTROWS('Fact table'),'Fact table'[OrderStatus]="completed"),COUNTROWS('Fact table',0)
Total Revenue completed=calculate(SUM('Fact table'[Revenue]),'fact table'[Order Status]"completed")
Discount impact = DIVIDE([Total Discount],[Total Revenue Completed],0)
Average Return Rate = DIVIDE(CALCULATE(COUNTROWS('Fact table'),'Fact table'[OrderStatus]="returned"),COUNTROWS('Fact table'),0)
Total Order = CALCULATE(DISTINCTCOUNT('Fact table'[TransactionID]),'Fact table'[OrderStatus]="completed")
