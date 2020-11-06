This sample shows how to customize the default Open Liberty Stack to meet your Java and/or Open Liberty version requirements.


## Procedure

### Build A Custom Open Liberty Application Stack Base Image

1. Clone the Open Liberty Application Stack repository.

```
git clone https://github.com/OpenLiberty/application-stack.git
```
```
cd application-stack
```

2. Setup to persist your customization.

There are different ways to persist your customization. Here we explore the option of persisting the customized Open Liberty application stack into a branch off of your cloned version the Open Liberty application stack.

- Create a branch.

```
git checkout -b customizedStack
```

- Push this branch.

```
git push
```

Pushing the branch now allows you get the remote URL path to outer-loop/Dockerfile file needed in the next step for outer loop deployments.


3. Customize the Open Liberty application stack base image.

Before you run the customization script, review the script's default values as it may already contain your target values. Next, run the build.sh script with your customization options. You can choose to pass the customization arguments to build.sh or if you want to persist your customization options you can set the default values in build.sh itself. For the purpose of this example, customization arguments are used.

```
BASE_OS_IMAGE=<UBI base image> \
OL_DRIVER_VERSION=<Open Liberty driver version> \
OL_UBI_IMAGE=<Open Liberty UBI image matching the OpenLiberty driver and java versions you chose> \
OL_APP_STACK_IMAGE=<Base java Open Liberty stack image name to be used when building the base stack> \
DEVFILE_DOCKERFILE_LOC=<The remote URL path to outer-loop/Dockerfile> \
./build.sh
```

**Where:**

OL_DRIVER_VERSION= The custom open liberty version you intend to use.

BASE_OS_IMAGE: The custom adoptopenjdk **UBI** image you intend to use as base to build your custom Open Liberty application stack image. Adoptopenjdk **UBI** images can be found [here](https://hub.docker.com/u/adoptopenjdk).

OL_UBI_IMAGE: The custom **UBI** Open Liberty image matching your choice of Open Liberty driver and Java versions. This image is used for outer loop application deployment. Open Liberty images can be found [here](https://hub.docker.com/r/openliberty/open-liberty).

OL_APP_STACK_IMAGE: The custom Open Liberty base image name you will be creating next. This image is used for outer loop application deployment.

DEVFILE_DOCKERFILE_LOC: The remote URL path where outer-loop/Dockerfile will be persisted. This location is used for outer loop application deployment within devfile.yaml. 

**Example:**

```
BASE_OS_IMAGE=adoptopenjdk/openjdk14-openj9:ubi \
OL_DRIVER_VERSION=20.0.0.9 \
OL_UBI_IMAGE=openliberty/open-liberty:20.0.0.9-kernel-java14-openj9-ubi \
OL_APP_STACK_IMAGE=myrepo/image:tag \
DEVFILE_DOCKERFILE_LOC=https://<path to your custom application-stack outter-loop/Dockerfile> \
./build.sh
```

4. Build your customized Open Liberty application stack base image.

```
cd stackimage
```
```
docker build -t myrepo/image:tag .
```

**Where:**
`myrepo/image:tag` is the java Open Liberty stack image name (OL_APP_STACK_IMAGE) you chose during artifact customization.


5. Push your custom OpenLiberty to an accessible repository.

```
docker push myrepo/image:tag
```

6. Persist your customized Open Liberty application stack.

Add, commit, and push the updates to the branch created for this customization.
  
Example:

```
git add .
git commit -m 'Customized OL Stack using Java 14 with OpenJ9 and OpenLiberty 20.0.0.9'
git push
```
A customized Open Liberty application stack sample branch can be found [here](https://github.com/mezarin/application-stack/tree/customizedStack).

### Deploy Your Application

The following steps show how to deploy your application using the Open Liberty application stack that you just customized.

1. Login to your Kubernetes cluster.

```
oc login https://<your_cluster_hostname> -u <username> -p <password>
```

2. Deploy your application for inner loop development.

- Clone your application repository. For this example, we will use the Open Liberty application sack intro located [here](https://github.com/OpenLiberty/application-stack-intro)

```
git clone https://github.com/OpenLiberty/application-stack-intro.git
```
```
cd application-stack-intro
```

- Consider whether or not to update or replace your pom.xml's `<maven.compiler.target>` and `<maven.compiler.source>` entries.
 
For the purpose of this documentation, we used java 14 and the application's pom.xml defines a maven-compiler-plugin version greater than 3.6; therefore, we can replace the maven compiler target and source entries with:

```
<maven.compiler.release>14</maven.compiler.release>
```

- Remove the existing devfile manifest. It will be replaced with the custom devfile when the new component is created next.

```
rm devfile.yaml
```

- Create a component using the custom application-stack/devfile.yaml.

```
odo create customizationSample --devfile /path/or/url/to/your/custom/application-stack/devfile.yaml
```

- Push of the application onto the cluster.

```
odo push 
```

3. Validate that the application was deployed successfully. 

```
oc get route -l app.kubernetes.io/instance=customizationsample

Sample output:

NAME                      HOST/PORT                                                     PATH   SERVICES              PORT   TERMINATION   WILDCARD
ep1-customizationsample   ep1-customizationsample-custom.apps.xxxxxxx.yy.zzz.aaa.com   /      customizationsample   9080                 None

```

Open a browser using the shown HOST/PORT: `http://ep1-customizationsample-custom.apps.xxxxxxx.yy.zzz.aaa.com/`. 
You should see a welcome page with the heading:

`Welcome to your Open Liberty Microservice built with Odo`