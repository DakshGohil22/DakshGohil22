# Cloud integrations and security

## Google Cloud Storage connector

At Crest Data, I built a production connector that streams cloud identities, IAM permissions, activity logs and storage objects from Google Cloud Storage into Apache Kafka.

It includes self-service OAuth 2.0 onboarding, incremental fetching, pagination and retries, and is verified with JUnit, Python and live cloud integration tests.

## Cloud Security Posture Management (CSPM)

A multi-cloud security platform that continuously harvests cloud resource configuration data and evaluates it against hundreds of security controls to surface misconfigurations, compliance gaps and exposure risks.

- Built dedicated collectors for the full range of cloud resources on AWS, Azure, GCP and STACKIT, covering compute, IAM, KMS, database, storage and messaging services, in a shared resource-ID and provider schema.
- Engineered each collector with API client builders, normalized responses, pagination and rate-limited retries for reliable, continuous harvesting across all four providers.
- Wrote 200+ SQL-based security controls, such as publicly visible S3 buckets or destructive permissions used on resources changed in the last 30 days.
- Classified findings by severity, from critical to minor, so teams can continuously monitor at-risk resources and prioritize remediation.

[Back to profile](../README.md)
