## Prerequisites

### Environment Variables:

- `ClinicalTrialsAPIKey`- must be set to contain a valid API key.
  - The variable name may be changed by editing the web.config and changing the value of the `ClinicalTrialsAPIKey_VAR‎` attribute under `/configureation/clinicalTrialSearchAPI`.
- `ClinicalTrials_S3BucketName` - must be set to contain the name of an S3 bucket for which the machine's default AWS profile has both read and write privileges.
  - The variable name may be changed by editing the web.config and changing the value of `S3BucketName_Var` in the `appSettings` section.

### Application Event Viewer Log

- The application logs errors to the `cts.print` event log.  This log may be created via this PowerShell script. (Requires elevated permissions.)

  ```powershell
  powershell -Command "$LogName = 'cts.print'; if([System.Diagnostics.EventLog]::SourceExists($LogName)){Write 'Eventlog already exists'}else{[System.Diagnostics.EventLog]::CreateEventSource($LogName,$LogName)}"
  ```

## Data Migration

### Export Data from the Existing System

1. Using SQL Server Management Studio, connect to the clinical trials database instance.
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
1. Right-click on the grid of results
   - Choose "Save Results As"
   - Enter a file name.
   - For the "Save as type" field, choose `CSV (Comma delimited) (*.csv)`
     - This step is important as the data migration expects the version of CSV which management studio generates.
   - Click "Save"
   - Copy the file to somewhere you'll have access to it.

### Configure S3 Bucket

Create an S3 bucket with an object lifecycle policy to delete objects 90 days after their creation.  There is no need to set up versioning or allow public access.  (This should be the same S3 bucket as the configured application.)

### Import to S3 Bucket

These steps require a machine with Python 3.11 installed and access to write to the S3 bucket.

1. Set the `CTS_BUCKET_NAME` environment variable to the bucket name.
1. Run `migrate.py` and include the path and filename of the export file created above.
   ```bash
   $ CTS_BUCKET_NAME=my-bucket-name python migrate.py data-directory/datafile.csv
   ```
1. The script's output will be similar to this

```
$ CTS_BUCKET_NAME=my-bucket python migrate.py data-directory/datafile.csv 
D418DADA-3145-EF11-A20D-005056B388D3
250624D6-3245-EF11-A20D-005056B388D3
FD50685F-3345-EF11-A20D-005056B388D3
DDD38DCF-3345-EF11-A20D-005056B388D3
54320ED9-3345-EF11-A20D-005056B388D3
0DED7BF0-3645-EF11-A20D-005056B388D3
AB561B48-B860-EF11-A20E-005056B388D3
Processed 7 docments: Loaded 7 with 0 errors.
$
```
