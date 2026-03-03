# NodeJS RestAPI

This application will be structured using the N-layers approach

## Directory

```
database
 - a file which store all applications data

src - all source code

  - Entities - Object Mapping

  - Factories - instance generators

  - Repositories - data access

  - Routes - Endpoints mapping

  - Services - Communication Between Routes and Repositories (Business Logic)

  - Utils - Shared code

  - handler.js - communication between router and server

  - index.js - server instance

tests - all automated test suite

  - integration tests - testing on the user's point of view. It's also an E2E test because there is no app consuming it.

  - Unit tests - All tests that must run without any external dependencies such as Databases, external API or file systems

```
