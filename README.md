### U.S. weather history visualization

The raw data and code behind the story [What 12 Months Of Record-Setting Temperatures Looks Like Across The U.S.](http://fivethirtyeight.com/features/what-12-months-of-record-setting-temperatures-looks-like-across-the-u-s/)

#### Code

# 🌦️ U.S. Weather History – Analysis & Visualization

## 📌 Objective
Collect, clean and visualize one year of daily weather data (July 2014 – June 2015) for major U.S. cities to compare actual temperatures against historical averages and records.

## 📂 Dataset
Daily weather records for 11 U.S. weather stations, one CSV file per station:

| File | City |
|------|------|
| KCLT | Charlotte, NC |
| KCQT | Los Angeles, CA |
| KHOU | Houston, TX |
| KIND | Indianapolis, IN |
| KJAX | Jacksonville, FL |
| KMDW | Chicago, IL |
| KNYC | New York, NY |
| KPHL | Philadelphia, PA |
| KPHX | Phoenix, AZ |
| KSAF | Santa Fe, NM |
| KSEA | Seattle, WA |

**Columns include:** date, actual min/mean/max temperature, average min/max temperature, record min/max temperature (and the year it was set), actual/average/record precipitation.

## 🛠 Tools Used
Python • Pandas • Matplotlib • BeautifulSoup • Requests

## ⚙️ Project Workflow
1. **`wunderground_scraper.py`** – scrapes daily weather history pages from Weather Underground
2. **`wunderground_parser.py`** – parses the raw HTML into clean, structured CSV files
3. **`visualize_weather.py`** – creates a yearly temperature chart for each city showing record highs/lows, normal range and actual daily temperatures

## 📊 Key Insights
- Visualizes how each day's temperature compared to the **historical normal and record range**
- Highlights days when cities **broke temperature records**
- Shows strong regional differences, e.g. Phoenix's extreme summer highs compared with Seattle's mild climate

## 🙏 Credits
Original data and code from FiveThirtyEight's story *"What 12 Months of Record-Setting Temperatures Looks Like Across the U.S."* I used it to practice web scraping, data parsing and visualization.

## 🚀 Next Steps
- Add a Jupyter notebook with EDA across all cities
- Build a regression model to predict daily temperature from historical patterns

Code file | Description
---|---------
`wunderground_scraper.py` | Downloades weather data web pages from Weather Underground
`wunderground_parser.py` | Parses the weather data from Weather Underground into a flat CSV file
`visualize_weather.py` | Creates the visualization of the weather data

#### Data

Column | Description
---|---------
`date` | The date of the weather record, formatted YYYY-M-D
`actual_mean_temp` | The measured average temperature for that day
`actual_min_temp` | The measured minimum temperature for that day
`actual_max_temp` | The measured maximum temperature for that day
`average_min_temp` | The average minimum temperature on that day since 1880
`average_max_temp` | The average maximum temperature on that day since 1880
`record_min_temp` | The lowest ever temperature on that day since 1880
`record_max_temp` | The highest ever temperature on that day since 1880
`record_min_temp_year` | The year that the lowest ever temperature occurred
`record_max_temp_year` | The year that the highest ever temperature occurred
`actual_precipitation` | The measured amount of rain or snow for that day
`average_precipitation` | The average amount of rain or snow on that day since 1880
`record_precipitation` | The highest amount of rain or snow on that day since 1880

Source: [Weather Underground](http://wunderground.com)
