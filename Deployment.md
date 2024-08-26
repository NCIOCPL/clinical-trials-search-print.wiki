## Prerequisites

- The `web.config` references the `ClinicalTrialsAPIKey` environment variable.  This variable must be set to contain a valid API key.
- The `web.config` references the `ClinicalTrials_S3BucketName` environment variable.  This variable must be set to contain the name of an S3 bucket for which the machine's default AWS profile has both read and write privileges.
- The machine must be configured with a default AWS profile that has read and write privileges for the S3 bucket named in the `ClinicalTrials_S3BucketName`.  The profile must default to the same region as the S3 bucket, this application exposes no further AWS-related configuration.

## Data Migration

