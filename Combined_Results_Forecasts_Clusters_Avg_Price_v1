-- Combine Clustering and Forecasting results
CREATE OR REPLACE TABLE DEV_MT_BIG_BETS_DB.POC.PURCH_TRENDS_COMBINED_MODEL_RESULTS_v1
AS
with Model_Forecasts as
(
    select 
        customer_account_id,
        customer_account_name,
        material_number,
        material_description,
        customer_chain_name,
        sarima_mape,
        sarima_rmse,
        hw_mape,
        hw_rmse,
        best_model,
        sarima_forecast,
        hw_forecast
    from 
        DEV_MT_BIG_BETS_DB.POC.CUST_PURCH_TRENDS_MODEL_OUTPUT_AGG_ALL 
    where 
        forecast_begin_month = '2025-12-01' and forecast_end_month = '2026-02-01'
)

select 
    Model_Forecasts.customer_account_id,
    Model_Forecasts.customer_account_name,
    Model_Forecasts.material_number,
    Model_Forecasts.material_description,
    Model_Forecasts.customer_chain_name,
    Model_Forecasts.sarima_mape,
    Model_Forecasts.sarima_rmse,
    Model_Forecasts.hw_mape,
    Model_Forecasts.hw_rmse,
    Model_Forecasts.best_model,
    Model_Forecasts.sarima_forecast,
    Model_Forecasts.hw_forecast,
    (avg_sales_price.total_sales/avg_sales_price.total_sold) as avg_price,
    clusters_v1.*,
from
    Model_Forecasts
join
    DEV_MT_BIG_BETS_DB.POC.PURCH_TRENDS_EDA_2025_SKU_AVG_SALES_PRICE_v1 avg_sales_price
on
    Model_Forecasts.material_number = avg_sales_price.material_number
join
    DEV_MT_BIG_BETS_DB.POC.PURCH_TRENDS_CLUSTERING_RESULTS_v1 clusters_v1
on
    Model_Forecasts.customer_account_id = clusters_v1.cust_acct_id;


select * from  DEV_MT_BIG_BETS_DB.POC.PURCH_TRENDS_COMBINED_MODEL_RESULTS_v2

--t2 - actual growth rates
CREATE OR REPLACE TABLE DEV_MT_BIG_BETS_DB.POC.PURCH_TRENDS_COMBINED_MODEL_RESULTS_v2
AS
with sales_last_6_months as 
(
    select 
        customer_account_id,
        customer_account_name,
        material_number,
        material_description,
        customer_chain_id,
        customer_chain_name,
        invc_dt_year,
        invc_dt_week,
        total_sls_qty,
        total_sls_amt,
        total_order_qty,
        case when invc_dt_week >= '2025-05-21' and invc_dt_week <= '2025-08-21' then total_sls_amt else 0 end as first_3m_window,
        case when invc_dt_week > '2025-08-21' and invc_dt_week <= '2025-11-21' then total_sls_amt else 0 end as second_3m_window        
    from 
        DEV_MT_BIG_BETS_DB.POC.CUST_PURCH_TRENDS_D1_ALL
    where
        invc_dt_week >= '2025-05-21' and
        invc_dt_week <= '2025-11-21'
)

select 
    customer_account_id,
    customer_account_name,
    material_number,
    material_description,
    customer_chain_id,
    customer_chain_name,
    sum(sales_last_6_months.first_3m_window) as total_sales_first_cycle,
    sum(sales_last_6_months.second_3m_window) as total_sales_second_cycle,
    case when sum(sales_last_6_months.first_3m_window) = 0 then 0 
         else (sum(sales_last_6_months.second_3m_window) - sum(sales_last_6_months.first_3m_window))/sum(sales_last_6_months.first_3m_window) end as                              actual_cust_growth_rate
from
    sales_last_6_months
group by
    all;

select * from DEV_MT_BIG_BETS_DB.POC.PURCH_TRENDS_COMBINED_MODEL_RESULTS_v1 limit 100

select * from DEV_MT_BIG_BETS_DB.POC.PURCH_TRENDS_COMBINED_MODEL_RESULTS_v2 limit 100

select * from DEV_MT_BIG_BETS_DB.POC.PURCH_TRENDS_COMBINED_MODEL_RESULTS_v3 limit 100

----t3 - forecasted growth rates
CREATE OR REPLACE TABLE DEV_MT_BIG_BETS_DB.POC.PURCH_TRENDS_COMBINED_MODEL_RESULTS_v3
AS
select 
    t1.*,
    t2.total_sales_first_cycle,
    t2.total_sales_second_cycle,
    t2.actual_cust_growth_rate,
    case when total_sales_second_cycle = 0 then 0 
         else (sarima_forecast - total_sales_second_cycle)/total_sales_second_cycle end as forecast_cust_growth_rate_sarima,  
    case when total_sales_second_cycle = 0 then 0 
         else (hw_forecast - total_sales_second_cycle)/total_sales_second_cycle end as forecast_cust_growth_rate_hw 
from
    DEV_MT_BIG_BETS_DB.POC.PURCH_TRENDS_COMBINED_MODEL_RESULTS_v1 t1
join
    DEV_MT_BIG_BETS_DB.POC.PURCH_TRENDS_COMBINED_MODEL_RESULTS_v2 t2
on
    t1.customer_account_id = t2.customer_account_id
    and t1.material_number = t2.material_number;
 
