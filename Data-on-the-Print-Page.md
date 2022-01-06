# Where do things on the "Print Results" page come from?

Search Criteria: Passed in (see the [the HTTP Request](HTTP-Request) for what's passed.)

For each trial....

* Title: `brief_title`
* Check for Updates (link): `nci_id` and template (see request.md)
* Phase: `phase` with additional middle tier processing
* Trial Type:  Need resolution logic.
* Status: `current_trial_status`
* Age: `eligibility.structured.min_age_number` and `eligibility.structured.max_age_number`
* Trial IDs:
    * `protocol_id`
    * `ctep_id`, `dcp_id`, `ccr_id`, `nci_id`, and `other_ids` structure (with middle tier processing)
    * `nct_id`
* Description: `brief_summary`
* Eligibility Criteria:
    * Inclusion Criteria: All `eligibility.unstructured.description` values where `eligibility.unstructured.inclusion_indicator` is true.
    * Exclusion Criteria: All `eligibility.unstructured.description` values where `eligibility.unstructured.inclusion_indicator` is not true. (This is not the same as `False`!!!)
* Trial Objectives and Outlines: `detail_description`
* Lead Organization: `lead_org` and `principal_investigator`
* Locations & Contacts: `sites` structure (with middle tier processing)
