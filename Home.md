# Integration Testing using docker-compose

Writing automated tests is a essencial part of the developer job but is not unusual to find codebases with little or no test coverage. Integration tests brings has even more challenges than unit tests to run in every developer machine and CI pipeline with same results.

## What are Integration Tests?

We are calling integration tests a specialized type of automated tests which software functionality are combined and tested as a group. It has the goal of verify that separately develop modules work together properly.

## Presenting the project (change the name)

## Using docker and docker-compose

## Setting up the CI

We are using the Github Actions to run the tests when any PR or modification at the `master` branch is done.

To setup the workflow create a new file in the `.github/workflows` named `integration-tests.yml`

```yml
name: Tests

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