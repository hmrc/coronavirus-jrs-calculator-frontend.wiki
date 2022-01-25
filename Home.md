# Overview

This µservice is an external (public facing) frontend for the Coronavirus Job Retention Scheme Calculator. It is designed to be used by employers and individuals to help them calculate how much they are eligible to claim from the [Coronavirus Job Retention Scheme](https://github.com/hmrc/coronavirus-job-retention-scheme-frontend).

## Running the Service

The service has no dependent services so the easiest way to run the service locally is via the `run.sh` script at the root level of the application. This will start the the µservice at port `9264`, with the testOnly Routes as router. The service can also be found in the usual test environments.

No authorisation is required to access the live service. This can be found here:

[`https://www.tax.service.gov.uk/job-retention-scheme-calculator/start`](https://www.tax.service.gov.uk/job-retention-scheme-calculator/start)

## Test Packs

* The µService has Unit Tests (UT) and Integration Tests (IT) which can be run respectively using: `sbt test` and `sbt it:test`
* The µService has ScalaStyle for Static Analysis of code style and can be run using: `sbt scalastyle`
* The µService have Scoverage for Static Analysis of code coverage and can be run using: `sbt coverage test it:test coverageReport`
* [Journey Tests](https://github.com/hmrc/coronavirus-jrs-calculator-acceptance-tests)
* [Performance Tests](https://github.com/hmrc/coronavirus-jrs-calculator-performance-tests)

## Monitoring

There are Kibana and Grafana dashboards in the usual places. Links are not shared in fear of leaking internals via GitHub.