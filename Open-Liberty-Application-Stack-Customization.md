This sample shows how to customize the default Open Liberty Stack to meet your Java and/or Open Liberty version requirements.


## Procedure

### Building a Custom Open Liberty Application Stack Base Image

1. Clone the Open Liberty Application Stack repository.

```
git clone https://github.com/OpenLiberty/application-stack.git
```

2. Go into the application-stack directory.

```
cd application-stack
```

3. Persist your customization.

There are different ways to persist your customization. Here, we explore the option of persisting the customized Open Liberty application stack in a branch off of your cloned Open Liberty application stack main branch, and the generated artifacts are stored in a git release.

- Create a branch.

```
git checkout -b custom-stack-ol21006-java15
```

4. Customize the Open Liberty application stack base image.

- Review build.sh.

Review the default customization variable values defined in build.sh as they may already match your target values.

The following customization variables are provided:

**OL_RUNTIME_VERSION**: The custom open liberty version you intend to use.

**BASE_OS_IMAGE**: The custom adoptopenjdk **UBI** image you intend to use as base to build your custom Open Liberty application stack image. Adoptopenjdk **UBI** images can be found [here](https://hub.docker.com/u/adoptopenjdk).

**OL_UBI_IMAGE**: The custom **UBI** Open Liberty image matching your choice of Open Liberty driver and Java versions. This image is used for outer loop application deployment. Open Liberty images can be found [here](https://hub.docker.com/r/openliberty/open-liberty).

**STACK_IMAGE-MAVEN**: The custom Open Liberty base maven image name you will be creating next. This image is used for outer loop application deployment.

**STACK_IMAGE_GRADLE**: The custom Open Liberty base gradle image name you will be creating next. This image is used for outer loop application deployment.

**OUTERLOOP_DOCKERFILE_MAVEN_LOC**: The remote URL path where the maven based outer-loop Dockerfile will be persisted. This location is used for outer loop application deployment within devfile.yaml.

**OUTERLOOP_DOCKERFILE_GRADLE_LOC**: The remote URL path where the gradle based outer-loop Dockerfile will be persisted. This location is used for outer loop application deployment within devfile.yaml.

**Note:**

For the purpose of this example, the outer loop Dockerfiles will be persisted into repository releases. Therefore, the value of OUTERLOOP_DOCKERFILE_MAVEN_LOC will look like this: `https://<your-git-repo-path>/application-stack/releases/download/<your-expected-maven-release-name>/Dockerfile`. Where `<your-expected-release-name>`. Similarly, the value of OUTERLOOP_DOCKERFILE_MAVEN_LOC will look like this: `https://<your-git-repo-path>/application-stack/releases/download/<your-expected-gradle-release-name>/Dockerfile`. 
Where `<your-expected-maven-release-name>` and `<your-expected-gradle-release-name>` are the names of the releases you will create later on to persist your customization artifacts. Save the names.

Save STACK_IMAGE name you chose. It will also be used later on.

- Run build.sh.

You can run build.sh with the target customization values as inputs or you can update the build.sh script itself if you intend to persist the customization values and run the script with no inputs. For the purpose of this example, we will update the script.

**Examples:**

- Using customization arguments:

```
BASE_OS_IMAGE=adoptopenjdk/openjdk15-openj9:ubi \
OL_RUNTIME_VERSION=21.0.0.6 \
OL_UBI_IMAGE=openliberty/open-liberty:21.0.0.6-full-java15-openj9-ubi \
STACK_IMAGE_MAVEN=<my-repo>/<image-maven>:<tag> \
STACK_IMAGE_GRADLE=<my-repo>/<image-gradle>:<tag> \
OUTERLOOP_DOCKERFILE_MAVEN_LOC=https://<your-git-repo-path>/application-stack/releases/download/custom-maven-ol21006-java15/Dockerfile \
OUTERLOOP_DOCKERFILE_GRADLE_LOC=https://<your-git-repo-path>/application-stack/releases/download/custom-gradle-ol21006-java15/Dockerfile \
./build.sh
```

- Updating default values in build.sh:

```
vi build.sh
```
```
...
BASE_OS_IMAGE="${BASE_OS_IMAGE:-adoptopenjdk/openjdk15-openj9:ubi}"
OL_RUNTIME_VERSION="${OL_RUNTIME_VERSION:-21.0.0.6}"
OL_UBI_IMAGE="${OL_UBI_IMAGE:-openliberty/open-liberty:21.0.0.6-full-java15-openj9-ubi}"
STACK_IMAGE_MAVEN="${STACK_IMAGE_MAVEN:-<my-repo>/<image-maven>:<tag>}"
STACK_IMAGE_GRADLE="${STACK_IMAGE_GRADLE:-<my-repo>/<image-gradle>:<tag>}"
OUTERLOOP_DOCKERFILE_MAVEN_LOC="${OUTERLOOP_DOCKERFILE_MAVEN_LOC:-https://<your-git-repo-path>/application-stack/releases/download/custom-maven-ol21006-java15/Dockerfile}"
OUTERLOOP_DOCKERFILE_GRADLE_LOC="${OUTERLOOP_DOCKERFILE_GRADLE_LOC:-https://<your-git-repo-path>/application-stack/releases/download/custom-gradle-ol21006-java15/Dockerfile}"
...
```
```
./build.sh
```

The build.sh script will produce a set of artifacts with your target customization values. The artifacts are located in a directory called: **generated**. This directory is an output directory and not part of the application-stack repository content.

5. Consider updating the source and target compatibility entries in the build configuration files for both Maven and Gradle.

Maven:
```
vi stackimage/priming-app/pom.xml
```
```
Update:

<maven.compiler.target>15</maven.compiler.target>
<maven.compiler.source>15</maven.compiler.source>
```

Gradle:

```
vi stackimage/priming-app/build.gradle
```
```
Update:

sourceCompatibility = 15
targetCompatibility = 15
```

6. Build your customized Open Liberty application stack base images.

Maven:

```
docker build -t <value of STACK_IMAGE_MAVEN in build.sh> -f generated/stackimage/maven/Dockerfile stackimage
```

Gradle:

```
docker build -t <value of STACK_IMAGE_GRADLE in build.sh> -f generated/stackimage/gradle/Dockerfile stackimage
```

7. Push your custom OpenLiberty application stack images to an accessible repository.

Maven:

```
docker push <value of STACK_IMAGE_MAVEN in build.sh>
```

Gradle:

```
docker push <value of STACK_IMAGE_GRADLE in build.sh>
```

8. Persist your customized Open Liberty application stack.

- Add, commit, and push the updates to the branch created for this customization.
  
Example:

```
git add <files>
git commit -m 'Customized OL Stack using Java 15 with OpenJ9 and OpenLiberty 21.0.0.6'
git push
```

- Create git releases.

For the purpose of this example, we will store the maven and gradle artifacts separately in two different releases.


Maven release `custom-maven-ol21006-java15` (`<your-expected-maven-release-name>`):

```
Upload the following assets:

- generated/devfiles/maven/devfile.yaml
- generated/outer-loop/maven/Dockerfile
```

Gradle release `custom-gradle-ol21006-java15` (`<your-expected-gradle-release-name>`):

```
Upload the following assets:

- generated/devfiles/gradle/devfile.yaml
- generated/outer-loop/gradle/Dockerfile
```

At this point you are done customizing the stack.

A customized Open Liberty application stack sample branch can be found [here](https://github.com/mezarin/application-stack/tree/custom-stack-ol21006-java15).

### Running an Application Using the Customized Stack

The following steps show how to deploy your application using the Open Liberty application stack that you just customized.

1. Login to your Kubernetes cluster.

```
oc login https://<your_cluster_hostname> -u <username> -p <password>
```

2. Deploy your application for inner loop development.

```
If your application supports both Maven and Gradle, you can validate both by executing the steps below twice. Follow either the Maven or Gradle instructions below for each iteration.
```

- Clone your application repository.

For this example, we will use the Open Liberty application stack intro located [here](https://github.com/OpenLiberty/application-stack-intro). It supports both Maven and Gradle.

```
git clone https://github.com/OpenLiberty/application-stack-intro.git
```

- `cd` into the `application-stack-intro` directory

```
cd application-stack-intro
```

- Consider updating the source and target compatibility entries in the build configuration file.

Maven:
```
vi pom.xml
```
```
Update:

<maven.compiler.target>15</maven.compiler.target>
<maven.compiler.source>15</maven.compiler.source>
```

Gradle (build.gradle)

```
vi build.gradle
```
```
Update:

sourceCompatibility = 15
targetCompatibility = 15
```

- Create the application component. This is done by using the custom application-stack devfile.yaml file that was uploaded to the release that was previously created.

Maven:

```
odo create mavenCustomizationSample --devfile https://<your-git-repo-path>/application-stack/releases/download/custom-maven-ol21006-java15/devfile.yaml
```
```
odo push 
```

Gradle:

```
odo create gradleCustomizationSample --devfile https://<your-git-repo-path>/application-stack/releases/download/custom-gradle-ol21006-java15/devfile.yaml
```
```
odo push 
```

3. Validate that the maven and gradle built applications were deployed successfully. 

```
odo url list
```

Maven:

```
Output:

Found the following URLs for component mavencustomizationsample
NAME     STATE      URL                                                                      PORT     SECURE     KIND
ep1      Pushed     http://ep1-mavencustomizationsample-test.apps.xxxxxxx.yy.zzz.aaa.com     9080     false      route
```

Open a browser using the shown HOST/PORT: `http://ep1-mavenCustomizationSample-custom.apps.xxxxxxx.yy.zzz.aaa.com/`. 
You should see a welcome page with the heading:

`Welcome to your Open Liberty Microservice built with Odo`

Gradle:

```
Output:

Found the following URLs for component gradleCustomizationSample
NAME     STATE      URL                                                                      PORT     SECURE     KIND
ep1      Pushed     http://ep1-gradleCustomizationSample-test.apps.xxxxxxx.yy.zzz.aaa.com     9080     false      route
```

Open a browser using the shown HOST/PORT: `http://ep1-gradleCustomizationSample-custom.apps.xxxxxxx.yy.zzz.aaa.com/`. 
You should see a welcome page with the heading:

`Welcome to your Open Liberty Microservice built with Odo`

