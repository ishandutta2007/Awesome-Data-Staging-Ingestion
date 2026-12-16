<p align="center">
  <img src="assets/banner.svg" alt="Awesome Data Staging & Ingestion — Curated List of SaaS Platforms & Open-Source ELT, CDC & Streaming Projects" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Data-Staging-Ingestion/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Data-Staging-Ingestion?style=flat-square&color=gold" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome Data Staging & Ingestion

## 🌐 Top Data Staging, ELT, CDC & Streaming Ingestion Ecosystem

**Curated List of SaaS Platforms & Open-Source GitHub Projects**  
*Focused on Continuous Micro-Batch & Streaming Ingestion, ELT Landing Zones, Change Data Capture (CDC), Schema Evolution & High-Throughput Data Loading*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Data Staging & Ingestion**. These tools extract, buffer, stage, and load raw structured and semi-structured data from operational databases, SaaS APIs, event streams, and cloud object storage buckets into bronze/staging layers of data warehouses and lakehouses—handling automatic schema inference, incremental watermarks, and exactly-once delivery.

> 💡 **Contributions welcome!** Open a PR to add or update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The global **data integration, ELT, and streaming ingestion** market is estimated at **$15B–$18B+ in 2026**, growing at ~12–15% CAGR as enterprises modernize cloud data warehouses, lakehouses, and real-time AI pipelines. The sector is **moderately fragmented**: hyperscalers (AWS, Oracle, Snowflake) dominate native cloud staging, while specialized SaaS leaders (Fivetran, Airbyte, Matillion) and high-velocity open-source ecosystems (Kafka, MinIO, Flink, Debezium, Iceberg) compete across connector breadth, real-time CDC latency, and cost-efficiency rather than a single winner-take-all monopoly.

---

## ☁️ SaaS / Hosted Platforms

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

---

## 🛠️ Open-Source GitHub Projects

Sorted by GitHub Stars_Count (descending):

