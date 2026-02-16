# data-engineering-zoomcamp-module-4-Public
Data Engineering Zoomcamp Module 4

#Question 1
bash
dbt run --select int_trips_unioned

#--Answer: stg_green_tripdata, stg_yellow_tripdata, and int_trips_unioned;

#Question 2
bash
dbt test --select fct_trips

#--Answer: dbt will fail the test, returning a non-zero exit code

#Question 3
sql
SELECT COUNT(*)
FROM {{ ref('fct_monthly_zone_revenue') }};

#--Answer: 14,120

#Question 4
sql
SELECT 
    pickup_zone,
    SUM(revenue_monthly_total_amount) AS total_revenue
FROM {{ ref('fct_monthly_zone_revenue') }}
WHERE service_type = 'Green'
  AND revenue_year = 2020
GROUP BY pickup_zone
ORDER BY total_revenue DESC
LIMIT 1;

#--Answer: East Harlem South

#Question 5
sql
SELECT 
    SUM(total_monthly_trips) AS total_trips
FROM {{ ref('fct_monthly_zone_revenue') }}
WHERE service_type = 'Green'
  AND revenue_year = 2019
  AND revenue_month = 10;

#--Answer: 421,509

#Question 6

#Load the FHV trip data for 2019 into your data warehouse
sql
CREATE OR REPLACE EXTERNAL TABLE `project.dataset.fhv_tripdata_2019`
OPTIONS (
  format = 'PARQUET',
  uris = ['gs://bucket/fhv_tripdata_2019-*.parquet']
);

#Create a staging model stg_fhv_tripdata
sql
WITH source AS (

    SELECT *
    FROM {{ source('raw', 'fhv_tripdata') }}

),

renamed AS (

    SELECT
        dispatching_base_num,
        pickup_datetime,
        dropoff_datetime,
        PUlocationID AS pickup_location_id,
        DOlocationID AS dropoff_location_id,
        SR_Flag AS sr_flag

    FROM source
    WHERE dispatching_base_num IS NOT NULL

)

SELECT *
FROM renamed

#Count records
sql
SELECT COUNT(*)
FROM {{ ref('stg_fhv_tripdata') }};

#--Answer: 43,244,693
