# NYC Airbnb 2019 dashboard (Tableau)

A Tableau dashboard on New York City Airbnb listings from 2019. It shows where listings are, what they cost per room type, how the listing mix splits across the five boroughs, and which hosts and months stand out.

**Published workbook:** [Dashboard 1 on Tableau Public](https://public.tableau.com/app/profile/ahmed.rabie1039/viz/Book1_17313577625650/Dashboard1)

## What the project does

The dashboard answers:

- Where are the listings, and what does a night cost by neighbourhood and room type?
- How does the average price compare across the five neighbourhood groups?
- How are listings distributed across neighbourhood groups?
- How many hosts and how many neighbourhoods are in the data?
- Which hosts have the most reviews?
- How do listings split by month of last review across the boroughs?

The workbook has one dashboard and one story, both built from the same eight worksheets.

## Dataset

An extract of the New York City Airbnb open data for 2019, stored inside the workbook as a `.hyper` extract, so the dashboard opens without a live connection.

| Field | Contents |
| --- | --- |
| id, host_id, host_name | Listing, host identifier and host name |
| neighbourhood, neighbourhood_group | Neighbourhood and one of the five borough groups |
| latitude, longitude | Listing coordinates, used for the map |
| room_type | Entire home, private room or shared room |
| price | Nightly price |
| minimum_nights | Minimum stay required |
| number_of_reviews, reviews_per_month, last_review | Review activity and the date of the last review |
| availability_365 | Days available in the year |

## Worksheets

| Worksheet | Mark | What it shows |
| --- | --- | --- |
| AVG Price by neighbourhood and Room Type | Symbol map | Average price plotted on latitude and longitude, so expensive areas read as clusters |
| AVG Price by nieghbourhood group | Square | Average price by neighbourhood group and room type as a highlight table |
| AVG number of reviews by Year | Line | Average price against the year of last review |
| Number of neighbourhood by neighbourhood group | Pie | Share of neighbourhoods in each borough group |
| Total Booking by month and nieghbourhood group | Bar and line | Listing counts by month of last review, split by borough group |
| Top 10 | Bar | Top hosts ranked by number of reviews, with their neighbourhood |
| Tota number of host | KPI | Total hosts in the data |
| total number of nieghbourhood | KPI | Total neighbourhoods in the data |

`Dashboard 1` arranges the map, the highlight table, the two KPI numbers, the pie, the monthly bars, the top ten bars and the review trend on one page. `Story 1` uses the same dashboard as a starting point for a narrative sequence.

## Design choices

- The map is the anchor of the page: price is encoded on the map itself so location and price are read together, not in two separate charts.
- A highlight table covers the borough and room type grid, which is the fastest way to compare 15 combinations without a second map.
- Two plain KPI numbers sit next to the charts, so the reader gets the size of the dataset before the detail.
- The monthly view uses the last review date as the activity signal, which is the closest proxy for booking activity in this dataset.

## How to open it

- **View:** open the [Tableau Public link](https://public.tableau.com/app/profile/ahmed.rabie1039/viz/Book1_17313577625650/Dashboard1). It runs in the browser, no install needed.
- **Download the workbook:** the packaged workbook is available from Tableau Public at [public.tableau.com/workbooks/Book1_17313577625650.twb](https://public.tableau.com/workbooks/Book1_17313577625650.twb). Open it in Tableau Desktop or Tableau Public Desktop Edition, then go to `Dashboard 1`.
- **Rebuild or extend it:** the extract ships inside the workbook, so no source file is needed.

## Files

| File | Contents |
| --- | --- |
| `Tableau.txt` | The published dashboard link |
| `.twbx` | Available for download from the Tableau Public link above: the workbook plus its data extract |
