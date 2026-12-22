# Data dictionary – `restaurant_waitlist_raw_data.csv`

Raw export of a restaurant waitlist / queue-management system (5,434 rows, 4 branches,
19 Jul 2025 – 25 Aug 2025). Customer names were removed before publishing. Times are local (IST).

| Column | Description |
|---|---|
| `id` | Unique row id |
| `user_id` | Restaurant/account id in the system (not a person) |
| `Restaurant Name` | Branch: Sitra, SKP, Avinashi, Goldwins |
| `number_of_people` | Party size |
| `status` | `completed`, `No Show`, `Walk In`, `cancelled` |
| `requested_at` | Raw booking timestamp (UTC text, wrapped in quotes) |
| `Registered Date` / `Registered Time` / `Registered Timestamp` | Booking time split into date, time, and full local timestamp |
| `table_number` | Assigned table (mixed type: number, text like `26/27`, or blank) |
| `completed_at`, `Completed Date/Time`, `completed_timestamp` | When the visit was completed (blank for no-show / cancelled) |
| `assigned_at`, `Assigned Date/Time`, `assigned_at.1` | When a table was assigned (raw UTC text and local timestamp) |
| `source` | Booking channel: `whatsapp`, `web_without_number`, `web_with_number` |
| `booking_id` | Booking number **per restaurant – not unique across the file** |
| `guest_type` | `both`, `only_men`, `only_women` (blank for many rows) |
| `table_sharing_preference`, `share_table` | Table-sharing choices (`yes`/`no`) |
| `Waiting Time` | Time from registration to table assignment (hh:mm:ss) |
| `Seating Time` | Time from assignment to seating/completion (hh:mm:ss) |

## Known quality issues (handled in Power Query)
- Timestamp columns stored as quoted UTC text; local date/time/timestamp columns derived separately.
- Two columns both named `assigned_at`.
- `table_number` has mixed data types.
- Blank values in completed/assigned columns (no-shows, cancellations, walk-ins), `guest_type` and sharing preference.
- `booking_id` repeats across restaurants – use a row **count**, not a sum, for "number of bookings".
