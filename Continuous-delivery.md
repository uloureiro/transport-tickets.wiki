To support an agile development process, bringing quality and responsiveness to change altogether, this project will use continuous delivery practices and tools.

Being preceded by the continuous integration process explained in [Continuous integration](https://github.com/uloureiro/transport-tickets/wiki/Continuous-integration), an automatic deployment of a deliverable version of the software will be orchestrated through the [CircleCI](https://circleci.com/) platform. 

CircleCI is a well known CI/CD platform that offers useful and easily configurable build pipelines, code checks, and monitoring tools.

The delivery pipeline will be configured with at least the following checks:

* Pull request sanity check
  * Approval review
  * Merged to the main branch
  * Test suite passing for all tests
  * Test coverage not decreasing
  * No lint complaints
* Build checks
  * Build succeeds
  * Integration tests passing

Once everything is passing, the binaries will be auto-deployed on the respective service in the PaaS provider.