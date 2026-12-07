# Frozen pipe risk in 269 US cities

How often each US city of 100,000 people or more gets cold enough to freeze and burst pipes, when its hard-freeze season usually starts and ends, and how old its homes are. One row per city: [`frozen-pipe-risk-us-cities.csv`](frozen-pipe-risk-us-cities.csv).

Pipes in uninsulated spaces (attics, crawl spaces, outside walls) are most at risk when the temperature drops below 20°F (State Farm). This table puts each city's hard-freeze nights, its freeze season and its housing age side by side.

| Column | What it is | Source |
| --- | --- | --- |
| `freeze_rank` | Rank by nights a year below 20°F, coldest first | Computed |
| `city`, `state`, `population` | City (Census place) and its population | Census Bureau, Vintage 2024 estimates |
| `nights_below_32f`, `nights_below_20f`, `nights_below_10f`, `nights_below_0f` | Average nights a year whose low falls below that temperature | NOAA NCEI U.S. Climate Normals 1991-2020 |
| `avg_winter_low_f` | Average December to February low | NOAA NCEI U.S. Climate Normals 1991-2020 |
| `median_first_night_20f`, `median_last_night_20f` | Median dates (MM-DD) of the first fall night and last spring night at or below 20°F; empty where fewer than half of years have one | NOAA NCEI U.S. Climate Normals 1991-2020 (50% probability freeze dates) |
| `median_first_frost_32f`, `median_last_frost_32f` | The same at 32°F | NOAA NCEI U.S. Climate Normals 1991-2020 |
| `noaa_station_id`, `noaa_station_name`, `station_distance_km` | The nearest station with normals (a first-order airport station within 40 km where one exists; never a Climate Reference Network station, which NOAA sites away from towns) and its distance from the city | NOAA NCEI |
| `median_year_built`, `share_homes_built_before_1970`, `share_owner_occupied` | Housing facts for the city | Census Bureau, American Community Survey 2020-2024 5-year estimates |
| `facts_read_on` | The day the figures were read from their sources | |
| `page` | The city's page, with its water damage costs, its freeze season month by month and what to do first | |

The same table, ranked and linked to each city: https://waterdamagerepair.now/frozen-pipes

What the table shows (first hard-freeze dates, the longest seasons, where the oldest homes meet the most hard freezes): https://waterdamagerepair.now/blog/hard-freeze-dates-us-cities

How the cities were chosen and every source: https://waterdamagerepair.now/methodology


The newer, larger table (2,142 US cities and towns, every place of 25,000 people or more and each other county's largest town, with FEMA flood claims by state) is at https://github.com/founden-bot/us-water-damage-freeze-data.

## License

CC BY 4.0. Reuse it freely, with credit to WaterDamageRepair.Now and a link to https://waterdamagerepair.now/frozen-pipes.

## Who publishes it

WaterDamageRepair.Now is a cost guide for emergency home restoration in US cities: what water, fire, sewage and mold damage costs to fix, what homeowners insurance usually covers, and what to do in the first hour. It is not a contractor; restoration companies and the services that connect callers to them pay it for calls from its pages.

The file is rebuilt when the sources publish new figures (a new ACS year, new climate normals). The live page always has the newest copy.
