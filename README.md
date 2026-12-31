# Earthquake analysis

Loads the USGS earthquake feed into a Databricks lakehouse and builds two reporting tables from it: activity by hour and reporting network, and event density by location.

![Architecture](earthquake_analysis_architecture.png)

I built the pipeline twice on the same source, to compare the two styles:

| | Notebooks | Declarative pipeline |
|---|---|---|
| Code | `src/bronze`, `src/silver`, `src/gold` | `src/SDP_Earthquake_analysis/sdp_src` |
| Reading new files | Structured Streaming with a checkpoint, run as `availableNow` | Auto Loader |
| Keeping the latest version of an event | Window function, then a Delta `MERGE` | `create_auto_cdc_flow`, SCD type 1, ordered by `updated` |
| Gold tables | Merged on a hash key | Defined as `@dp.table` |

USGS revises events after publishing them, so the same earthquake arrives more than once with different values. Both versions keep the row with the latest `updated` time.

## Data flow

1. `src/ingestion/Raw_ingestion.ipynb` calls the USGS GeoJSON feed and saves each response as a file in a Unity Catalog volume.
2. **Bronze** keeps the events in Delta.
3. **Silver** has one row per event, with timestamps and types cleaned up.
4. **Gold** has the two reporting tables, which feed the dashboard in `src/dashboard`.

## Running it

You need a Databricks workspace with Unity Catalog.

1. Run `src/catalog_setup.ipynb` to create the catalog, schemas, volume and HTTP connection.
2. Run `src/ingestion/Raw_ingestion.ipynb` with the `api_source` parameter set to `/summary/all_day.geojson`.
3. Run the bronze, silver and gold notebooks in order, or create a pipeline from `sdp_src`.

## Known gaps

- An event's key is a hash of its ID and time. If USGS revises the time, that event gets a new row instead of updating the old one. Keying on ID alone would fix it.
- There are no automated tests.
