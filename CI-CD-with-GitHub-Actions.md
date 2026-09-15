# Course :: CI/CD with GitHub Actions
* 2 days

## Outline
* Continuous Integration (CI) and Continuous Delivery (CD)
  * CI fundamental and benefit
  * CI principle and practices
  * Git branch strategies
    * Trunk-based development
    * Main and develop branch
    * Feature branch
  * Deployment strategies
    * Bigbang
    * Blue-green deployment
  * Build pipeline (Build -> Testing -> Packaging -> Deploy)
* Design your pipeline with Technology stacks
  * Design pipeline of Frontend with Angular
    * Build -> UI Testing -> Packaging -> Create PR (Pull Request) -> Deploy
  * Design pipeline of Backend with .Net Core and Azure (Database)
    * Build -> API Testing -> Frontend -> Create PR (Pull Request) -> Deploy
* Workshop :: build application with use case
  * Frontend
  * Backend
* Workshop :: create pipeline with GitHub Actions
  * Create workflow
  * Configure workflow triggers (branch, PR(Pull Request))
  * Add steps in workflow
    * Pull code
    * Build
    * Testing
    * Packaging
    * Deployment
  * Manage sensitive secrets
* Create Pipeline Validation and Quality Gates
  * Test end-to-end execution on a PR(Pull Request)
  * Configure Branch Protection Rules requiring the CI workflow to pass before merging into main
  * Set up email build failure notifications (more channels by use cases)


