We discuss a lot with analytics team. We do that to understand how they work, what problems they have and how Datadrift could potentially help. And sometimes a pattern emerges.

The most recent one we noticed is the duplication of metric for historical reporting (ie. not the current period). Analytics teams build 2 version of the same metric. One version is *moving* and the other is *non-moving*.

In this article, I write about how and why teams take such approach. And explore what can be done to make this less cumbersome. 

# First, some concept definitions

- A **measure** is a value on which we can do all sort of computations or aggregations. For example, a *booking*  is a measure.
- A **dimension** is an attribute that categorizes a measure. It can be temporal (like a date) or categorical (like a country or product).
- A **metric** is a calculated measure often grouped and/or filtered by dimensions. For example, *monthly number of bookings* is a metric.
- A **measurement** is a metric for a given period as of a particular point in time. For example, *monthly number of bookings for January as of February* is a measurement.

Coming back to the *moving* vs. *non-moving* dichotomy:

- A *non*-*moving metric* has immutable measurements. For example, *January 2024 monthly number of bookings* will always be 10, as of February 2024 or as of July 2024.
- By contrast, a *moving* metric has mutable measurements. For example, *January 2024 monthly number of bookings* will be 10 as of February 2024 but 8 as of July 2024, factoring changes in *bookings* that happened since (eg. cancelations)

# The dilemma

Analytics teams are faced with a dilemma. Should a metric be *moving* or *non-moving*?

A *moving* metric has a lot of appeal. It’s pretty straightforward intellectually, it incorporates all information available and shows the “truth” as of today It is also pretty straightforward technically as it does not involve any kind of historisation.

Yet, *moving* metrics are hard to trust and work in practice. Measurements that are mutable lead to questions from stakeholders. They have hard time understanding reports and run analysis. Patterns or growth rates can indeed be very different between two points in time. [Trust is impacted](https://www.data-drift.io/blog/why-data-consumers-do-not-trust-your-reporting-and-you-might-not-even-know-it).

> Our client is an insurance company. They have a 60 day post-sale reporting window where if a policy was cancelled it would change sales reporting.
Engineer @ Perchinsights
> 

The *non-moving* metric solves this problem. By definition it ignores any updates after the measurement. It shows the “truth” as of the date of the measurement. It’s much easier to work with for data consumers. 

However, it can have unpleasant (sometimes devastating) business impact. If new information is discarded after the measurement date, it essentially means you are in the dark. Going back to our *monthly bookings,* imagine 30% of bookings have been cancelled after the measurement date. That tells a very different story and it would not be captured by a *non-moving* metric on its own.

So analytics teams end up building both. (Or a variation of 2 metrics, for example a *non-moving* number of bookings metric coupled with a cancellation rate metric).

# The struggle(s)

The first struggle is complexity. It is hard for data consumers to understand why the past changes. Mutable measurements have [multiple root causes](https://www.data-drift.io/blog/why-data-consumers-do-not-trust-your-reporting-and-you-might-not-even-know-it), from technical issues to business logic. 

> I spent a week explaining to the CFO why the real revenue from 3 month ago could change today. 
Lead Data Analyst @ Cityscoot
> 

The second struggle is reconciliation. More metrics lead to reconciliation issues. The typical use case is to decompose the differences between 2 measurements and understand what happened. In our *monthly bookings* example, teams will typically want to understand the gap caused by cancellations or other events updating the number of bookings after the measurement date. This is what I call “metric audit”. It’s very time-consuming and often ends up in frustrating SQL archeology.

> Every month, 1 data analyst on my team spends 2 days bridging gaps between previously reported revenues and newly reported revenues for the same month.
Lead Data Analyst @ Qonto
> 

The last is a technical struggle. *Non-moving* metrics requires modelisation techniques and engineering so that measurement are immutable. It might involve slowly changing dimensions (type II) to know the period for which a dimension is valid, and thus ignore it if the change happened after the measurement date. Another approach is to snapshot (or “hardcode”) the measurement so it will not move by design. Let’s deep dive into *bitemporal modeling* to keep track of updates impacting your metrics.

# Bitemporal modeling for metric audit

Bitemporal modeling is the fancy concept for handling historical data while keeping track of changes. It makes possible to rewind the information to "as it actually was" in combination with "as it was recorded" at some point in time. 

The underlying idea is that information cannot be discarded even if it is erroneous. With this completeness, bitemporal modeling facilitates the creation of complete audit trails for your metric. It allows for:

- The most accurate metric possible as we know it now
- Metric as we knew it at any point in time
- When and why the latest metric we had changed

The standard approach is to implement “bitemporality” through underlying data modeling. By underlying data, I mean the table(s) containing the measure and dimensions. One simple implementation is the “valid_from” and “valid_to” columns found in [slowly changing dimensions](https://www.thoughtspot.com/data-trends/data-modeling/slowly-changing-dimensions-in-data-warehouse) or [dbt snapshots](https://docs.getdbt.com/docs/build/snapshots).

More recently, git-like version control has emerged for data. The idea is to use a database or file format that track changes natively and provides time-travel capabilities. As a result, you are able to have the complete audit trail of events impacting a metric in an intuitive way (literally one query away or in a [nice UI](https://app.data-drift.io/42527392/Lucasdvrs/dbt-datagit/overview?snapshotDate=2023-10-11&commitSha=f81e5477a45c54d7088703e128ccfb701fe7a368).

Here are some open-source examples:

- [Apache Iceberg](https://iceberg.apache.org/docs/latest/spark-queries/#sql)
- [Dolt DB](https://github.com/dolthub/dolt)
- [SirixDB](https://github.com/sirixdb/sirix)
- [and our own experimentation with Git](https://www.data-drift.io/blog/git-for-your-data)

Happy to learn about your own implementation of bitemporal modeling for metrics. If you’ve got any questions or ideas or are curious about metric quality, [connect with me on LinkedIn](https://www.linkedin.com/in/lucasdevries/) for a chat.