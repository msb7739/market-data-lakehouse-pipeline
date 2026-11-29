Market Data Lakehouse & Forecasting Pipeline

Overview

An end-to-end analytical data engineering and time-series forecasting pipeline built around an open-source lakehouse stack. The workflow ingests historical market records from Yahoo Finance, organizes transformations across a medallion architecture (bronze, silver, and gold stages), exposes metrics for interactive querying and visualization, and applies an ARIMA model for short-horizon stock price forecasting.

Architecture & Core Components
Orchestration (Dagster): Coordinates end-to-end execution across ingestion, transformation, warehouse loading, and forecasting tasks.

Storage & Table Format (MinIO, Apache Iceberg, PostgreSQL): Stores raw landing files in S3-compatible object storage (MinIO), manages staged analytical tables in Apache Iceberg, and serves curated gold tables in PostgreSQL.

Compute & Federated Querying (Apache Spark, Trino): Executes distributed transformations in Spark and supports cross-engine SQL queries across Iceberg and relational schemas via Trino.

Analytical Modeling (dbt, Cube, Metabase): Implements modular SQL transformations (bronze $\rightarrow$ silver $\rightarrow$ gold) and defines semantic metrics for visual exploration.

Time-Series Forecasting (Jupyter, Python, Spark): Trains an ARIMA forecasting workflow on historical equity closing prices (AAPL) to evaluate next-period price projections.

Pipeline Workflow
Ingestion: Fetches selected ticker histories from the Yahoo Finance API and writes raw files to local object storage (fetch_market_data.py).

Medallion Transformations:
Bronze (stg_raw_market_ticks.sql): Loads raw market records into structured Iceberg staging tables.
Silver (int_relative_price_metrics.sql): Computes normalized and relative price metrics across symbols and time windows.
Gold (fct_market_summary.sql): Produces curated daily and monthly summary tables ready for BI and semantic querying.
Forecasting (market_forecasting.ipynb): Runs exploratory time-series diagnostics and fits an ARIMA model to historical closing prices.


Repository Contents

README.md — Architecture summary, workflow steps, and file guide

compose_stack.yml — Containerized service configuration for the local data stack

fetch_market_data.py — Dagster asset/operation for retrieving Yahoo Finance market data

run_transformations.py — Dagster task orchestrating dbt transformations across medallion layers

warehouse_io.py — Database and warehouse connection utilities

generate_forecasts.py — Pipeline step for running price prediction jobs

stg_raw_market_ticks.sql — Bronze-layer ingestion model

int_relative_price_metrics.sql — Silver-layer relative price transformation model

fct_market_summary.sql — Gold-layer analytical summary model

market_forecasting.ipynb — Jupyter notebook implementing ARIMA time-series forecasting




