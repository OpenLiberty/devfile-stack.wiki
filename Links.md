## OUR REPOS
* https://github.com/OpenLiberty/application-stack
* https://github.com/OpenLiberty/application-stack-intro
  * When updating 'main', remember the CP4A KCtr points to the 'kctr' branch..we may or may want to merge a given change there too
* https://github.com/OpenLiberty/application-stack-samples
* https://github.com/OpenLiberty/application-stack-starters
* https://github.com/OpenLiberty/application-stack-gradle  (Haven't gotten around to requesting another repo just yet) 
* https://github.com/mezarin/application-stack-devfile-samples  (EAR-based packaging examples)

### RELATED REPOS
* https://github.com/openshift/odo
* https://github.com/odo-devfiles/registry/
  * Main Devfile registry we contribute to Travis test has OL-specific path

### FURTHER READING
* For a lot more detail on the odo commands, check out:  http://odo.dev

### DESIGN
* [odo contributors meetings](https://docs.google.com/document/d/127JAIs5NJze9W5yVOpULgnD-2HXuGZu1x6_LXGd8keY)
* [Initial odo design](https://docs.google.com/document/d/16OUCIvuoTPuJfqS32RLNDgJS1ZJ-sY3NDR9ZMP6wQH4)
* [odo deploy proposal](https://github.com/openshift/odo/blob/master/docs/proposals/odo-deploy.md)
* [devfile outer loop proposal](https://github.com/devfile/api/issues/49)

### KEY PAST ISSUES
* Implement container endpoints: https://github.com/openshift/odo/issues/3515

### KEY OPEN ISSUES/PRS
* odo devfile rewrite loses unknown props:https://github.com/openshift/odo/issues/3968
* writing devfile on `odo url create` with existing endpoint: https://github.com/openshift/odo/issues/3923

* `odo link` broken:  https://github.com/openshift/odo/issues/3973
* sparseCheckout broken:  https://github.com/openshift/odo/issues/3933
* deploy:  https://github.com/openshift/odo/pull/3478/files

### OTHER
* Maven with HTTPS:   https://kabanero.io/guides/nexus-repository-integration-with-appsody/#creating-an-application-stack-that-pulls-from-a-npm-proxy