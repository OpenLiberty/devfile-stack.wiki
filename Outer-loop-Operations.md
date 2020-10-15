Outer-loop deployments are performed using a Dockerfile and deployment manifest defined in the project devfile like this:

```yaml
alpha.build-dockerfile: "https://raw.githubusercontent.com/OpenLiberty/application-stack/master/outer-loop/0.2/Dockerfile"
alpha.deployment-manifest: "https://raw.githubusercontent.com/OpenLiberty/application-stack/master/outer-loop/0.2/app-deploy.yaml"
```

Default artifacts are provided in the stack's devfile, but can be customized to perform any deployment operations required. Check out [this guide](https://github.com/OpenLiberty/application-stack/wiki/Deploy-an-Application-with-Metrics-Monitoring) for how to use custom outer-loop artifacts for deploying your app with a service monitor. 

### ODO Deploy

> NOTE!!! This is currently included in PR https://github.com/openshift/odo/pull/3478. To use this support, the remote PR branch must be built locally.

To deploy your application using odo, issue the following command from your project root directory:

```shell
odo deploy
```


