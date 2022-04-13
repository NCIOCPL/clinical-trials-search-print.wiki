The Clinical Trials Print Service is intended to operate as a self-contained origin server behind a path mapped into the Cancer.Gov web site via Akamai. This presents challenges when testing in a pre-production environment.

# Application

The Clinical Trials Print Service has no user interface. In order to test it, you will need to [run the Clinical Trials Search application locally and configure it to use the server where the print service is running](https://github.com/NCIOCPL/clinical-trials-search-app/wiki/How-to-run-the-application-locally).

# "New Search" and "Check for Updates" links

The "New Search" and "Check for Updates" links point to the wrong location when testing locally. ([See issue #63](https://github.com/NCIOCPL/clinical-trials-search-print/issues/63))

This happens because the search application is sending relative links to the trial detail and new search pages.  This is by design in order to prevent links to other sites from being injected.  (The search service will reject absolute links.)

The links being passed are structured correctly.  To test this on your local machine:

1. Perform a search (basic or advanced)
2. Select one or more trials
3. Click the  "Print Selected" button.
4. On the print page:
    1. Right-click the link (applies to both "Check for updates" and "New Search"
    2. Choose "Copy link address" (or the equivalent selection in your browser of choice)
    3. Open a new browser tab.
    4. Paste the link into the browser bar.
    5. Replace the `https:` with `http:`
    6. Replace `www-blue-dev.cancer.gov` with `localhost:3000` (That's the default port number for the trials application. If you're using a different one, make the appropriate substitution.)
    7. Press the `Enter` key to go to the new address.

This workaround is not required when running in an ACSF environment.