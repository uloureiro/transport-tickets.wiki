Even though continuous integration is a requirement for this application, pointing out why to use it as a part of the development process may come in handy.

It is a fact that continuous integration is not mandatory to deliver software with quality but using the right tooling helps professional software development teams to deliver and adapt faster in an agile project.

> Continuous integration (CI) is a practice where a team of developers integrate their code early and often to the main branch or code repository. The goal is to reduce the risk of seeing "integration hell" by waiting for the end of a project or a sprint to merge the work of all developers.

Source: [Atlassian - How to get started with Continuous Integration](https://www.atlassian.com/continuous-delivery/continuous-integration/how-to-get-to-continuous-integration)

There are many advantages of using a continuous integration process and the following may be highlighted:
- Having a single source code repository is the source of the truth for everyone
- Automating code testing and linting sets a common bar in terms of codebase style and quality
- Each new feature completed can be promptly delivered
- The team and, subsequently the software, can respond faster to changes on the project's scope and/or requirements

It all starts with the product backlog item. The product backlog item usually is a feature to be implemented, but can also be a bug or a change request. It is a self-contained piece of work that holds all the necessary details about the work to be done. 

The team will work on two-week sprints. Each sprint will be planned individually and will have a set of backlog items to be worked on. The sprint backlog is the sprint goal.

The project will be managed through the Github Projects platform and the board containing the process’ steps and the product backlog can be found here: [Transport Tickets project](https://github.com/uloureiro/transport-tickets/projects/1).

Following the project’s board, the process is divided into the following steps:

* **To Do**: a ready to be done backlog for the current sprint
* **In development**: a backlog item that is currently under implementation
* **Under review**: once a pull request for the backlog item exists and a review was requested for it, the backlog item will move automatically to that phase (it can move back to development and forth to review depending on the review outcomes)
* **Ready to merge**: once the pull request gets an approval review, it is understood that it is ready to be merged into the main branch.
* **Ready to deploy**: the work is already merged but requires approval from stakeholders. A demo session will be done to show the results and get approval. Once it is approved, a release tag can be created, and then the release process can be triggered.
* **Done**: once the release process gets triggered and the new version of the application gets finally deployed, the backlog item will then get this status, meaning that all the previous phases were completed and the feature is in production.

The deployment orchestration process will be configured and executed using CircleCI (as explained in [Continuous delivery](https://github.com/uloureiro/transport-tickets/wiki/Continuous-delivery)).