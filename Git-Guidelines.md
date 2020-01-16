
## Branching model

Inspired by [this article](https://nvie.com/posts/a-successful-git-branching-model/) by Vincent Driessen we want to make sure that we have a clean tree state. To this date we do not have a `develop` branch, only `master`. 

When creating a branch make sure to follow those naming conventions:
- `feature/[ISSUE_NUMBER]_name_of_the_feature`
- `bugfix/[ISSUE_NUMBER]_name_of_the_fix`
- `hotfix/fix_name`

## Conventional Commits

Down the line we will introduce an automatic semantic versioning of the releases. To facilitate this we've adopted the [Conventional Commit](https://www.conventionalcommits.org) specs.
Make sure that at least one commit of your working branch reflects the changes you've made.
