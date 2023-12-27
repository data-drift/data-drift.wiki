Track changes of key datasets with git-like version control.

# Snapshots and time-travel are c**umbersome and limited**

When a data team wants to track changes to a dataset, they usually implement some type of *****slowly changing dimensions***** or snapshot. For example, dbt snapshots automatically implement type-2 Slowly Changing Dimensions on your mutable table.

Yet, snapshots are cumbersome to configure, often fail and require heavy SQL when wanting to investigate changes over time.

In the case of the investigation of a data quality issue, analysts are required to drill-down across snapshotted table to pinpoint the change introducing the problem. They will also investigate data updates using data warehouse’s time travel feature. However, this feature is to recent changes. It only works for the past seven days when using BigQuery.

# Track changes to key datasets with version control

We believe analytics teams deserve better when they want to track changes to key datasets. That’s why we are excited to introduce ************git-like version control for your data************.

Dataset version control provides an easy and intuitive way to:

- track historical changes
- monitor key metrics updates, like Executive reporting or financial reports
- investigate and troubleshoot data issues

### How it works

Datadrift’s open-source framework allows you to version any kind of structured data.

- If you use dbt, version control any dbt model by adding datadrift’s metadata directly in your model.

```SQL
{{
    config(
        meta={
            "datadrift":true,
            "datadrift_unique_key":"unique_key",
            "datadrift_date":"date"
        }
    )
}}
```

- You can also version your dataset using datadrift’s python connector and schedule it with Airflow or Dagster.

```python
>>> from driftdb.connectors import LocalConnector
>>> LocalConnector().snapshot_table(table_dataframe=dataframe, table_name="revenue")
```

And that’s it!

You can then visualize diffs either on GitHub or in your terminal with our CLI.

<p align="center">
  <img src="https://github.com/data-drift/data-drift/assets/47326722/c696492f-c863-4fa8-aa7d-5d230283602f" width="600">
</p>

# Unlock advanced metric observability

With version control, you can monitor key metrics and proactively detect anomalies.

Our open-source monitor goes beyond standard anomaly detection tools. Datadrift’s observability framework pinpoints exactly which upstream rows induced the anomaly detected. That way, it’s much easier and faster to understand and solve the issue.

# How to get started with metric version control?

Find here the [documentation](https://github.com/data-drift/data-drift/tree/main/tools/driftdb#getting-started-with-github-as-a-store-its-free) to get started with open source version control.