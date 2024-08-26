## Prerequisites

- The `web.config` references the `ClinicalTrialsAPIKey` environment variable.  This variable must be set to contain a valid API key.
- The `web.config` references the `ClinicalTrials_S3BucketName` environment variable.  This variable must be set to contain the name of an S3 bucket for which the machine's default AWS profile has both read and write privileges.
- The machine must be configured with a default AWS profile that has read and write privileges for the S3 bucket named in the `ClinicalTrials_S3BucketName`.  The profile must default to the same region as the S3 bucket, this application exposes no further AWS-related configuration.

## Data Migration

1. Using SQL Server Management Studio, connect to `ncidb-p467-c`
1. Run this query.
   * ⚠️**The output's column order is vital**⚠️
   * Query from [issue 102](https://github.com/NCIOCPL/clinical-trials-search-print/issues/102#issuecomment-2305490967).
    ```sql
    select printid, cachedate
    , (select string_agg(trialid,',') from ctprintresult pr where pr.printid = c.printid ) as trialids
    , searchparams
    , content
    from ctPrintResultCache c
    ```
2. Right-click on the grid of results
   - Choose "Save Results As"
   - Enter a file name.
   - For the "Save as type" field, choose `CSV (Comma delimited) (*.csv)`
     - This step is important as the data migration expects the version of CSV which management studio generates.
   - Click "Save"

and use management studio's 