Pinku backend will have the next structure:

Project/Repository
> Modules:
> * App - business logic
> * Core - Objects and DTO's
> * Mock - Mocks
> * Repository - Database and external services requests

Unit testing structure:

> Unit test
> * Preparing data
> * Mocks
> * Business logic
> * Verifying mocks
> * Asserts