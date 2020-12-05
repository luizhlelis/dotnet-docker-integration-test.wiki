# Integration Testing using docker-compose

Writing automated tests is an essencial part of the developer job but is not unusual to find codebases with little or no test coverage. Comparing with unit tests, the integration tests brings even more challenges as get same results running in different OSs (different developer machines and CI pipelines). 

## What are Integration Tests?

In this article we are considering integration tests as a specialized type of automated tests which software functionality are combined and tested as a group. Integration tests (also called as service tests) are at the middle of the test pyramid and their purpose is to verify that separately develop modules work together properly.

## Integration tests in .NET 5

The framework makes available nice possibilities in terms of integration tests. One of them is [EF Core In-Memory](https://docs.microsoft.com/en-us/ef/core/providers/in-memory/?tabs=dotnet-core-cli)

## Using docker and docker-compose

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