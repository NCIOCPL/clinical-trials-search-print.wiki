(This is a first draft and subject to updates/correction)

⚠️ These steps are only for **local development**. When the application is deployed to an EC2 instance, permissions for accessing the S3 bucket are part of the instance configuration.

1. [Install the AWS command line client](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)
1. Login to iam.cancer.gov
1. Select "Cloud One Identity Center"
1. Expand the CTSPrint.NonProd account
1. Click the "Access keys" link. This retrieves the temporary credentials (they rotate frequently)
1. Run `aws configure` using the information from that page.
1. Go to the `.aws` subdirectory under your user home directory (`%USERPROFILE%`).
1. Set the `configuration` file to contain only the lines:
   ```
   [default]
   region = us-east-1
   ```
1. Set the `credentials` file to contain only the lines:
   ```
   [default]
   aws_access_key_id=🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥
   aws_secret_access_key=🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥
   aws_session_token=🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥
   ```
1. Run `aws s3 ls` to verify that the credentials are correct.
1. Set the `.aws` directory to be readable by the machine's `IIS_IUSRS` group.
1. Run `IISReset /restart`
1. In the `web.config` file, add these two entries to the `appSettings` section:
   ```
   <add key="AWSProfilesLocation" value="c:\users\<<USER_DIRECTORY>>\.aws\credentials" />
   <add key="AWSRegion" value="us-east-1" />
   ```
   - Be sure to replace `<<USER_DIRECTORY>>` with your actual user directory name.
   - These entries are only used for **local development**.
1. The application should now be able to access the S3 bucket.

**NOTE:**  When updating the credentials (this will be required at least daily), copy the entire "Option 2" profile to the `credentials` file, removing the profile name and replacing the three lines in the `[default]` profile.