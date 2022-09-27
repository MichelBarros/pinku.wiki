Pinku backend will have the next structure:

Project/Repository
> Modules:
> * App - Business logic
>   * src
>     * docker
>     * java
>       * _**pakage-name**_
>         * config
>         * controller.web
>           * dto
>           * _**ExceptionHandlerClass**_
>           * _**ControllerClasses**_
>         * exception
>         * service
>         * _**MainClass**_
>     * resources
>       * bootstrap.yml
>   * test
>     * java
>       * _**pakage-name**_
>         * _**pakage-name**_
>           * _**TestClases**_
>     * resources
>       * application.yml
> * Core - Objects and DTO's
> * Mock - Mocks
> * Repository - Database and external services requests

Unit testing structure:

> Unit test
> * Preparing data
> * Mocks and stubs configuration
> * Business logic execution
> * Validatin mocks behaviour
> * Validating results