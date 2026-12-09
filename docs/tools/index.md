# Additional Tools

Our team (and others) are developing a number of applications to assist researchers with the practice of creating Psych-DS compliant datasets.

### [Online Validator](https://psych-ds.github.io/validator/)

With this browser-based validator tool, researchers can input their datasets and validate them client-side (so no data is uploaded). The validator UI will provide detailed feedback on the validity of the dataset, including any errors or warnings that need to be addressed.

### [Node Validator](https://www.npmjs.com/package/psychds-validator)

This core validator app, which the online version derives from, can be used as a CLI interface for validation or can be imported in any server-side node application. It is developed as a [Deno application](https://github.com/psych-ds/psychds-validator) and transformed into ESM/CJS compatible node modules and a bundled version for browsers. The majority of its validation criteria are derived dynamically from  the [Psych-DS schema model](https://github.com/psych-ds/psych-DS).

### [R Package (`psychds`)](https://psych-ds.github.io/psychds-r/)

The `psychds` R package wraps the same validation engine for R users. It provides an interactive Shiny dashboard along with helper functions for creating Psych-DS datasets, building and editing data dictionaries, validating a directory against the full specification, and exploring dataset contents. Install it from CRAN with `install.packages("psychds")`, or the development version from GitHub with `remotes::install_github("psych-ds/psychds-r")`. See the [package documentation](https://psych-ds.github.io/psychds-r/) and the [source repository](https://github.com/psych-ds/psychds-r) for details.

### [CEDAR Metadata Wizard](https://psych-ds.github.io/cedar-wizard-psychds/)

This browser-based tool, developed by [CEDAR](https://metadatacenter.org/), provides an easy interface for filling out metadata files. It automatically generates valid JSON-LD metadata files from your input. Note: your generated metadata file will appear under the tab "JSON-LD - Instance".


