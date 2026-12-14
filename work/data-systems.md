# Software Engineering Insights Platform

At Crest Data, I work on the backend of a Software Engineering Insights platform. It collects data from developer and security tools to deliver DORA metrics (lead time for changes, deployment frequency, change failure rate and MTTR) along with engineering and security analytics.

## Integrations

I built integrations with 8 developer and security tools: GitHub, GitLab, Azure DevOps, Jira, ServiceNow, Snyk, Wiz, and Bitbucket Server and Cloud.

## Integrations 2.0

I migrated every integration from manual checkpointing to the Integrations 2.0 architecture:

- Temporal workflows for ingestion.
- Google Cloud Dataproc jobs running Apache Spark for transformation.
- Apache Iceberg tables with schema evolution and time-travel queries.

Ingestion is fault-tolerant across every integration, with checkpoints, retries, exponential backoff, rate-limit handling and worker recovery, in both cloud and on-premises deployments.

## Other work on the platform

- Fixed an Azure DevOps work-item correlation defect and remediated 30M+ inconsistent production records caused by a duplication defect.
- Optimized the SQL behind the metrics to cut computation time and query cost.
- Built a scheduler that terminates runaway long-running processes, reducing wasted compute.

[Back to profile](../README.md)
