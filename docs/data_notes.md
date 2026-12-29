# Data notes: yellow taxi trips, September 2026

- **Source file:** `yellow_tripdata_2026-09.parquet` from the NYC Taxi and Limousine Commission (TLC)
- **Column meanings:** checked against the [TLC data dictionary](https://www.nyc.gov/assets/tlc/downloads/pdf/data_dictionary_trip_records_yellow.pdf) dated 5 November 2026

One row = one taxi trip record. The file contains 3,876,044 rows and 21 columns.

A record is not always a separate trip: some trips have two records (see findings 2 and 5).

## Columns

| Column                | What it represents |
| --------------------- | ------------------ |
| VendorID              | The company whose system provided the record: 1 Creative Mobile Technologies, 2 Curb Mobility, 6 Myle Technologies, 7 Helix. |
| tpep_pickup_datetime  | Date and time when the meter was started. |
| tpep_dropoff_datetime | Date and time when the meter was stopped. |
| passenger_count       | Number of passengers reported for the trip. |
| trip_distance         | Trip distance in miles, reported by the taximeter. |
| RatecodeID            | Rate used at the end of the trip: 1 standard, 2 JFK, 3 Newark, 4 Nassau or Westchester, 5 negotiated, 6 group ride, 99 unknown. |
| store_and_fwd_flag    | Whether the record was stored in the vehicle before being sent, because there was no connection. Y means stored and forwarded; N means sent normally. |
| PULocationID          | TLC taxi-zone ID where the trip started. |
| DOLocationID          | TLC taxi-zone ID where the trip ended. |
| payment_type          | How the passenger paid: 0 Flex Fare trip, 1 card, 2 cash, 3 no charge, 4 dispute, 5 unknown, 6 voided. |
| fare_amount           | Base fare before extras, tips, and taxes. |
| extra                 | Other extras and surcharges. |
| mta_tax               | Tax collected for the Metropolitan Transportation Authority. |
| tip_amount            | Card tips only. Cash tips are not included. |
| tolls_amount          | Tolls paid during the trip. |
| improvement_surcharge | Fixed surcharge added at the start of a trip. |
| total_amount          | Total charged to the passenger. Cash tips are not included. |
| congestion_surcharge  | New York State congestion surcharge. |
| Airport_fee           | Fee for pickups at LaGuardia and JFK airports only. |
| cbd_congestion_fee    | Charge for the MTA Congestion Relief Zone, since 5 January 2025. |
| request_source        | Where an app or phone request came from: `HVxxxx` high-volume company, `EHxxxx` e-hail company, `A` the company's own app, `CC` call center. |

## Main findings

### 1. Missing values come from one group of trips

**Finding:** 1,190,413 rows (30.71%) lack passenger count, rate code, store-and-forward flag, congestion surcharge and airport fee. These are exactly the rows with `payment_type = 0` (Flex Fare trips). `request_source` is missing in 2,685,952 rows (69.30%): all the other payment types, plus 321 Flex Fare rows.

- **Impact:** The gaps are not random. Deleting these rows would remove almost a third of the records and nearly all app-requested trips.
- **Solution:** Keep the rows and leave the values empty. Exclude them only from analyses that need those fields.

### 2. Invalid distances and negative fares

**Finding:** 147,158 rows have zero distance (3.80%) and 14,190 rows have a negative fare (0.37%). The maximum distance is 232,644.8 miles, and 125 rows are over 100 miles.

12,500 of the negative fares have a matching positive fare with the same vendor, times and zones, so they look like reversals.

- **Impact:** Extreme distances raise the average from 3.53 miles (trips up to 100 miles) to 4.97. If only the negative row of a reversal is rejected, the cancelled fare still counts as revenue.
- **Solution:** Flag invalid distances and exclude them from distance reports. Treat a reversal as a pair: exclude both rows. Reject negative fares that have no match.

### 3. Invalid trip times

**Finding:** 48,202 rows have a dropoff equal to the pickup (1.24%); none have a dropoff before the pickup. 47,893 of them are from vendor 7 (Helix), and that is every Helix row. Another 22 rows have a pickup outside September 2026.

- **Impact:** Trip duration is wrong for these rows. It looks like a problem in one vendor's system, because 98.6% of the Helix rows have a normal, non-zero distance. Rejecting them would lose about $1.29 million in recorded charges.
- **Solution:** Keep the zero-length trips for demand and revenue, but flag them and leave their duration empty. Reject the 22 rows outside the month and keep an audit copy.

### 4. Tips are only reliable for card trips

**Finding:** 91.06% of card trips have a recorded tip, but only 0.01% of cash trips do. Cash tips are not recorded in the file.

- **Impact:** A cash tip of 0 means "not recorded", not "no tip". The average tip percentage is 25.4% for card trips, but falls to 22.3% if cash trips are included.
- **Solution:** Calculate tip percentage from card trips only (`payment_type = 1`) with a fare above zero.

### 5. No trip ID, and some trips are recorded twice

**Finding:** The file has no trip ID. No rows are fully identical, but 250,188 rows (6.45%) share the same vendor, pickup time, dropoff time and zones with one other row. They form 125,094 pairs:

| Type of pair | Pairs |
| --- | --- |
| One Flex Fare record and one normal record | 112,069 |
| One negative fare and its other record | 12,504 |
| Other | 521 |

In the Flex Fare pairs, distance and fare are almost always the same. All but one are from vendor 1, and every vendor 1 Flex Fare row has such a pair.

- **Impact:** These look like the same trip recorded twice. Counting both would add about 112,000 extra trips and roughly $2.8 million (2.3%) to the total amount. A simple duplicate check does not find them.
- **Solution:** Build a key from vendor, pickup time, dropoff time and both zones, and keep one record per trip. The rule for which record to keep will be decided in the dbt models.

## Smaller issues

| Issue | Rows | Solution |
| --- | --- | --- |
| Adding up the charge columns does not give `total_amount` | 1,684,785 (43.47%) | Use `total_amount` for revenue and never rebuild it. For vendor 1, `extra` seems to include other surcharges already, so adding everything counts them twice. |
| Rate code 99 (unknown) | 96,707 (2.50%) | Keep and label as unknown. |
| Pickup or dropoff zone is 264 or 265 | 25,940 (0.67%) | Check their meaning in the TLC zone file. |
| Zero passengers | 10,537 (0.27%) | Keep the trip and treat the count as unknown. |
| Trip longer than 3 hours | 852 (0.02%) | Flag and exclude from duration reports. |
| Average speed above 100 mph | 947 (0.02%) | Flag, because the distance or time must be wrong. |
