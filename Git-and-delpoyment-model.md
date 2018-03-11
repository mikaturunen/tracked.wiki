As this is a hobby hookey-boogey project, I'm not going to start configuring the full git flow process into an external service. As it is, I'm trying to keep it as simple as possible by using `Heroku pipelines` and promotional workflow on top of `master` branch.

## Branching and git use

* `master` is our default branch
* When doing a PR, open it against `master` with a branch named appropriately. For example: `hotfix/foo`, `feature/foo`. 
  * Features branches should always link to an issue and by the end of the feature, close the issue.
  * Hotfix branches are used to fix something urgent that has broken. Only be used for bug fixes.

## Deployment

* Heroku pipelines open application reviews from PR's and this way the PR's are live testable in separate environments
* Merges into `master` automatically can get deployed into heroku stage environment
* Once project owners have confirmed the stage works, they will promote the code into production through the pipeline promotion model in Heroku

### Issues

* This can potentially mean that if we are not careful, we can get broken code into `master``
* This is completely okay as we know this and this model keeps the dev work super simple and allows us move forward faster
* We will update the model into a more complex model if we need to