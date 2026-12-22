# Restaurant Waitlist & Booking Analytics Dashboard

> An interactive **Power BI** dashboard that turns a raw restaurant waitlist export into clear booking, guest and waiting-time KPIs across 4 branches.

![Power BI dashboard](images/dashboard_overview.png)

---

## Business problem
A restaurant group with four branches uses a queue-management app (guests join the waitlist via WhatsApp or web). Management wanted a simple view of **how many bookings and guests each branch handles, which channel guests use, how demand moves day to day, and how long guests wait.**

## Dataset
| | |
|---|---|
| Source | Raw Excel export from the waitlist app (1 data sheet, 26 columns + 1 KPI-brief sheet) |
| Raw data type | Tabular `.xlsx`; mixed types (text timestamps, dates, times, numbers, blanks) |
| Records | 5,434 bookings |
| Period | 19 Jul 2025 – 25 Aug 2025 (37 days) |
| Branches | Haribhavanam Sitra, SKP, Avinashi, Goldwins |
| Status values | completed, No Show, Walk In, cancelled |
| Booking sources | whatsapp, web_without_number, web_with_number |

Published file: [`data/restaurant_waitlist_raw_data.csv`](data/restaurant_waitlist_raw_data.csv) (customer names removed).
Column meanings and known quality issues: [`data/data_dictionary.md`](data/data_dictionary.md).

## KPIs delivered
| KPI | Visual | Value |
|---|---|---|
| Number of bookings | Card | 5,434 |
| Total number of people | Card | 18,525 (shown as 19K) |
| Average waiting time | Card | 00:06:36 (6 min 36 s) |
| Bookings by day (day of month) | Line chart | Peak ≈ 430 bookings in a day |
| Bookings by source | Pie chart | WhatsApp 65% · Web (no number) 34% · Web (with number) 1% |
| Bookings by restaurant | Column chart | Sitra 3,353 · SKP 1,366 · Avinashi 422 · Goldwins 293 |

Slicers: **Restaurant name**, **Booking source**, **Status**.

## Process
1. **Understand the brief** – review the KPI requirements shipped with the data.
2. **Load** the raw Excel file into Power BI.
3. **Clean in Power Query** – set correct data types for dates, times and timestamps; handle blank values in completed/assigned fields; remove unused or duplicate columns; standardise status and source values.
4. **Model** – one table with a calculated average waiting time.
5. **Visualise** – cards, line, pie and column charts, plus slicers, over 4 report pages.
6. **Validate** – recompute the KPIs from the CSV with [`scripts/validate_kpis.py`](scripts/validate_kpis.py) and compare with the dashboard.

## Dashboard pages
| Page | Content |
|---|---|
| 1 – Overview | KPI cards, slicers, bookings by day / source / restaurant (screenshot above) |
| 2 – Bookings by day | Line chart |
| 3 – Bookings by source | Pie chart |
| 4 – Bookings by restaurant | Column chart |

## Tools
Power BI Desktop · Power Query · Microsoft Excel · Python (pandas, validation only)

## Repository structure
```
├── README.md
├── data/
│   ├── restaurant_waitlist_raw_data.csv
│   └── data_dictionary.md
├── scripts/validate_kpis.py
├── requirements.txt
├── images/dashboard_overview.png
└── powerbi/               # Restaurant_Waitlist_Dashboard.pbix
```

## How to run
- **Dashboard:** open `powerbi/Restaurant_Waitlist_Dashboard.pbix` in Power BI Desktop. If asked, point the source to `data/restaurant_waitlist_raw_data.csv`.
- **Check the numbers:** `pip install -r requirements.txt` then `python scripts/validate_kpis.py`.

## Author
**Deepak Kumar** · [LinkedIn](https://www.linkedin.com/in/ideepakxkr/)
