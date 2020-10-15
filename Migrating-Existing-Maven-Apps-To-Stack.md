## Initializing a project from an existing application

You can initialize an existing Maven application as a stack project. The following steps show how to do this using the Open Liberty [application-stack-intro sample application](https://github.com/OpenLiberty/application-stack-intro).

1. Clone the application-stack-intro repository

    ```shell
    git clone git@github.com:OpenLiberty/application-stack-intro.git
    cd application-stack-intro
    ```

1. Initialize the project with the java-openliberty stack

    ```shell
    odo create java-openliberty my-component
    ```

1. Push the sample application to OpenShift

    ```shell
    odo push
    ```
1. Wait for tests to complete

    ```shell
    odo log -f
    ```

For more details on the application-stack-intro application, check out https://github.com/OpenLiberty/application-stack-intro

## General Migration Tips
* Upgrade to a recent (v3.x) liberty-maven-plugin version, e.g. `io.openliberty.tools:liberty-maven-plugin:3.3-M4`
  * Note if you are migrating from an older, 2.x version of liberty-maven-plugin (the net.wasdev.wlp.maven.plugins:liberty-maven-plugin:2.x plugin) , you may want to review [these notes](https://github.com/OpenLiberty/ci.maven/releases/tag/liberty-maven-3.0/) to understand differences between the 2.x and the 3.x plugin versions.
* The idea is that the Devfile establishes the Open Liberty version installed rather than the POM.  This will work for simple cases but there are probably more unique, custom cases where the POM is written in a way that the override in the Devfile creates a conflict.

## Advanced/Custom Tips
* If you need to call extra goals and phases before calling dev mode, you can edit the Devfile command, (below adding "pre-integration-test):
```yaml
  - id: run
    exec:
      component: devruntime 
      commandLine: mvn -Dmaven.repo.local=/mvn/repository -Dliberty.runtime.version=20.0.0.9 -Ddebug=false -DhotTests=true -DcompileWait=3 pre-integration-test liberty:dev
```
* Certain goals that might be helpful in a full lifecycle build but you may wish to disable in dev mode.   There are several "skip" parameters in liberty-maven-plugin goals such as `-DskipLibertyPackage`, `-DskipTestServer`.  See [docs](https://github.com/OpenLiberty/ci.maven/tree/master/docs) for more info. 

## General Gotchas
* Make sure to add `/target` to .gitignore (or **.odoignore**) especially if you are using the project outside of odo and containers (using "native" 'mvn').   Otherwise the whole target liberty install will get copied into the container which will dramatically slow things down.

## Docker Build
* Account for deletion of quick-start-security.xml
* Docker build perfomed from **target** not **src** directory, could be different from other builds

## Migrating from appsody java-openliberty stack
1. remove parent POM
2. add project properties defined in parent into application POM properties directly, e.g.:
* plugin version properties
* ports (if used) 
* Java compiler configuration
3. If you are planning on using the Cloud Pak for Applications pipelines, you also need to remove **.appsody-config.yaml**. 

### Example migration from appsody

A project initialized via `appsody init java-openliberty` might need to be migrated to:

```xml
<project>

    <!-- Remove parent 
      <parent>
        <groupId>dev.appsody</groupId>
        <artifactId>java-openliberty</artifactId>
        <version>[0.2, 0.3)</version>
        <relativePath/>
      </parent>
     -->

     <!-- Add properties defined in parent POM -->
    <properties>
        <version.maven-war-plugin>3.2.2</version.maven-war-plugin>
        <version.dockerfile-maven-plugin>1.4.10</version.dockerfile-maven-plugin>
        <version.maven-surefire-plugin>3.0.0-M1</version.maven-surefire-plugin>
        <version.maven-failsafe-plugin>3.0.0-M1</version.maven-failsafe-plugin>
        <http.port>9080</http.port>
        <https.port>9443</https.port>
        <app.name>${project.artifactId}</app.name>
        <maven.compiler.source>1.8</maven.compiler.source>
        <maven.compiler.target>1.8</maven.compiler.target>
    </properties>
```

   