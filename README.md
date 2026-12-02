# Timeplus carsharing dashboard: a live fleet map, KPIs and trips

A Dashtera example built by referencing Timeplus Proton's own [carsharing demo](https://github.com/timeplus-io/proton/tree/develop/examples/carsharing): a fleet of 100 shared cars drives around New York and reports its position, speed and fuel about every ten seconds, while customers book cars and finish trips. The data comes from the official Timeplus carsharing generator.

https://github.com/user-attachments/assets/b3d25bb9-4578-4f33-bc7d-580fe2ffae9d

This repository runs Timeplus Proton, the generator and the Dashtera gateway on your own machine with Docker Compose. The gateway is already set up here: it connects your local Proton to [Dashtera](https://dashtera.com/), so you don't install anything else. Then build your own dashboard from it, like the one we built, shown above.

## Requirements

- A Dashtera account. You can use the free trial for this: [start at dashtera.com](https://dashtera.com/).
- Docker (Docker Desktop on Windows and macOS, Docker Engine on Linux).

## Get the data into Dashtera

1. **Clone this repository:**

   ```sh
   git clone https://github.com/dashtera/dashtera-example-timeplus-carsharing.git
   cd dashtera-example-timeplus-carsharing
   ```

2. **Create a gateway in Dashtera** as described in the [Dashtera documentation](https://docs.dashtera.com/). You only create it on the Dashtera side: the gateway software itself is already in this repository's `docker-compose.yml`, with the Proton connection configured. Put the new gateway's Gateway ID and Secret Key in `gateway/config/config.toml`; that links the two.
3. **Start everything:**

   ```sh
   docker compose up -d
   ```

   The generator creates the streams and starts sending data. The fleet grows as bookings accumulate, and all 100 cars are reporting after about half an hour. The gateway container connects to Dashtera with your ID and key, and a connection named **Carsharing fleet (Timeplus)** appears under your gateway.

Proton is also on `localhost:3218` if you want to try queries in its own client, for example `docker compose exec proton proton-client`.

To stop: `docker compose down`. To delete the data too: `docker compose down -v`.

## The data

The generator is Timeplus's `cardemo` image. It creates its own streams in Proton and keeps their data for 30 days. Nothing here is recorded: it is a simulation of a carsharing company in New York.

| Stream                          | What it is                                                                                                                                                                                                         |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `car_live_data`                 | One row per car report: `cid`, `longitude`, `latitude`, `speed_kmh`, `gas_percent`, `total_km`, `in_use`, `locked` and `time`. Cars drive at about 50 km/h, and their fuel level moves between 50 and 100 percent. |
| `bookings`                      | Booking events: `bid`, `uid`, `cid`, `action` (`add` or `service`), `booking_time` and `expire`                                                                                                                    |
| `trips`                         | Finished trips: `tid`, `bid`, `start_time`, `end_time`, start and end coordinates, `distance` in km, `amount` and `pay_type`                                                                                       |
| `dim_car_info`, `dim_user_info` | The 100 cars (`cid`, `license_plate_no`, `in_service`) and 100 users (`uid`, name, email and so on)                                                                                                                |

Every stream also has `_tp_time`, the event time.

Proton is pinned to 1.3.15 on purpose. The generator was built in July 2024 and calls SQL functions in the old camelCase spelling, such as `currentDatabase`, which Proton 3.x no longer has, so on current Proton it never creates the `bookings` stream and its writes fail. If Timeplus releases a newer generator, you can move to a newer Proton in `docker-compose.yml`.

## Starter queries

Create these as **Real-time monitoring** queries on the **Carsharing fleet (Timeplus)** connection, with the names in bold. The `SETTINGS seek_to` part makes Proton replay the recent past first and then keep following live, so a chart opens full.

**Car positions** (every car in every two-second message):

```sql
SELECT window_end AS time, cid, latest(longitude) AS lon, latest(latitude) AS lat, latest(speed_kmh) AS speed, to_float(latest(gas_percent)) AS gas FROM hop(car_live_data, 2s, 20s) GROUP BY window_end, cid SETTINGS seek_to = '-1m'
```

`hop(..., 2s, 20s)` emits one row per car that reported in the last 20 seconds, so every message is a full snapshot of the fleet. Use a Map Panel with a Scatter Point layer (`lat`, `lon`), turn on **Show only the latest real-time data** and set the panel's **Real-time update rate** to **Per Batch**, so the map redraws the whole fleet from each message without flicker. Zoom in on Midtown to see the cars move along the avenues.

**Events counter** (ticks several times a second):

```sql
SELECT max(_tp_time) AS time, count() AS events, count_distinct(cid) AS cars FROM car_live_data SETTINGS seek_to = 'earliest'
```

Use a Numeric Panel for `events` and one for `cars`. This is a running aggregate, so Proton emits a new row for every batch of events and the counter climbs continuously.

**Events per second** (one point per second):

```sql
SELECT window_start AS time, count() AS events_per_sec, round(avg(speed_kmh), 1) AS avg_speed FROM tumble(car_live_data, 1s) GROUP BY window_start SETTINGS seek_to = '-3m'
```

Use two Line Charts with `time` on X, one for `events_per_sec` and one for `avg_speed`. Set the X axis length to 120 seconds (maximum 300) and title the axes.

**Revenue counter** (running totals):

```sql
SELECT max(_tp_time) AS time, sum(to_float(amount)) AS revenue, count() AS trips FROM trips SETTINGS seek_to = 'earliest'
```

Use a Numeric Panel for `trips`, and another for `revenue` if you want a dollar total.

**Latest trips:**

```sql
SELECT end_time AS time, tid, round(distance, 2) AS km, to_float(amount) AS amount, pay_type FROM trips SETTINGS seek_to = '-15m'
```

Use a Table Panel with `time`, `tid`, `km` and `amount` as its columns.

`gas_percent` and `amount` are decimals in Proton, so the queries cast them with `to_float`.

## How we built ours

One tab with seven panels, from five real-time datasets on one connection (the queries are above):

| Panel                               | Dashtera feature                                                                                                                 | Dataset           |
| ----------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- | ----------------- |
| Live fleet, updated every 2 seconds | Map Panel with a Scatter Point layer on satellite imagery, showing only the latest real-time data with the Per Batch update rate | Car positions     |
| Cars reporting                      | Numeric Panel with the unit "cars"                                                                                               | Events counter    |
| Car reports received                | Numeric Panel that ticks several times a second                                                                                  | Events counter    |
| Trips completed                     | Numeric Panel, a running count                                                                                                   | Revenue counter   |
| Events per second                   | Line Chart with titled axes and a two-minute view                                                                                | Events per second |
| Fleet average speed, per second     | Line Chart with titled axes and a two-minute view                                                                                | Events per second |
| Latest trips                        | Table Panel                                                                                                                      | Latest trips      |

**The Proton side is plain SQL.** `hop` slides a 20-second window forward every two seconds, `latest()` keeps each car's newest position in it, and `SETTINGS seek_to` replays recent history and then follows live. Dashtera reads the result with the Timeplus connector, so every panel updates as rows arrive.

## Ideas for your own version

- **Bookings per minute**, as a line chart with one series per action:

  ```sql
  SELECT window_start AS time, action, count() AS bookings FROM tumble(bookings, 1m) GROUP BY window_start, action SETTINGS seek_to = '-30m'
  ```

- **Kilometres driven per car**, as a bar chart from a historical query (set the query type to Historical):

  ```sql
  SELECT cid, max(total_km) AS km FROM table(car_live_data) GROUP BY cid ORDER BY km DESC LIMIT 20
  ```

- **Speed of every car over time**, as a heatmap: a matrix query (tick "Convert Data to Matrix Format") that pivots each car into its own column with `max_if` and a Heatmap Scrolling Grid.
- **The official sample queries** are in the [carsharing README](https://github.com/timeplus-io/proton/tree/develop/examples/carsharing), together with the data model and the use cases the demo is built around.

## Troubleshooting

- See what the containers are doing: `docker compose logs proton`, `docker compose logs carsharing_datagen` and `docker compose logs gateway`.
- For gateway problems, see the troubleshooting section of the [Dashtera documentation](https://docs.dashtera.com/).
- The map or a chart is empty right after the first start: the fleet needs a minute to start reporting, and a few minutes to fill in.
- Writes fail with "Disk default utilization ... exceeds the max_disk_util 0.9": Proton refuses to write when the disk it uses is more than 90 percent full. Free some disk space and restart with `docker compose restart`.
- Check that data arrives:

  ```sh
  docker compose exec proton proton-client --query "SELECT count() FROM table(car_live_data)"
  ```

- To start over with an empty database: `docker compose down -v`, then `docker compose up -d`.

## Licence

The files in this repository are released under the MIT licence, see [LICENSE](LICENSE). The data is generated at runtime by Timeplus's `cardemo` image, which is not part of this repository, and Timeplus Proton is released under the Apache 2.0 licence. This example is not made or endorsed by Timeplus.
