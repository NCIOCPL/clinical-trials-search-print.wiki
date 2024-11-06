Printable pages are retained for 90 days before being deleted.  The retention period is managed in AWS and not in the clinical trials print code.

This is not a hard "delete after exactly 2160 hours" (90 days x 24 hours); instead, it's more of a _minimum_ period to retain the page.  Documents are often deleted overnight, and it may be more than a day after the minimum date.


# Changing the Retention Period

The retention period is managed via the AWS console.  To change it, follow these steps:

1. Log in to the AWS console's CTS print AWS account.
1. Go to the S3 management section.
1. Go to the tier-specific bucket.
1. Click on the "Management" Tab
1. Under "Lifecycle rules," click on the "Delete after X number of days" rule
1. Click the "Edit" button.
1. Scroll down to "Expire current versions of objects"
1. Change "Days after object creation."
1. Click Save.
1. Scroll up to "Lifecycle rule configuration".
   1. Under "Apply to all  object in the bucket"* there will be a warning that the change will apply to all objects in the bucket."
   1. Click the checkbox to acknowledge  the impact of the change.
   1. Scroll down and click "Save" again.

\* Ideally, there would be a way to have the change only apply to _new_ objects.  But that option doesn't seem to be available.