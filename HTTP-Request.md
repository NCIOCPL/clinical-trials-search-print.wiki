An HTTP POST request is used for invoking the print service

## Old

**Query params**
```
a=24&loc=1&rl=2&st=C3471&t=C3208&z=20850&zp=100
```

**Request Body**
```
{
    "TrialIDs": [ "NCI-2015-01906", "NCI-2017-01240", "NCI-2015-01906", "NCI-2017-01240" ]
}

```


## New

**Query params**

Continue to pass search criteria.

**Request Body**
```
{
    "trial_ids": [ "NCI-2015-01906", "NCI-2017-01240", "NCI-2015-01906", "NCI-2017-01240" ],
    "link_template": "/about-cancer/treatment/clinical-trials/search/v?t=C3208&st=C3471&a=24&loc=1&z=20850&zp=100&rl=2&id=<TRIAL_ID>",
    "new_search_link": "/about-cancer/treatment/clinical-trials/search/advanced",
    "search_criteria": {
        // Search configuration object
    }
}

```
**Notes:**
* `link_template` is the server-relative link with the search criteria, but with the actual trial ID replaced by the text `<TRIAL_ID>` so it can be replaced.
* `new_search_link` is the server-relative link the user should follow to start a new clinical trial search. (i.e. The path to either the basic or advanced clinical trials search page.) _If this value is omitted, the path to the basic search is assumed._
* `search_criteria` is an object containing any or all of the fields in clinical trial search app's [Search Criteria Object](https://github.com/NCIOCPL/clinical-trials-search-app/blob/develop/src/constants/index.js#L64-L108)