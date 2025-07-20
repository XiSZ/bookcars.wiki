## Pricing Fields

Cars have the following pricing fields:

* Daily price (1 day - required)
* Discounted Daily price (1 day - optional)
* Hourly price (1 hour -optional)
* Discounted Hourly price (1 hour - optional)
* Bi-Weekly price (3 days - optional)
* Discounted Bi-Weekly price (3 days - optional)
* Weekly price (7 days - optional)
* Discounted Weekly price (7 days - optional)
* Monthly price (30 days - optional)
* Discounted Monthly price (30 days - optional)
* Date Based Price Rates (optional)

Only Daily price is required. Other prices are optional.

## Discounted Prices

For any price, if discounted price is set, discounted price will take over normal price.

The discounted price should be equal to a total of (price - discount). For example, if the weekly price is $200, the discounted weekly price should be, for instance, $180. The same goes for discounted daily, discounted bi-weekly and discounted monthly prices.

The discounted price is not discount only. It is the total of (price - discount). If the discounted price is wrong, price calculation will be wrong.

## Date Based Price Rates

You can add date based price rates (startDate, endDate, dailyPrice) from create car and update car pages from the admin dashboard. You need to toggle **Date Based Price** option first.

If you want to set a rate for only one day for example 02/16/2025, you need to set startDate and endDate to 02/16/2025.

Date based price rates are used with daily price to calculate the total price.

## Price Change Rate

You can set a **price change rate (+/- %)** from the **Create Supplier** and **Update Supplier** pages in the admin dashboard. This rate is applied to calculate the total rental price, and it can be either **positive** (markup) or **negative** (discount). Only admins can edit this field.

If the **price change rate** is **positive**, the total price increases.

If the **price change rate** is **negative**, the total price decreases.

For example if the price change rate is equal to `10%` and the rental price is `$100`, the total price will be: `$100 + $100 * 10% = $110`

And if the price change rate is equal to `-10%` and the rental price is `$100`, the total price will be: `$100 - $100 * 10% = $90`

This feature allows flexible pricing adjustments based on supplier preferences.

## Calculation Algorithm

BookCars supports two modes of pricing calculation:

### Date-Based Price Rates

If the **Date-based price rates** option is enabled, pricing is calculated **per day** based on the configured date-specific rates.

#### How it works:

1. The calculation starts at the **booking start date**.
2. For each day in the rental period:
   - The system checks if the current date falls within any defined **price rate range** (`startDate` to `endDate`).
   - If a match is found, the corresponding **custom price rate** is applied.
   - If no match is found, the system falls back to the car’s **daily** or **discounted daily** price.
3. The matched price is added to the total.
4. The loop continues until the **booking end date** is reached.

### Default Pricing Calculation (if date-based pricing is disabled)

If date-based pricing is disabled, pricing is calculated using the car’s predefined pricing tiers.

#### Basic Rules

- **If no pricing tiers are set:**  
  `Price = TotalDays × DailyPrice`

- **If hourly price is set and rental duration is less than one day:**  
  `Price = TotalHours × HourlyPrice`

- **If hourly price is set and rental duration is more than one day:**  
  `Price = (FullDays × DailyPrice) + (RemainingHours × HourlyPrice)`

- **If hourly price is not set and rental is less than one day:**  
  `Price = 1 × DailyPrice`

- **If weekly / bi-weekly / monthly prices are set:**  
  The system selects the **most cost-efficient combination** of:
  - `MonthlyPrice`
  - `WeeklyPrice`
  - `BiWeeklyPrice` (3-day blocks)
  - `DailyPrice`
  - `HourlyPrice` (for leftover hours)

### Examples

#### Example 1: Rental for 10 Hours

1. If **HourlyPrice** is set:  
   `Price = 10 × HourlyPrice`

2. If **HourlyPrice** is not set:  
   `Price = 1 × DailyPrice`

---

#### Example 2: Rental for 36 Hours (1 day and 12 hours)

1. If **HourlyPrice** is set:  
   `Price = 1 × DailyPrice + 12 × HourlyPrice`

2. If **HourlyPrice** is not set:  
   `Price = 2 × DailyPrice`

---

#### Example 3: Rental for 10 Days

1. If **Weekly** and **Bi-Weekly** prices are set:  
   `Price = 1 × WeeklyPrice + 1 × BiWeeklyPrice`

2. If only **Bi-Weekly** is set:  
   `Price = 3 × BiWeeklyPrice + 1 × DailyPrice`

3. If no pricing tiers are set:  
   `Price = 10 × DailyPrice`

---

#### Example 4: Rental for 42 Days

1. If **Monthly**, **Weekly**, and **Bi-Weekly** prices are set:  
   `Price = 1 × MonthlyPrice + 1 × WeeklyPrice + 1 × BiWeeklyPrice + 2 × DailyPrice`

2. If **Monthly** and **Weekly** prices are set:  
   `Price = 1 × MonthlyPrice + 1 × WeeklyPrice + 5 × DailyPrice`

3. If **Monthly** and **Bi-Weekly** prices are set:  
   `Price = 1 × MonthlyPrice + 4 × BiWeeklyPrice`

4. If only **Monthly** price is set:  
   `Price = 1 × MonthlyPrice + 12 × DailyPrice`

5. If no pricing tiers are set:  
   `Price = 42 × DailyPrice`

### Function Reference

This pricing logic is implemented in the following function: [**calculatePrice**](https://github.com/aelassas/bookcars/blob/1e8aed5e023fb083c7cf7153ade26ca6c0238f4f/packages/bookcars-helper/index.ts#L271)

This function is used by **both the frontend and mobile app** to ensure consistent and accurate pricing across all platforms.

It dynamically applies the appropriate price tiers based on:
- Rental duration (in days and hours)
- Available pricing fields (hourly, daily, bi-weekly, weekly, monthly)
- Optional date-based overrides

