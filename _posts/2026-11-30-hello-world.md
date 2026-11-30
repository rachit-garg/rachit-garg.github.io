---
layout: post
title: "Day 1: Why I'm writing in public"
description: "New job, new site. Why I'm documenting what I learn about data engineering and agentic AI, one post a day."
tags: [journal, career]
---

Today I start as a **Senior Data Engineer at MathCo**, and it felt like the right day to start something I've been putting off for years: **writing down what I learn.**

## Why write in public?

After 8 years of building pipelines, most of what I know lives in Slack threads, runbooks and my own head. That's a poor place for knowledge:

- **It fades.** I've debugged the same Spark skew problem three times, years apart.
- **It doesn't compound.** A fix that helps one team on one day helps nobody else.
- **It isn't visible.** Recruiters and peers see a job title, not how I think.

Writing one short post a day fixes all three.

## What to expect here

| Topic | Examples |
|---|---|
| Spark & big data | Skew, shuffles, AQE, partitioning strategies |
| Pipeline design | Idempotency, backfills, data contracts, Airflow patterns |
| GenAI for data | RAG over runbooks, agents that triage failed jobs |
| Interview prep | System design, SQL window functions, DSA notes |

## A tiny taste

The single most useful Spark habit I have: check partition sizes before blaming the cluster.

```python
from pyspark.sql import functions as F

(df.groupBy(F.spark_partition_id().alias("pid"))
   .count()
   .orderBy(F.desc("count"))
   .show(5))
```

If one partition is 50× bigger than the median, you don't need more executors. You need a better key.

> See you tomorrow. 👋
