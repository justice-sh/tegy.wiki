Description

The Services folder is home to all functions the app will need to connect to the cloud.
There are different files, all of which have their specific function.

## httpService.ts

This service is the base for all connections to the cloud.
It provides functions for writing and getting data from the cloud which all other services use.

## stateService.ts

This controls the read and write to the global state of the app, which looks like this:

#### loadState()
#### updateHeads()

## budgetService.ts


## itemService.ts


## batchService.ts


## logService.ts
