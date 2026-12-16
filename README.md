# Awesome-Data-Staging-Ingestion

## Top Data Staging & Ingestion Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Continuous Micro-Batch & Streaming Ingestion, ELT Landing Zones, Change Data Capture (CDC), Schema Evolution & High-Throughput Data Loading*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Data Staging & Ingestion**. These tools extract, buffer, stage, and load raw structured and semi-structured data from operational databases, SaaS APIs, event streams, and cloud object storage buckets into bronze/staging layers of data warehouses and lakehouses—handling automatic schema inference, incremental watermarks, and exactly-once delivery.



**Examples** include Oracle Data Integrator / Autonomous Data Warehouse Staging Area, Fivetran, Airbyte Cloud, Stitch (Qlik), Snowflake Snowpipe & Snowpipe Streaming, Matillion, AWS Glue, Hevo Data, Estuary Flow, and RudderStack (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for open-source ELT & ingestion frameworks (`Airbyte`, `dlt`, `Meltano`, `Apache SeaTunnel`, `CloudQuery`), real-time Change Data Capture & streaming ingestion (`Debezium`, `PeerDB`, `Apache Kafka`, `Redpanda`, `Apache Flink`), dataflow & micro-batch staging pipelines (`Apache NiFi`, `Redpanda Connect`, `Vector`, `Apache Hop`), and open staging table & object storage layers (`Apache Iceberg`, `Delta Lake`, `Apache Hudi`, `MinIO`) — ideal for data engineers and platform architects building sovereign ingestion stacks.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Product | Description | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[AWS Glue](https://amazon.com)** | Serverless data integration and ETL service uniting automated schema crawlers, Apache Spark/Ray ingestion jobs, streaming ETL, and AWS Glue Data Catalog staging. | $0.44 per DPU-hour (standard Spark ETL/crawlers; 1-min min for jobs, 10-min min for crawlers) | Free forever Data Catalog: 1M objects stored & 1M requests/month (DPU compute not included in free tier) | ~$2.3T+ Market Cap (Amazon); ~$100B+ AWS Annual Revenue |
| **[Oracle Cloud Infrastructure (OCI) Data Integration & GoldenGate](https://oracle.com)** | Enterprise data ingestion, real-time CDC replication, and staging pipeline suite loading operational databases and object storage into Oracle Autonomous Data Warehouse. | Pay-as-you-go OCPU hourly consumption (OCI Data Integration & OCI GoldenGate) | 30-day free trial with $300 in cloud credits; GoldenGate Free available forever for databases <= 20 GB | ~$450B+ Market Cap; ~$53B+ Annual Revenue |
| **[Snowflake Snowpipe & Snowpipe Streaming](https://snowflake.com)** | Serverless, continuous data ingestion service automatically loading micro-batches from cloud object stages (S3/GCS/ADLS) and streaming rows directly into Snowflake tables via low-latency APIs. | $2.00 per credit (Standard Edition; $3.00 Enterprise, $4.00 Business Critical) | 30-day free trial with $400 in free credits (no credit card required) | ~$55B+ Market Cap; ~$3.4B+ Annual Revenue |
| **[Fivetran](https://fivetran.com)** | Managed ELT data ingestion leader offering 500+ automated, zero-maintenance connectors syncing SaaS apps, ERPs, and databases into cloud warehouse staging schemas. | Standard Plan starts at ~$500 per 1M MAR ($5/month minimum per active connection) | Free forever up to 500,000 MAR/month, 3,500 Activations MAR, & 5,000 MMR; plus 14-day free trial | ~$5.6B–$5.87B Valuation (~$300M+ standalone ARR; ~$600M+ combined post-merger) |
| **[Stitch (by Qlik)](https://stitchdata.com)** | Developer-friendly cloud ETL ingestion service built on the open-source Singer specification for rapidly replicating SaaS and database sources into analytical staging schemas. | Standard Plan starts at $100/month for 5M rows/month (1 destination, 10 sources, 5 users) | 14-day free trial with unlimited rows and full integration access (no credit card required) | ~$3B+ Valuation (Qlik, Thoma Bravo); ~$650M–$750M+ Annual Revenue |
| **[Matillion Data Productivity Cloud](https://matillion.com)** | Cloud-native data ingestion and transformation platform combining visual ELT staging pipelines, SaaS connectors, and pushdown SQL orchestration. | Consumption-based credits (~1 credit/task hr orchestration, ~3/hr transformation); Teams starts ~$15,000/year | 14-day free trial with 500 free usage credits (no credit card required) | ~$1.5B Valuation; ~$90M–$99M Est. ARR |
| **[Airbyte Cloud](https://airbyte.com)** | Hosted edition of the open-source ELT platform featuring 400+ pre-built connectors, AI-assisted Connector Builder, Change Data Capture (CDC), and flat-rate capacity pricing. | Standard Plan starts at $20/month (includes 5 credits/month; $5 per additional credit) | 14-day free trial with 400 trial credits (no credit card required); Airbyte Core self-hosted is free forever | ~$1.5B Valuation; ~$10M–$20M Est. Annual Revenue |
| **[Hevo Data](https://hevodata.com)** | No-code automated data pipeline platform providing 150+ plug-and-play connectors, real-time CDC streaming, schema drift handling, and staging-to-warehouse loading. | Starter Plan starts at $265/month billed annually ($299/month monthly) for 5M events/month | Free forever up to 1M events/month (1-hour sync, 5 users, free sources only); 14-day free trial on paid tiers | ~$417M–$583M Est. Valuation; ~$44M–$47M Est. ARR |
| **[RudderStack Cloud](https://rudderstack.com)** | Warehouse-native Customer Data Platform streaming real-time behavioral web, mobile, and server events directly into Snowflake, Databricks, BigQuery, and S3 staging tables. | Growth Plan starts at $265/month for 1M events/month | Free forever up to 10,000 events/month; plus 30-day Growth trial (25M cumulative events) | ~$134M–$188M Est. Valuation; ~$16M–$32M Est. ARR |
| **[Estuary Flow](https://estuary.dev)** | Real-time DataOps and streaming ELT platform uniting sub-second CDC database capture, SaaS API connectors, and continuous cloud warehouse materialization. | Cloud Pay-as-you-go at $0.50 per GB moved + $100/month per connector instance (first 6) | Free forever Developer tier up to 10 GB/month and 2 connector instances (no credit card required) | ~$68M Valuation; ~$1M–$5M Est. Annual Revenue |



## Open-Source GitHub Projects



- **[Airbyte (`airbytehq/airbyte`)](https://github.com)**  

  The largest open-source ELT data ingestion platform featuring 350+ community and certified connectors, Docker/Kubernetes execution, CDC replication, and a low-code Connector Builder.



- **[dlt (data load tool)](https://github.com)**  

  Pythonic, lightweight open-source data ingestion library embedding directly into Python scripts, Airflow, or Dagster with automatic schema inference, normalization, and incremental loading.



- **[Debezium](https://github.com)**  

  Distributed open-source Change Data Capture (CDC) platform streaming real-time row-level database changes from PostgreSQL, MySQL, MongoDB, Oracle, and SQL Server into Kafka and lakehouses.



- **[Meltano](https://github.com)**  

  GitOps-native open-source ELT and data pipeline hub orchestrating hundreds of Singer taps/targets, dbt staging transformations, and data quality validations in version control.



- **[Apache NiFi](https://github.com)**  

  Enterprise-grade visual dataflow and ingestion platform automating high-throughput file/API staging, routing, protocol mediation, data provenance, and backpressure across edge and cloud.



- **[Apache SeaTunnel](https://github.com)**  

  High-performance, distributed open-source data integration engine supporting unified batch and streaming ingestion across 100+ databases, message queues, and lakehouse formats.



- **[Redpanda Connect (formerly Benthos)](https://github.com)**  

  Declarative, stateless stream processor written in Go with Bloblang mapping for ingesting, enriching, batching, and staging high-volume events into S3, Kafka, ClickHouse, and SQL.



- **[Apache Kafka](https://github.com)** & **[Redpanda](https://github.com)**  

  Distributed event streaming backbones serving as durable, high-throughput ingestion buffers (`landing/staging topics`) decoupling upstream producers from downstream warehouse loaders.



- **[PeerDB](https://github.com)**  

  Purpose-built open-source PostgreSQL-to-data-warehouse CDC ingestion engine delivering ultra-fast initial snapshots and continuous streaming into ClickHouse, BigQuery, Snowflake, and S3.



- **[CloudQuery](https://github.com)**  

  High-performance open-source ELT framework written in Go using Apache Arrow to ingest cloud infrastructure APIs (AWS, GCP, Azure, Kubernetes, SaaS) into SQL databases and data lakes.



- **[RudderStack (`rudder-server`)](https://github.com)**  

  Open-source warehouse-first event ingestion pipeline written in Go collecting clickstream events from web/mobile/server SDKs and landing them cleanly in cloud warehouses.



- **[Vector (Datadog)](https://github.com)**  

  Memory-safe, ultra-fast observability and event ingestion router written in Rust capable of tailing files, listening on HTTP/TCP, batching Parquet/JSON payloads, and staging to S3/ClickHouse.



- **[Apache Iceberg](https://github.com)** & **[Delta Lake](https://github.com)**  

  Open ACID lakehouse table formats serving as modern transactional bronze/staging layers with schema evolution, partition evolution, and time-travel rollback.



- **[Apache Hudi](https://github.com)** & **[Apache Paimon](https://github.com)**  

  Open transactional lakehouse storage engines optimized for high-frequency streaming upserts, CDC log merging, and incremental micro-batch ingestion.



- **[Apache Hop](https://github.com)**  

  Metadata-driven, visual open-source data orchestration and ETL ingestion platform featuring hundreds of drag-and-drop input, transform, and staging output plugins.



- **[Maxwell's Daemon (Zendesk)](https://github.com)**  

  Lightweight open-source MySQL CDC utility reading binlogs and emitting row-level JSON changes directly to Kafka, Kinesis, RabbitMQ, or Google Pub/Sub.



- **[Embulk](https://github.com)**  

  Open-source parallel bulk data loader designed to ingest and stage massive file sets and database exports reliably with automatic guessing of file formats and schemas.



- **[MinIO](https://github.com)**  

  High-performance Kubernetes-native S3-compatible object store serving as the universal raw landing zone (`bronze stage`) with bucket event notifications triggering downstream pipelines.



### Additional Strong Open-Source Options



- **[Apache Flink](https://github.com)** for stateful streaming ingestion, windowing, deduplication, and real-time Iceberg/Paimon sink commits.

- **[Snowplow](https://github.com)** for strict JSON/Iglu schema-validated behavioral event ingestion before landing data in warehouse staging tables.

- **[Apache Airflow](https://github.com)** and **[Dagster](https://github.com)** for scheduling incremental ingestion jobs, managing watermarks, and triggering downstream transformations.

- **[DuckDB](https://github.com)** for ultra-fast local inspection, schema validation, and Parquet conversion of raw staged CSV/JSON dumps.

- Many community **S3 Event Notification + Kafka / RabbitMQ** micro-batch loader workers replicating Snowpipe-style continuous ingestion on self-hosted clusters.
