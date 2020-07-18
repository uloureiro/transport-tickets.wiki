In order to support an agile development process, bringing quality and responsiveness to change altogether, this project will use continuous delivery practices and tools.

All starts with the product backlog item. The product backlog item usually is a feature to be implemented, but can also be a bug or a change request.

The team will work on two weeks time boxed sprints. Each sprint will have its own planning and its own backlog to be worked on.

The project board containing the process’ steps and the product backlog can be found here: [Transport tickets project](https://github.com/uloureiro/transport-tickets/projects/1).

Following the project’s board, the process is divided on the following steps:

* **To Do**: a ready to be done backlog for the current sprint
* **In development**: a backlog item that is currently under implementation
* **Under review**: once a pull request for the backlog item exists and a review was requested for it, the backlog item will move automatically to that phase (it can move back to development and forth to review depending on the outcomes)
* **Ready to merge**: once the pull request gets an approval review, it is understood that it is ready to be merged into the main branch.
* **Ready to deploy**: the work is already merged but requires approval from stakeholders. A demo session will be done in order to show the results and get the approval. Once it is approved, a release tag can be created and then the release process can be triggered.
* **Done**: once the release process gets triggered and the new version of the application gets finally deployed, the backlog item will then get this status, meaning that all the previous phases were successfully completed and the feature is in production.

The deployment orchestration process will be configured and executed using CircleCI.




