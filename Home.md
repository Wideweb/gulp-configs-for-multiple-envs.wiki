## config.js
This file hold information about the following:

1. the source and destination paths for your build;
1. any environmental constants or variables used within your application (API hosts, etc.);
1. a run list to toggle which gulp plugins run in each environment;
1. an object containing all the options for each gulp plugin.

## Gulp tasks
* '**constants**' - Auto-generate the Constants File. Read in the constants object from the configuration and generate the code for the constants file.

## Run Your Build

* gulp build --env=development
* gulp build --env=staging
* gulp build --env=production