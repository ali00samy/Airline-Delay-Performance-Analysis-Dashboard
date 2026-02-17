# ✈️ Airline Delay & Performance Analysis Dashboard

## 📊 Project Overview
This project analyzes airline performance and delay patterns using a real-world Flights Delay dataset.

The goal is to build a complete BI pipeline from raw data to an interactive Power BI dashboard, focusing on delays, carriers, routes, and time-based performance. 

The dashboard helps answer key business questions such as:
* Which airlines have the highest delays?
* When during the day do delays peak?
* What are the main causes of delays?
* Which routes or airports are most affected?

---

## 🧰 Tools & Technologies
* **Power BI** – Data modeling, DAX measures, and dashboard creation
* **Power Query** – Data cleaning and transformations
* **Star Schema Modeling** – Fact and dimension tables

---

## 📁 Dataset
The project uses three main CSV files:

### 1. DelayedFlights (Fact Table)
Contains flight-level operational data:
* Date and time details
* Departure and arrival times (scheduled vs. actual)
* Delay minutes
* Origin and destination airports
* Delay causes (Weather, Carrier, NAS, etc.)

### 2. Carrier (Dimension)
* IATA carrier code
* ICAO code
* Airline name

### 3. Airport Codes (Dimension)
* Airport IATA code
* Country and region
* Airport name
* Latitude and longitude

---

## 🧱 Data Model (Star Schema)

### Fact Table
**FactFlights**
* Flight date
* Carrier key
* Origin airport key
* Destination airport key
* Time keys (departure and arrival)
* Delay metrics

### Dimension Tables
* **DimCarrier** – Airline information
* **DimAirport** – Airport details
* **DimTime** – Hourly time dimension (00:00–23:59)

---

## ⏱ Time Dimension
A custom **DimTime** table was created to:
* Standardize time analysis
* Enable comparison between **Scheduled times** and **Actual times**

**The model uses:**
* **Active relationship:** Actual Arrival Time
* **Inactive relationships:** Scheduled/Actual departure and scheduled arrival
* These are activated in measures using `USERELATIONSHIP`.

---

## 📐 Key Measures (DAX)

**Total Flights**
```dax
Total Flights = COUNTROWS(FactFlights)
```
**Average Arrival Delay**
```dax
Avg Arrival Delay = AVERAGE(FactFlights[ArrDelay])
```
**Average Departure Delay**
```dax
Avg Departure Delay = AVERAGE(FactFlights[DepDelay])
```
**Average Arrival Delay (Scheduled)**
```dax
Avg Arrival Delay (Scheduled) =
CALCULATE(
    AVERAGE(FactFlights[ArrDelay]),
    USERELATIONSHIP(FactFlights[CRSArrTimeKey], DimTime[TimeKey])
)
```
## 📊 Dashboard Pages
### 1. Overview
  #### High-level KPIs:
  * Total Flights
  * Average Arrival Delay
  * Average Departure Delay
  * Cancellation Rate

  #### Visuals:
  * Delay trends over time
  * Delay causes breakdown
  * Flights by time of day

### 2. Carrier Analysis
  #### Focuses on airline performance:
  * Average delay by carrier
  * Total flights per carrier
  * Delay causes by airline
  * On-time performance comparison

### 3. Time-of-Day Analysis
 #### Examines how delays change during the day:
  * Average delay by hour
  * Morning vs. afternoon vs. evening vs. night performance
  * Scheduled vs. actual delay comparisons

## 🎯 Key Insights
  * Evening and night flights tend to experience higher delays.
  * Some carriers consistently outperform others in on-time performance.
  * Late aircraft and NAS delays are major contributors to overall delays.

## 🚀 How to Use

1. Download the .pbix file.
2. Open it using Power BI Desktop.
3. Interact with filters, slicers, and drillthrough pages.

## 📷 Dashboard Screenshots
<img width="1443" height="805" alt="airline-hero" src="https://github.com/user-attachments/assets/223cc541-b62f-4e7e-a6d9-bae328bd4543" />
<img width="1446" height="808" alt="airline-1" src="https://github.com/user-attachments/assets/e12259ae-36a6-4c6a-9959-edcf771dcc7c" />
<img width="1444" height="807" alt="airline-2" src="https://github.com/user-attachments/assets/dcbe8dbf-8b3c-4caa-962a-ca3e89f487c1" />
<img width="1441" height="806" alt="airline-3" src="https://github.com/user-attachments/assets/611dca4b-a814-4ef5-b3cf-b93752645838" />



