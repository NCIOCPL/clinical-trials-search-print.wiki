## Prerequisites

- The `web.config` references `localConfig\connectionStrings.config`. This file is not included in source control (because passwords) and must be provided.  (Annoyingly, no error is logged if the file is not present.)
- The `web.config` reference the `ClinicalTrialsAPIKey` environment variable.  This environment variable must be set to contain a valid API key.