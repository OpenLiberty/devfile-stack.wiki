The application-stack-intro app is a simple but complete JAX-RS sample app. It includes a basic REST API, integration tests, and the MicroProfile Config, Health, and Metrics features.

### Getting Started

1. Clone the application-stack-intro repository

    ```shell
    git clone git@github.com:OpenLiberty/devfile-stack-intro.git
    ```

    ```shell
    cd devfile-stack-intro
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

For more details on the application-stack-intro application, check out https://github.com/OpenLiberty/devfile-stack-intro