- **[MinIO](https://github.com/minio/minio)** [![GitHub_Stars](https://img.shields.io/github/stars/minio/minio?style=social&color=white)](https://github.com/minio/minio/stargazers)  
  High-performance Kubernetes-native S3-compatible object store serving as the universal raw landing zone (`bronze stage`) with bucket event notifications triggering downstream pipelines.

- **[Apache Kafka](https://github.com/apache/kafka)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/kafka?style=social&color=white)](https://github.com/apache/kafka/stargazers)  
  Distributed event streaming backbone serving as a durable, high-throughput ingestion buffer (`landing/staging topics`) decoupling upstream producers from downstream warehouse loaders.

- **[Apache Flink](https://github.com/apache/flink)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/flink?style=social&color=white)](https://github.com/apache/flink/stargazers)  
  Stateful stream processing engine for low-latency streaming ingestion, windowing, deduplication, and real-time Iceberg/Paimon sink commits.

- **[Vector (Datadog)](https://github.com/vectordotdev/vector)** [![GitHub_Stars](https://img.shields.io/github/stars/vectordotdev/vector?style=social&color=white)](https://github.com/vectordotdev/vector/stargazers)  
  Memory-safe, ultra-fast observability and event ingestion router written in Rust capable of tailing files, listening on HTTP/TCP, batching Parquet/JSON payloads, and staging to S3/ClickHouse.

- **[Airbyte (`airbytehq/airbyte`)](https://github.com/airbytehq/airbyte)** [![GitHub_Stars](https://img.shields.io/github/stars/airbytehq/airbyte?style=social&color=white)](https://github.com/airbytehq/airbyte/stargazers)  
  The largest open-source ELT data ingestion platform featuring 350+ community and certified connectors, Docker/Kubernetes execution, CDC replication, and a low-code Connector Builder.

- **[Debezium](https://github.com/debezium/debezium)** [![GitHub_Stars](https://img.shields.io/github/stars/debezium/debezium?style=social&color=white)](https://github.com/debezium/debezium/stargazers)  
  Distributed open-source Change Data Capture (CDC) platform streaming real-time row-level database changes from PostgreSQL, MySQL, MongoDB, Oracle, and SQL Server into Kafka and lakehouses.

- **[Redpanda](https://github.com/redpanda-data/redpanda)** [![GitHub_Stars](https://img.shields.io/github/stars/redpanda-data/redpanda?style=social&color=white)](https://github.com/redpanda-data/redpanda/stargazers)  
  Kafka-API-compatible streaming data platform written in C++ with zero JVM overhead, ideal for high-throughput event buffering and lakehouse staging.

- **[Apache SeaTunnel](https://github.com/apache/seatunnel)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/seatunnel?style=social&color=white)](https://github.com/apache/seatunnel/stargazers)  
  High-performance, distributed open-source data integration engine supporting unified batch and streaming ingestion across 100+ databases, message queues, and lakehouse formats.

- **[Apache Iceberg](https://github.com/apache/iceberg)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/iceberg?style=social&color=white)](https://github.com/apache/iceberg/stargazers)  
  Open ACID lakehouse table format serving as a modern transactional bronze/staging layer with schema evolution, partition evolution, and time-travel rollback.

- **[Delta Lake](https://github.com/delta-io/delta)** [![GitHub_Stars](https://img.shields.io/github/stars/delta-io/delta?style=social&color=white)](https://github.com/delta-io/delta/stargazers)  
  Open-source storage framework bringing ACID transactions, scalable metadata handling, and unified streaming/batch staging to data lakes.

- **[Redpanda Connect (formerly Benthos)](https://github.com/redpanda-data/connect)** [![GitHub_Stars](https://img.shields.io/github/stars/redpanda-data/connect?style=social&color=white)](https://github.com/redpanda-data/connect/stargazers)  
  Declarative, stateless stream processor written in Go with Bloblang mapping for ingesting, enriching, batching, and staging high-volume events into S3, Kafka, ClickHouse, and SQL.

- **[CloudQuery](https://github.com/cloudquery/cloudquery)** [![GitHub_Stars](https://img.shields.io/github/stars/cloudquery/cloudquery?style=social&color=white)](https://github.com/cloudquery/cloudquery/stargazers)  
  High-performance open-source ELT framework written in Go using Apache Arrow to ingest cloud infrastructure APIs (AWS, GCP, Azure, Kubernetes, SaaS) into SQL databases and data lakes.

- **[Apache Hudi](https://github.com/apache/hudi)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/hudi?style=social&color=white)](https://github.com/apache/hudi/stargazers)  
  Open transactional lakehouse storage engine optimized for high-frequency streaming upserts, CDC log merging, and incremental micro-batch ingestion.

- **[Apache NiFi](https://github.com/apache/nifi)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/nifi?style=social&color=white)](https://github.com/apache/nifi/stargazers)  
  Enterprise-grade visual dataflow and ingestion platform automating high-throughput file/API staging, routing, protocol mediation, data provenance, and backpressure across edge and cloud.

- **[dlt (data load tool)](https://github.com/dlt-hub/dlt)** [![GitHub_Stars](https://img.shields.io/github/stars/dlt-hub/dlt?style=social&color=white)](https://github.com/dlt-hub/dlt/stargazers)  
  Pythonic, lightweight open-source data ingestion library embedding directly into Python scripts, Airflow, or Dagster with automatic schema inference, normalization, and incremental loading.

- **[PeerDB](https://github.com/PeerDB-io/peerdb)** [![GitHub_Stars](https://img.shields.io/github/stars/PeerDB-io/peerdb?style=social&color=white)](https://github.com/PeerDB-io/peerdb/stargazers)  
  Purpose-built open-source PostgreSQL-to-data-warehouse CDC ingestion engine delivering ultra-fast initial snapshots and continuous streaming into ClickHouse, BigQuery, Snowflake, and S3.

- **[Meltano](https://github.com/meltano/meltano)** [![GitHub_Stars](https://img.shields.io/github/stars/meltano/meltano?style=social&color=white)](https://github.com/meltano/meltano/stargazers)  
  GitOps-native open-source ELT and data pipeline hub orchestrating hundreds of Singer taps/targets, dbt staging transformations, and data quality validations in version control.

- **[Apache Hop](https://github.com/apache/hop)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/hop?style=social&color=white)](https://github.com/apache/hop/stargazers)  
  Metadata-driven, visual open-source data orchestration and ETL ingestion platform featuring hundreds of drag-and-drop input, transform, and staging output plugins.

---

## 🤝 How to Contribute

1. Fork this repository.
2. Add or update entries in `README.md` with factual descriptions, official links, and accurate metrics.
3. Open a Pull Request!

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Data-Staging-Ingestion&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Data-Staging-Ingestion&type=date&legend=top-left)

---

## 💖 Support

Thank you for visiting **Awesome Data Staging & Ingestion**! 🙏  
If you found this curated list helpful:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize for your own data stack
- 📢 **Share** it with your data engineering & platform teams

☕ **Buy me a coffee / Sponsor my work:** [GitHub Sponsors — @ishandutta2007](https://github.com/sponsors/ishandutta2007)

---

## ⚠️ Disclaimer

All product names, logos, and brands are property of their respective owners. Pricing, free tier limits, valuations, and GitHub Stars_Counts are subject to change over time—please verify with official vendor documentation.
