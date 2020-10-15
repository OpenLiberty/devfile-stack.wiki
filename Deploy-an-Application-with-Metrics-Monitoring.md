When deploying an Open Liberty stack application to a cluster, a production ready image is built and deployed with the stack's default outerloop Dockerfile and app-deploy.yaml. Custom deployments can be done by simply changing the location of these files in the project's devfile.yaml:

```yaml
alpha.build-dockerfile: "https://raw.githubusercontent.com/OpenLiberty/application-stack/master/outer-loop/0.2/Dockerfile"
alpha.deployment-manifest: "https://raw.githubusercontent.com/OpenLiberty/application-stack/master/outer-loop/0.2/app-deploy.yaml"
``` 

This tutorial will show how you can customize your outerloop with a service monitor deployment for metrics monitoring by Prometheus using a sample Dockerfile and deployment manifest [here](https://github.com/awisniew90/sample-ol-stack-monitoring).

1. Log in to your cluster

1. Clone the application-stack intro project

    ```shell
    git clone https://github.com/OpenLiberty/application-stack-samples.git
    cd application-stack-intro
    ```

1. Initialize the project with the Open Liberty stack

    ```shell
    odo create java-openliberty my-component
    ```

1. Edit the devfile.yaml and change the location of the outerloop Dockerfile and app-deploy.yaml to the custom files

    ```yaml
    alpha.build-dockerfile: "https://raw.githubusercontent.com/awisniew90/sample-ol-stack-monitoring/main/Dockerfile"
    alpha.deployment-manifest: "https://raw.githubusercontent.com/awisniew90/sample-ol-stack-monitoring/main/app-deploy.yaml"
    ``` 

    * The custom Dockerfile adds a quick-start-security.xml file that uses env variables for username and password
    * The app-deploy.yaml sets these variables using a Secret named `mysecret` (created manually in the namespace) and creates a Service Monitor using the same username and password for authentication to the app's /metrics endpoint.

1. Create the Secret in the target namespace with the following template:

    ```yaml
    apiVersion: v1
    kind: Secret
    metadata:
      name: mysecret
      namespace: <target_namespace>
    type: Opaque
    stringData:
      username: <username>
      password: <password>
    ```

1. The deployed Service Monitor will have the label `monitoring=''`. Make sure Prometheus is configured to select this Service Monitor in the target namespace. This can be done by editing the yaml of the prometheus instance and adding:

    ```yaml
    serviceMonitorSelector:
      matchExpressions:
        - key: monitoring
        operator: Exists
    ```

    > Note: The Prometheus operator may need to be configured to watch multiple namespaces including the target namespace for your app deployment.

1. Deploy the application

    ```shell
    odo deploy
    ```

> Note!!! The `odo deploy` command is currently included in PR https://github.com/openshift/odo/pull/3478. To use this support, the remote PR > branch must be built locally. 

The Prometheus targets should now show the metrics endpoint of your deployment.  

