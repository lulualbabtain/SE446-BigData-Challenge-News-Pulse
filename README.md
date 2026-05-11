# SE446 BigData Challenge News Pulse

## Project Overview

News Pulse is a simplified real-time big-data processing pipeline developed using Python and PySpark. The project demonstrates the core concepts of data ingestion, simulated streaming, data processing, aggregation, and real-time output visualization within a lightweight academic environment.

The system processes news headline records from a CSV dataset and performs different transformations and analytics using PySpark DataFrames.

---

# Project Members

- Loulwah Albabtain — 231251
- Meshael Alissa — 231596

---



# Features Implemented

## 1. Data Ingestion
The system reads structured news headline records from a CSV dataset containing:
- timestamp
- source
- headline

---

## 2. Simulated Streaming Processing
Instead of production-level real-time streaming, the project uses simulated streaming batches through loops and repeated execution intervals.

This continuously processes incoming data batches and mimics real-time streaming behavior.

---

## 3. Data Processing and Aggregation

The pipeline performs several transformations including:

### Headlines by Source
Counts the total number of headlines published by each news source.

### Trending Keywords
Extracts individual words from headlines and calculates keyword frequencies to identify trending topics.

### Filtering AI-Related News
Filters and displays only AI-related headlines from the dataset.

---

## 4. Output Visualization

Results are displayed dynamically in console tables using PySpark `.show()` output.

Displayed outputs include:
- source-wise headline counts
- trending keywords
- AI-related headlines

---

# Dataset Information

The dataset contains:
- 30 news headline records
- multiple news agencies
- timestamps and headline text

Example sources:
- BBC
- CNN
- Reuters

---

# Program Output

```text
News Pulse Streaming Started...

===== Headlines By Source =====
+-------+-----+
| source|count|
+-------+-----+
|Reuters|   10|
|    CNN|   10|
|    BBC|   10|
+-------+-----+


===== Trending Keywords =====
+-------------+-----+
|         word|count|
+-------------+-----+
|     globally|    2|
|International|    1|
|    renewable|    1|
|        space|    1|
|      markets|    1|
|      experts|    1|
|     industry|    1|
|       prices|    1|
|       demand|    1|
|         rise|    1|
|     pandemic|    1|
|   smartphone|    1|
|     launches|    1|
|    companies|    1|
|      attract|    1|
|     tomorrow|    1|
|          new|    1|
|    recession|    1|
|    investors|    1|
|       summit|    1|
+-------------+-----+
only showing top 20 rows

===== AI Related News =====
+-------------------+-------+------------------------------------+
|timestamp          |source |headline                            |
+-------------------+-------+------------------------------------+
|2026-05-11 10:00:00|BBC    |AI transforms healthcare industry   |
|2026-05-11 10:03:00|BBC    |AI startups attract investors       |
|2026-05-11 10:06:00|BBC    |Universities adopt AI learning tools|
|2026-05-11 10:12:00|BBC    |AI improves cybersecurity systems   |
|2026-05-11 10:20:00|Reuters|AI tools support business automation|
+-------------------+-------+------------------------------------+


===== Headlines By Source =====
+-------+-----+
| source|count|
+-------+-----+
|Reuters|   10|
|    CNN|   10|
|    BBC|   10|
+-------+-----+


===== Trending Keywords =====
+-------------+-----+
|         word|count|
+-------------+-----+
|     globally|    2|
|International|    1|
|    renewable|    1|
|        space|    1|
|      markets|    1|
|      experts|    1|
|     industry|    1|
|       prices|    1|
|       demand|    1|
|         rise|    1|
|     pandemic|    1|
|   smartphone|    1|
|     launches|    1|
|    companies|    1|
|      attract|    1|
|     tomorrow|    1|
|          new|    1|
|    recession|    1|
|    investors|    1|
|       summit|    1|
+-------------+-----+
only showing top 20 rows

===== AI Related News =====
+-------------------+-------+------------------------------------+
|timestamp          |source |headline                            |
+-------------------+-------+------------------------------------+
|2026-05-11 10:00:00|BBC    |AI transforms healthcare industry   |
|2026-05-11 10:03:00|BBC    |AI startups attract investors       |
|2026-05-11 10:06:00|BBC    |Universities adopt AI learning tools|
|2026-05-11 10:12:00|BBC    |AI improves cybersecurity systems   |
|2026-05-11 10:20:00|Reuters|AI tools support business automation|
+-------------------+-------+------------------------------------+


===== Headlines By Source =====
+-------+-----+
| source|count|
+-------+-----+
|Reuters|   10|
|    CNN|   10|
|    BBC|   10|
+-------+-----+


===== Trending Keywords =====
+-------------+-----+
|         word|count|
+-------------+-----+
|     globally|    2|
|International|    1|
|    renewable|    1|
|        space|    1|
|      markets|    1|
|      experts|    1|
|     industry|    1|
|       prices|    1|
|       demand|    1|
|         rise|    1|
|     pandemic|    1|
|   smartphone|    1|
|     launches|    1|
|    companies|    1|
|      attract|    1|
|     tomorrow|    1|
|          new|    1|
|    recession|    1|
|    investors|    1|
|       summit|    1|
+-------------+-----+
only showing top 20 rows

===== AI Related News =====
+-------------------+-------+------------------------------------+
|timestamp          |source |headline                            |
+-------------------+-------+------------------------------------+
|2026-05-11 10:00:00|BBC    |AI transforms healthcare industry   |
|2026-05-11 10:03:00|BBC    |AI startups attract investors       |
|2026-05-11 10:06:00|BBC    |Universities adopt AI learning tools|
|2026-05-11 10:12:00|BBC    |AI improves cybersecurity systems   |
|2026-05-11 10:20:00|Reuters|AI tools support business automation|
+-------------------+-------+------------------------------------+
```

---

The project fulfills all required objectives of the News Pulse streaming pipeline assignment.
