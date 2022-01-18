**On load of a CTS Print Page**, the follow are the tracking requirements:
* The standard page load tracking should be fired.
* Prop/Evar44 should be set to Clinical Trials
* Prop/Evar 62 should be set to Clinical Trials: Print Results Page
* Prop/Evar 15 should be set to the print ID of the page

**On click of links from a CTS Print Page**, please pass the following variables:
* Prop21 – Please pass the following values based on what link was clicked:
    * For clicks on the check updates button, please pass: CTSPrintPage_CheckUpdates
        * If possible it would be great to include the number of the result clicked at the end of these two values, so that if a user clicked the title of the third result on the page it would pass:
        * CTSPrintPage_CheckUpdates_3
    * For clicks on the print link, please pass: CTSPrintPage_print page
    * For clicks on the email link, please pass: CTSPrintPage_email
    * For clicks on the new search link, please pass: CTSPrintPage_new search

* Prop/Evar 62 should be set to Clinical Trials: Print Results Page
* Prop67 – [PageName value]_[printID]
    * We’ll want to append the ID that is in the URL for the print page to the end of the page name value with an underscore as a separator. This will allow us to identify activity on certain result pages if needed.
