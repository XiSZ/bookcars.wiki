Cars have the following pricing fields:

* Daily price (1 day - required)
* Bi-Weekly price (3 days -optional)
* Weekly price (7 days -optional)
* Monthly price (30 days -optional)

Only Daily price is required. Other prices are optional.

Here is an example calculation for 10 days:
1. If Weekly price is set, `price = 2 * WeeklyPrice`
2. If Bi-Weekly price is set, `price = price + 1 * BiWeeklyPrice` otherwise `price = price + 3 * DailyPrice`

Here is an example calculation for 42 days:
1. If Monthly price is set, `price = 1 * MonthlyPrice`
2. If Weekly price is set and  Bi-Weekly price is set, `price = price + 1 * WeeklyPrice + 1 * BiWeeklyPrice + 2 * DailyPrice`
3. If Weekly price is set and  Bi-Weekly price is not set, `price = price + 1 * WeeklyPrice + 5 * DailyPrice`
4. If Weekly price is not set and  Bi-Weekly price is set, `price = price + 4 * BiWeeklyPrice`
5. If Weekly price is not set and  Bi-Weekly price is not set, `price = price + 12 * DailyPrice`


