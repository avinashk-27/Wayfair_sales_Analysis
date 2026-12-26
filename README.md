<h1>Wayfair Sales Analysis: 2024 vs 2025</h1>

<h3>An exploratory analysis of an online home-goods retailer's orders. It looks at how revenue changed month by month, which categories and products sell best, how the category mix shifts through the year, and which categories have the most returns and cancellations.</h3>


## Data

Four CSV files:

| File | Rows | Columns |
| :--- | ---: | :--- |
| `customers.csv` | 3,600 | `customer_id`, `signup_date`, `state`, `acquisition_channel` |
| `orders.csv` | 9,245 | `order_id`, `customer_id`, `order_date`, `status`, `payment_method`, `discount_code`, `shipping_fee` |
| `order_items.csv` | 15,608 | `order_id`, `product_id`, `quantity`, `unit_price`, `discount_amount` |
| `products.csv` | 90 | `product_id`, `product_name`, `category`, `list_price`, `unit_cost` |

Order statuses are `completed`, `returned`, and `canceled`.


## Data Cleaning

- **`customers`:** 0 missing values and 0 duplicate rows; kept as-is.
- **`orders`:** Dropped 38 duplicate rows; kept 7,834 `NaN` values in `discount_code` because null indicates no promo code was used.
- **`products`:** Stripped whitespace and title-cased `category` labels, consolidating inconsistent strings (`decor`, ` Bedding`, `FURNITURE`) into 8 categories (`Kitchen`, `Bedding`, `Furniture`, `Decor`, `Outdoor`, `Bath`, `Lighting`, `Storage`).
- **`items`:** 0 duplicate rows and 199 missing `unit_price` values. Computed missing price fallback from `list_price` with a year uplift (`1.00` for 2024, `1.05` for 2025), rounded to 2 decimals.
- **Revenue scope:** Calculated line-item product revenue as `quantity * unit_price - discount_amount` (shipping excluded) and filtered to `status == "completed"` (`14,283` of `15,608` merged rows).


<h3>Key Results:</h3>

### 1. Monthly Revenue (2024 vs. 2025)
Every month in 2025 outperformed the same month in 2024, led by August (`+44.8%`) and June (`+36.3%`). November is the peak month in both years (`$99,725.0` in 2024 vs. `$127,233.1` in 2025, `+27.6%`).

| Month | 2024 ($) | 2025 ($) | YoY Change (%) |
| :--- | ---: | ---: | ---: |
| Jan | 54,107.6 | 72,297.9 | +33.6% |
| Feb | 62,945.7 | 69,676.9 | +10.7% |
| Mar | 70,885.8 | 77,653.2 | +9.5% |
| Apr | 64,177.3 | 79,149.1 | +23.3% |
| May | 72,246.9 | 81,840.6 | +13.3% |
| Jun | 66,600.4 | 90,781.4 | +36.3% |
| Jul | 76,264.1 | 82,258.7 | +7.9% |
| Aug | 61,490.7 | 89,058.4 | +44.8% |
| Sep | 60,028.0 | 74,622.6 | +24.3% |
| Oct | 66,652.9 | 81,635.2 | +22.5% |
| Nov | 99,725.0 | 127,233.1 | +27.6% |
| Dec | 86,011.9 | 90,777.5 | +5.5% |

### 2. Category Performance & Seasonality
All 8 categories grew in 2025. `Furniture` generated the highest revenue in both years, while `Storage` grew fastest (`+41.9%`).

| Category | 2024 ($) | 2025 ($) | YoY Change (%) | Orders | Returned (%) | Canceled (%) | Avg Category Spend ($) | Avg Whole Order ($) |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Furniture | 141,549.4 | 177,043.7 | +25.1% | 1,007 | 11.7% | 3.1% | 371.3 | 502.1 |
| Kitchen | 122,232.5 | 153,870.6 | +25.9% | 2,844 | 4.1% | 3.8% | 105.5 | 238.4 |
| Decor | 125,814.8 | 148,552.7 | +18.1% | 2,729 | 4.2% | 3.5% | 108.9 | 235.4 |
| Bedding | 122,968.9 | 141,352.4 | +14.9% | 1,800 | 5.1% | 3.3% | 160.2 | 286.9 |
| Lighting | 105,226.0 | 129,357.0 | +22.9% | 1,227 | 4.0% | 2.9% | 205.4 | 340.8 |
| Outdoor | 116,412.2 | 127,685.2 | +9.7% | 1,353 | 4.4% | 3.7% | 196.4 | 331.3 |
| Storage | 57,048.0 | 80,930.0 | +41.9% | 1,733 | 4.2% | 3.3% | 86.1 | 231.8 |
| Bath | 49,884.6 | 58,193.1 | +16.7% | 1,643 | 4.4% | 4.6% | 72.3 | 210.3 |


### 3. Furniture Return Rate
- `Furniture` has the highest average category spend per order (`$371.3`), but its return rate (`11.7%` overall; `11.5%` in 2024 and `11.9%` in 2025) is nearly 3x that of every other category (`4.0%–5.1%`).
- Returned `Furniture` lines accounted for `$17,037` of lost revenue in 2024 and `$20,504` in 2025.

## Recommendations

1. **Plan stock and campaigns around the two seasonal peaks:** Ramp `Outdoor` inventory in March (share jumps from `9.1%` to `20.9%` between March and April) and stage `Decor` stock and promotions ahead of November. During slower months (Jan–Mar and Sep–Oct), promote steady, higher-ticket or fast-growing categories (`Lighting`, `Bedding`, and `Storage`).
2. **Investigate and cut `Furniture` returns:** Audit return reasons across `Furniture`

## Limitations
Only two years of data, so the seasonal pattern is based on two cycles.
Returned orders are removed from revenue, but return-handling and shipping costs are not in the data, so the true cost of returns is higher than shown.
Return and cancel rates cannot be attributed to a single category in orders that contain several.

## Tools
Python,Numpy,Matplotlib
