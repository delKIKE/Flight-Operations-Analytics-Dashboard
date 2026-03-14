# Flight Performance Dashboard

## Overview
This project visualizes flight performance data across major U.S. airports and airlines. The dashboard provides insights into flight volumes, delays, cancellations, and operational trends. It was built to demonstrate data analysis, visualization, and dashboard design skills.

## Data Sources
The dashboard is powered by three CSV files included in this repository:

- **`airports.csv`** — Airport metadata (IATA code, name, city, state, country, latitude, longitude).  
- **`airlines.csv`** — Airline metadata (IATA code, airline name).  
- **`cancellation_codes.csv`** — Cancellation reason codes and descriptions (Airline/Carrier, Weather, National Air System, Security).  

These files provide the lookup tables used to enrich flight statistics.

## Dashboard Features
The dashboard includes the following visualizations:

- **Total Flights** — Monthly trend of total flights and % on‑time.  
- **Delayed Flights** — Monthly trend of delayed flights and % delayed.  
- **Canceled Flights** — Monthly trend of cancellations and % canceled.  
- **Flights by City** — Bar chart showing flight volumes for major airports (e.g., ATL, ORD, DFW, DEN, LAX).  
- **% Delayed by Airline** — Comparison of delay rates across airlines (United, Southwest, Spirit, JetBlue, Frontier, American, Alaska, SkyWest, etc.).  
- **Canceled Flights by Reason** — Donut chart breaking down cancellations by cause (Airline/Carrier, Weather, National Air System, Security).  
- **% Canceled by Day of Week** — Distribution of cancellations across weekdays.  
- **Flight Status Summary** — Overall proportions of on‑time, delayed, and canceled flights.

## Tech Stack
- **Data Processing:** Python (Pandas, NumPy)  
- **Visualization:** Matplotlib / Plotly / Seaborn (depending on your implementation)  
- **Dashboard Framework:** Streamlit / Dash / Power BI (specify what you used)  

Update this section with the exact tools you used so recruiters see your technical stack.

## Usage
1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/flight-performance-dashboard.git
   cd flight-performance-dashboard
