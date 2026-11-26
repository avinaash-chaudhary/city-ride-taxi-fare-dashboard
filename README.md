# City Ride Taxi Fare Dashboard (Power BI)

An end-to-end Power BI dashboard that analyzes 150,000 taxi ride bookings
(Jan-Dec 2024) to understand revenue, demand, cancellations and customer
satisfaction.

## Dashboard Preview
![Dashboard]<img width="1370" height="725" alt="Summary" src="https://github.com/user-attachments/assets/f3eb31f1-398f-4dbb-9c82-5925e5cfc39c" /><img width="1303" height="725" alt="Overall" src="https://github.com/user-attachments/assets/bef201db-025c-4b4b-b3d0-625c300d8583" /><img width="1326" height="720" alt="Vechicle Type" src="https://github.com/user-attachments/assets/10902d17-11bf-47cb-b9ed-bb21dc606cbf" />




## Business Questions Answered
- How much revenue is generated, and which vehicle types drive it?
- What is the average fare and ride distance?
- What share of bookings are completed, cancelled or incomplete, and why?
- How do driver and customer ratings vary across vehicle types?
- Which payment methods do customers prefer?
- At what hours and in which months is demand highest?

## Dashboard Pages
| Page | What it shows |
|---|---|
| Overall | Booking trend over time, status split, key KPIs |
| Vehicle Type | Performance metrics for each vehicle category |
| Revenue | Revenue by vehicle type and payment method |
| Cancellation | Cancellation split and reasons (customer vs driver) |
| Ratings | Driver and customer rating analysis |
| Summary | Executive view with gauge, KPI cards and combo charts |

## Key Insights
- 62% of bookings are completed; 25% are cancelled (18% by drivers, 7% by customers).
- Total revenue from completed rides is about Rs 47.3M, with an average fare of Rs 508.
- Auto is the top revenue vehicle type, followed by Go Mini and Go Sedan.
- UPI is the most used payment method (about 45% of revenue).
- Demand peaks around 6 PM, which points to evening rush-hour demand.
- Driver-side cancellations are 2.5x customer-side cancellations, a major area to improve.

## Tools
Power BI Desktop, DAX, Power Query

## Dataset
150,000 rows, 21 columns: booking status, vehicle type, pickup and drop
location, booking value, ride distance, ratings, payment method,
cancellation reasons.

## Repository Structure
```
├── data/rideBookings.csv
├── dashboard/city_ride_dashboard.pbix
├── images/dashboard.png
└── README.md
```
