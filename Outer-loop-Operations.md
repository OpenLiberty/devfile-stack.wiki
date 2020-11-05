The stack provides a set of [opinionated outerloop artifacts](https://github.com/OpenLiberty/application-stack/tree/master/outer-loop) that can be used to build and deploy your application. These can also be customized to perform any deployment operations required. Check out [this guide](https://github.com/OpenLiberty/application-stack/wiki/Deploy-an-Application-with-Metrics-Monitoring) for how to use custom outer-loop artifacts for deploying your app with a service monitor. 

Basic outerloop workflow:

1. Download the default outerloop artifacts.

1. Build your application image using the default Dockerfile

1. Push your image to a remote repository

1. Edit the default app-deploy.yaml to point to your remote image

1. Use `kubectl` to apply your deployment to your cluster

