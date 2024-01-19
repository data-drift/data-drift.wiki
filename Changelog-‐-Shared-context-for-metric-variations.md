Establish and share a common knowledge of events impacting your metrics.

# Metrics are misinterpreted across teams

Having shared semantics and centralised definitions are key, but it’s only half of the story to build company-wide trusted and accurate metrics. A semantic layer is not a guarantee of a common interpretation.

> “Airbnb had a big product launch, and different metrics spiked in all different directions. Today, I’m not sure that a data scientist at Airbnb could really understand what happened. They’re trying to use historical data to understand things, and they just don’t have that context.” *Nick Handel, Transform’s Co-Founder (acquired by dbt)*
> 

# Build common interpretation to drive alignment

Datadrift helps data teams build and share a common context that explains metric variations. This context includes the root cause analysis and explanation of the variations.

### How does it work?

- Datadrift monitors your metrics, simply by adding a monitor where it’s computed
- When there is an unexpected metric variation ([see more here](https://github.com/data-drift/data-drift/wiki/Changelog-%E2%80%90-Anomaly-detection-for-metrics)), a Github issue is opened and assigned to the analyst owning the metric
- The analyst can easily find the root cause ([see more here](https://github.com/data-drift/data-drift/wiki/Changelog-%E2%80%90-Lineage-drill%E2%80%90down-for-issue-root-cause-analysis)) and log the anomaly on the Issue
- The interpretation can be shared with other analysts and data consumers to build a common understanding of the variation

All this context is stored and can be accessed as needed. Users can search by metric impacted, by date, and by root cause category.

# How to get started with Datadrift?

Find here the [documentation](https://github.com/data-drift/data-drift?tab=readme-ov-file#quickstart) to start building a shared metric context and drive team alignment.