The Clinical Trial Search Print service is a ASP.Net 4.x, classic framework application running on Microsoft's Internet Information Server.

## How this works.

The entry point for the CTS Print is the `CTSPrintRequestHandler`, an implementation of `IHttpHandler`. There are two main logic paths:

### Render and Save

If a POST request is received with a list of trials and the search criteria, `PrintRenderer::Render()` is called to render the print page. The rendered page is then persisted via `PrintCacheManager::Save()` and a string containing a GUID is returned to the caller.

Search criteria are received from the caller as a JSON object, following the structure of the [Clinical Trial Search application's Seach Configuration Object](https://github.com/NCIOCPL/clinical-trials-search-app/blob/develop/src/constants/index.js#L64-L108). All fields are optional.

The search criteria are converted to a printable form via the `SearchCriteriaFactory` and presented to the renderer as an instance of `SearchCriteria`. Drug and Intervention codes are looked up from the clinical trial API. Trial types are stored in a hard-coded list.

#### Trial Types

Known trial types appear in the list below. In order to provide compatabilty with future trial types, unknown trial types are returned unmodified.

Trial Type | Label
 -- | --
treatment|Treatment
other|Other
supportive_care|Supportive Care
diagnostic|Diagnostic
prevention|Prevention
basic_science|Basic Science
health_services_research|Health Services Research

### Retrieve a Page

If a GET request is received with a cached page GUID, `PrintCacheManager::GetPage()` is called to retrieve the page. If the retrieval attempt succeeds, the HTML page is returned to the caller.

## Error Handling

### Render and Save

If trial IDs are missing or invalid, an HTTP 400 status is returned.

The search criteria may be omitted or empty. If the search criteria are invalid (e.g. a Drug ID of "chicken") an HTTP 400 status is returned.

### Page Retrieval

If the cache ID is missing, an HTTP 400 status is returned.

If the cache ID is not found in the database, an HTTP 404 status is returned.

An invalid cache ID (e.g. "chicken" instead of a GUID) also results in an HTTP 404 status.

## Configuration

Configuration is stored in the `web.config` file. The intention is that the same configuration will be used across all tiers, removing the need for web.config transformations. Additonally, no sensitive information is to be stored in the web.config, allowing the configuration to be stored in a public source repository.

### Database Connection String

The per-environment database connection string is stored in `localConfig\connectionStrings.config`.  This file is excluded from version control and is referenced via the `configSource` attribute of the web.config's `connectionStrings` element.

### Clinical Trials API Key

The clinical trials API key is stored in an environment variable on the individual server. The name of the environment variable is stored in the `ClinicalTrialsAPIKey_VAR` property of the `clinicalTrialSearchAPI` configuration section.

## Classes

[[[/images/diagrams/ClassDiagram.png|Classes]]](images/diagrams/ClassDiagram.png)

### Business Objects

[[[/images/diagrams/BusinessObjects.png|Classes]]](images/diagramsBusinessObjects.png)
