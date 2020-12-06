# Integration Testing using docker-compose

Writing automated tests is an essencial part of the developer job but is not unusual to find codebases with little or no test coverage. Comparing with unit tests, the integration tests brings even more challenges as get same results running in different OSs (different developer machines and CI pipelines). 

## What are Integration Tests?

In this article we are considering integration tests as a specialized type of automated tests which software functionality are combined and tested as a group. Integration tests (also called as service tests) are at the middle of the test pyramid and their purpose is to verify that separately develop modules work together properly.

## Integration tests in .NET 5

The framework makes available nice possibilities in terms of integration tests. One of them is [EF Core In-Memory](https://docs.microsoft.com/en-us/ef/core/providers/in-memory/?tabs=dotnet-core-cli) which is a very good option and fits in different scenarios but doesn't reproduce exactly a database behavior. So if you're searching for an approach to use with different ORM's ([Entity Framework](https://docs.microsoft.com/en-us/ef/), [nhibernate](https://nhibernate.info/), [Dapper](https://stackexchange.github.io/Dapper/), etc.) or an approach that will bring to you different possibilities (as up an environment as code), we think `docker-compose` with integration tests approach will be very useful to you.

## Using docker and docker-compose

We choose a TimeSheet application as example to the present article. In that application, the employee of a fictional company will launch worked hours along the week. The api layers are divided by folders and there are only two `.csproj` files, one for api and other for tests.
The `docker-compose` file could go up three containers: `timesheets-api`, `sql-server-database` and `integration-tests`. The first and third one are the same image (`dotnet/sdk:5.0`), `timesheets-api` to run the api inside the container and the `integration-tests` to go up, run tests and get down. Lastly, the `sql-server-database`, as the name says, works as the containerized database to run the api pointing to the database (environment as code), or as a test database, the image is a sql server (`mssql/server`). Bellow, important applications settings files, first the `appsettings.json`:

```json
{
  "ConnectionStrings": {
    "TimeSheetContext": "Data Source=localhost; Initial Catalog=TimeSheets; User Id=sa; Password=1AvenueCodePassword*"
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft": "Warning",
      "Microsoft.Hosting.Lifetime": "Information"
    }
  },
  "AllowedHosts": "*"
}
```
as you can see, our application gonna point to localhost database when running locally, so we need to configure the database service in `docker-file` to expose the `1433` port and bind it in the host's same port:

```yml
version: "3.4"
services:
  timesheets-api:
    container_name: timesheets-api
    image: mcr.microsoft.com/dotnet/sdk:5.0
    environment:
      - ConnectionStrings__TimeSheetContext=Data Source=sql-server-database; Initial Catalog=TimeSheets; User Id=sa; Password=1AvenueCodePassword*
    volumes:
      - ./Timesheets:/api
    working_dir: /api
    depends_on:
      - sql-server-database
    command: "dotnet run"
    ports:
      - "8001:8081"
  sql-server-database:
    container_name: sql-server-database
    image: mcr.microsoft.com/mssql/server
    environment:
      SA_PASSWORD: 1AvenueCodePassword*
      ACCEPT_EULA: "Y"
    ports:
      - "1433:1433"
  integration-tests:
    container_name: integration-tests
    image: mcr.microsoft.com/dotnet/sdk:5.0
    environment:
      - ConnectionStrings__TimeSheetContext=Data Source=sql-server-database; Initial Catalog=TimeSheets; User Id=sa; Password=1AvenueCodePassword*
    volumes:
      - .:/src
      - ../test:/test
    working_dir: /src
    command:
      [
        "./Scripts/wait-for-it.sh",
        "sql-server-database:1433",
        "--",
        "dotnet",
        "test",
        "../test/Timesheets.Tests.csproj"
      ]
    depends_on:
      - sql-server-database
```
besides that, it's important to override the connection string to work on [containers network](https://docs.docker.com/network/), that was done in environment step of `integration-tests` and `timesheets-api`. We chose an approach that doesn't use only one `appsettings.json` and many overrides. That approach helps developers to stop spread `appsettings.json` along the code (which we consider a code smell) and even if the developer choose to use different `.env` files in `docker-compose` environment step, they are going to be centralized in the same place in the folder's hierarchy.

So, to run the project locally, to debug in you favorite IDE for example, you only need to up sql server: `docker-compose up -d sql-server-database`. Otherwise, if you want to run as an environment as code approach, run in your bash: `docker-compose up -d timesheets-api`, that command will initialize the database (SqlServer) and the api on docker. Finally, if you want to run the integration tests, then run this command: 'docker-compose up integration-tests', that command will up the .net 5.0 and sql server images, will run tests and in the end will down them.

## Setting up the CI

We are using the Github Actions to run the tests when any PR or modification at the `master` branch is done.

To setup the workflow create a new file in the `.github/workflows` named `integration-tests.yml`

```yml
name: Tests

# Run this workflow every time a new commit pushed to your master branch or a PR is created
on:
  push:
    branches: [ master ]
  pull_request:
    branches: [ master ]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v2
      - name: Execute tests
        working-directory: ./src
        run: docker-compose up --exit-code-from integration-tests integration-tests
```

This action starts the integration-tests container with all dependences. The argument `--exit-code-from` uses the exit code of the selected service container as the result of the action.

When the file is committed to the github repository the action will be available to be trigged at every commit to the master branch or when a PR to the master branch is created.

To see the see the workflow results click **Actions**.

![Viewing your workflow results](https://raw.githubusercontent.com/luizhlelis/dotnet-docker-integration-test/master/docs/wiki-images/show-actions.png)

It also possible to expand the logs to see the details. If a test fail we can take a look at the results to troubleshoot.

![Detailed Tests results](https://raw.githubusercontent.com/luizhlelis/dotnet-docker-integration-test/master/docs/wiki-images/tests-results.png)

## Conclusion

## References

* https://martinfowler.com/bliki/IntegrationTest.html
* https://engsoftmoderna.info/