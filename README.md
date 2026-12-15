# End-to-End AWS Data Analytics Project: Spotify
 
An end-to-end data analytics pipeline on **AWS** built with Spotify data (albums, artists and tracks). The raw files land in **Amazon S3**, are joined and cleaned with a **visual AWS Glue ETL job**, and are stored as **Parquet** in an S3 data warehouse zone. A **Glue Crawler** catalogues them, **Amazon Athena** queries them with SQL, and **Amazon QuickSight** visualises them.
 
> 📄 The step-by-step walkthrough with screenshots is in the Word document in this repository.
 
---
 
## Architecture
 
```mermaid
flowchart LR
    A[S3 staging<br/>album / artist / track CSVs] --> B[AWS Glue ETL<br/>visual job]
    B --> C[S3 datawarehouse<br/>Parquet, Snappy]
    C --> D[Glue Crawler]
    D --> E[Glue Data Catalog<br/>database: spotify]
    E --> F[Amazon Athena<br/>SQL queries]
    F --> G[Amazon QuickSight<br/>dashboards]
```
 
| Stage | AWS service | Role |
|---|---|---|
| Storage (staging) | **Amazon S3** | Raw Spotify CSV files, uploaded manually |
| Transformation | **AWS Glue Studio** (visual ETL) | Joins the three datasets, drops unneeded columns and writes Parquet |
| Storage (warehouse) | **Amazon S3** | Curated Parquet files in `datawarehouse/` |
| Metadata | **Glue Crawler + Glue Data Catalog** | Infers the schema and registers the table |
| Query | **Amazon Athena** | Serverless SQL over the S3 data |
| Visualisation | **Amazon QuickSight** | Dashboards built on the Athena dataset |
| Security | **IAM** | A dedicated IAM user, and a service role for Glue |
 
---
 
## Pipeline Walkthrough
 
### 1. IAM setup
- An **IAM user** is created for the project with only the permissions it needs, so day-to-day work does not use the root account.
- An **IAM role (`glue_access_s3`)** with **Glue** as the trusted service gives the Glue job and crawler read/write access to S3.
 
### 2. Staging in S3
- The bucket `spotifyproject-…/` holds the raw files under `staging/`: `album`, `artist` and `track`.
- The files are uploaded manually. In production, this step would be replaced by an automated ingestion job.
 
### 3. ETL with AWS Glue (visual job)
 
```
album ─┐
       ├─ Join ─┐
artist ┘        ├─ Join ─▶ Drop Fields ─▶ S3 target (datawarehouse/, Parquet)
track ──────────┘
```
 
- **Sources**: three S3 data sources (album, artist, track).
- **Transforms**:
  - join album with artist on the artist key;
  - join the result with track on the track key;
  - **Drop Fields** removes duplicated key columns and attributes that are not needed.
- **Target**: S3 `datawarehouse/` folder, written as **Snappy-compressed Parquet**. That is a columnar format, which makes Athena queries cheaper and faster.
- **Job settings**: the IAM role is `glue_access_s3`.
 
### 4. Cataloguing with a Glue Crawler
- A Glue **database** named `spotify` is created.
- The crawler `AWS_Spotify_Crawler` scans `s3://…/datawarehouse/`, infers the schema automatically and creates the `datawarehouse` table in the **Glue Data Catalog**.
- It runs on demand.
 
### 5. Querying with Amazon Athena
- A separate S3 bucket (`athena-output-…`) stores the Athena query results.
- The catalogued table is queried with standard SQL:
 
```sql
SELECT name, track_id
FROM spotify.datawarehouse
LIMIT 10;
```
 
### 6. Visualisation with Amazon QuickSight
- QuickSight is connected to **Athena** as a data source, using the `spotify` database.
- Dashboards are built on the joined track/album/artist dataset.
 
---
 
## Lessons Learned
- **IAM roles for services**: the first Glue run failed to write to the target bucket because no IAM role with S3 access was attached to the job. Creating a Glue service role (`glue_access_s3`) and assigning it fixed the problem. AWS services need their own roles, separate from user permissions.
- **The catalog is essential**: Athena and QuickSight read table definitions from the **Glue Data Catalog**. Without the crawler (or a manually defined table), the S3 data cannot be queried.
- **Least privilege**: use a scoped IAM user instead of the root account. Setting up QuickSight may need elevated permissions the first time.
 
---
 
## Key Concepts Demonstrated
 
| Concept | Where |
|---|---|
| IAM users, policies and service roles | IAM |
| Data lake zones (staging → warehouse) on S3 | S3 |
| Visual ETL: joins, drop fields, Parquet output | AWS Glue Studio |
| Schema discovery and metadata management | Glue Crawler / Data Catalog |
| Serverless SQL over S3 | Athena |
| BI dashboards on a serverless query engine | QuickSight |
 
---
 
## Possible Improvements
- Automate ingestion into `staging/` (for example a Lambda function that calls the Spotify API on a schedule)
- Schedule the Glue job and crawler with **Glue Workflows** or **Step Functions**
- Partition the Parquet output (for example by release year) to reduce the data Athena scans
- Add data-quality rules with **Glue Data Quality**
 
---
 
## Tech Stack
**Amazon S3** · **AWS Glue** (Studio ETL, Crawler, Data Catalog) · **Amazon Athena** · **Amazon QuickSight** · **AWS IAM** · **Parquet** · **SQL**
 
