Delivering high-quality data is hard. Data teams know this. They experience it everyday. Yet, it’s also difficult to explain specifically the reasons that make it so to non-data people.

In this article, we deep dive into why data quality is so hard (and what to do about it). A lot of the ideas expand from [this great article](https://airbyte.com/blog/data-quality-issues) from [Ari](https://www.linkedin.com/in/arimbr/) published on the [Airbyte](https://github.com/airbytehq/airbyte) blog. It explores why quality is harder (and less mature) in the data world than in the software world. If you’re interested in data quality, make sure you read it as well.

(or if you do not like to read, I actually made a talk about this topic. It’s 15min long and [accessible here](https://app.claap.io/sammyt/data-quality-is-hard-c-ApwBh9kt4p-ieTT7mHNB-5t))

# What is data quality?

Data quality is over-used across the data community (and among vendors). Yet, it remains loosely defined. If you ask around, you’ll soon notice that people mean different things behind the generic “data quality” term.

Data quality is the combination of code quality and the underlying data quality. 

Code quality is the quality of transformations and modelisation applied to raw data. Those transformations can be done in SQL (using dbt for example) or in Python. As any code written by humans (or chatGPT nowadays), it can be subject errors. And those errors introduce bugs. For example poorly joined tables can introduce duplicates.

Underlying data quality is the quality of the actual raw data ingested in your warehouse. This data is created by external systems like a production database or a CRM. And in those system the data can be of poor quality. By poor quality we mean either of poor ‘technical’ quality (corrupted format, duplicates) or not matching business expectations (a payment should be a positive dollar amount or a person’s age should be a number expected around 1 and 99).

Hence, the generic expression “data quality” hides two different and individually complex quality components. And the fun part is that they are not 100% isolated. Their interaction adds to the complexity.

Let’s deep dive into 4 reasons why data quality is hard.

# What makes data quality hard?

## #1 - Detecting data issues is hard

The first step in achieving data quality involves detecting data issues. This often starts with static tests.

Below is an example of static tests implemented in dbt.

<p align="center">
  <img src="https://github.com/data-drift/data-drift/assets/47326722/d7352820-93a2-47b2-b2d7-9ced9fb618fe" width="600">
</p>

However, static testing has a limitation—it can only identify issues that are already known. How can you write a test for something you do not yet expect or know? You can’t.

This is where monitoring and anomaly detection come into play as a potential solution to uncover unforeseen issues. Yet, implementing effective monitoring is no easy task; it can quickly lead to a flood of alerts, leaving you to grapple with the challenge of deciphering and addressing issues with little clarity on where to start. Or which one is really important. 

## #2 - Understanding data issues is hard

The second step is actually understanding the issue the detection system caught. 

Understanding data issues is a challenging task, given that data quality is intertwined with both code quality and the inherent characteristics of the data. The investigative process requires a thorough examination of both the data and the code.

Below is an illustrative workflow when a dbt test is failing.

<p align="center">
  <img src="https://github.com/data-drift/data-drift/assets/47326722/9316a61a-8333-4f88-b277-436437b4b678" width="600">
</p>

What adds an interesting twist to the challenge is that if the issue stems from the data itself, there's a possibility that the data has changed since the error occurred. This situation will prompt you to embark on a time-travel journey across tables, checking and comprehending the state of the data before the error manifested. 

Below is a sample SQL query to use the time-travel feature on BigQuery. However, it only works for the past seven days.

<p align="center">
  <img src="https://github.com/data-drift/data-drift/assets/47326722/641a5c06-9a39-4a22-9e2b-fde4994aa74f" width="600">
</p>

Alternatively, you might find yourself yearning for a versioned approach to data, akin to the version control offered by Git. It is starting to get real for data lake with [LakeFS](https://lakefs.io/) or [Project Nessie](https://projectnessie.org). (or with [Datadrift](https://github.com/data-drift/data-drift) for your data warehouse)

Furthermore, delving into the root cause of a data issue entails drilling down through your data lineage to scrutinize the sequence of transformations and how the data flows across your tables.

Below is a lineage illustration from a dbt project using the dbt doc UI.

<p align="center">
  <img src="https://github.com/data-drift/data-drift/assets/47326722/751ebf22-996c-458b-851a-c98c1ee4fee0" width="600">
</p>

## #3 - Fixing data issues is hard

The third component of data quality is fixing the actual issue. As you’ll probably have understood by now the issue can either come from the data itself or the code (or both).

When the root of the issue originates from upstream systems, systems not under the purview of the data team, the fix cannot be done immediately. Rectifying such issues necessitates reaching out to the system owner for resolution. This increases the Median Time to Resolution (MTTR).

Addressing the problem involves manual intervention to effect the necessary fixes. Subsequently, the data must be reprocessed across the entire pipeline to ensure the  propagation of corrections. This adds an additional layer of complexity, especially when updates are normally incremental (this is called backfilling - a topic that requires an article on its own)

## #4 - Reducing data issues is hard

The final aspect of ensuring data quality involves minimizing the frequency of issues. That’s the holy grail for data teams - but rest assured it will never 0 (only rookie developers expect their app to be bug-free).

One approach is to analyze patterns of errors, enabling a deeper understanding of how to address them. For instance, if a significant percentage of issues originate from a specific system, such as Salesforce, advocating for direct implementation changes with the system owners becomes a targeted solution. However, this process is inherently time-consuming.

Below is an example of how you can store your dbt tests' failures in your warehouse.

<p align="center">
  <img src="https://github.com/data-drift/data-drift/assets/47326722/9276d42c-bcdf-4814-b73d-03d31a8966e2" width="600">
</p>

Another significant challenge in reducing data issues lies in the intricacies of data modeling. Simplifying the SQL complexities—often resembling spaghetti code—requires dedicated engineering time and practices, both of which are valuable and not easily acquired resources. 

# What to do about it?

Hard problems also need solving. So, here are some tips to get started tackling your data quality issues.

## Tip #1 *- not all data is created equal*

Not all data is of equal significance. Focus on monitoring data assets that hold the highest business-critical impact. Kickstart your efforts with a metric-first and business-critical data quality approach.

## Tip #2 *- focus on actionable testing & monitoring*

Ensure that your testing and observability practices are not just theoretical but highly actionable. When a test fails or a anomaly occurs, a person should be accountable for treating it and should know exactly what to do.

## Tip #3 *- invest in continuous improvement*

Continuous improvement is essential for reducing data quality issues over time. To achieve this, learn from past incidents by logging them systematically. Automation in pattern detection is key to driving continuous improvement, you should not have to deal with the same problems over and over again.. By understanding the root causes and recurring patterns, you are empowered to prevent similar issues in the future.

# Get started with open source data quality

- **Static tests:** Complement dbt tests with Great Expectations

*https://www.getdbt.com/coalesce-2020/building-a-robust-data-pipeline-with-dbt-airflow-and-great-expectations*

- **Alerting:** Integrating Slack alert in Airflow for dbt-core

*https://medium.com/datareply/integrating-slack-alerts-in-airflow-c9dcd155105*

- **Observability:** Monitor dbt run and test results with Elementary

*https://www.elementary-data.com/post/dbt-observability-101-how-to-monitor-dbt-run-and-test-results*

(and of course [Datadrift](https://github.com/data-drift/data-drift))

If you enjoyed this article, [you can check out a talk I made about this topic](https://app.claap.io/sammyt/data-quality-is-hard-c-ApwBh9kt4p-ieTT7mHNB-5t).