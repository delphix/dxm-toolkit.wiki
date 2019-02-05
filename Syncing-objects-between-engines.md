## Sync overview

dxm-toolkit allows to export and import objects from Delphix Engine into file system using a synchronization API.
__dxmc sync export__ command exports objects using a binary format and together with set of depended objects and links to global objects. Version of exported objects is controlled by revision hash which is used then during an import process.

* __sync export__   exporting an object or object into defined path
* __sync load__     import an object from input file
* __sync list__     list syncable objects with revision hash

### Syncing masking job

Example of syncing job between two engines. Export is done from default engine, and import is using configured engine with alias 531

* export global objects (algorithms and domains) and masking jobs into files
```
  dxmc sync export --objecttype global_object --path /tmp/exporttest
  dxmc sync export --objecttype masking_job --path /tmp/exporttest
```
* create an application and an environment on the new engine
```
  dxmc application add --appname test --engine 531
  dxmc environment add --appname test --envname test --engine 531
```
* load global objects with force options to overwrite an existing build-in domains/algorithms and load masking job
```
  dxmc sync load --inputfile /tmp/exporttest/global.bin --target_envname test --engine 531 --force
  dxmc sync load --inputfile /tmp/exporttest/mask1.bin --target_envname test --engine 531
```

If database server, port, username or password are different for both Delphix Engines please update a connector details before starting
a job
```
 dxmc job start --jobname mask1 --engine 531
```
