This page outlines the recommended development procedure for new developments to the GWpy package. These instructions are largely modelled on [those used for jQuery](//contribute.jquery.org/commits-and-pull-requests/).

In short, the procedures are

1. open a new issue on GitHub:
  - when you find a bug you would like to fix, or have an idea for some new functionality, please [open a new issue on GitHub](//github.com/gwpy/gwpy/issues/new) - this will allow us to discuss the changes before you start development,
- fork the GWpy repository:
  - always develop on a [fork](//help.github.com/articles/fork-a-repo) of the upstream GWpy repository,
- OR, update an existing fork:
  - make sure your fork is linked to the upstream repo: `git remote add upstream https://github.com/gwpy/gwpy.git`
  - then sync the master branch from the upstream repo to your fork: `git pull --rebase upstream master`
- create a new branch on your fork:
  - it is recommended to [develop on a branch](//github.com/blog/1377-create-and-delete-branches) made specifically for this development cycle - this leaves the `master` branch of your fork as a landing place for upstream changes from other developments,
- submit a pull request:
  - once all changes are tested and ready, please push your branch to your fork on GitHub.com, then [submit a pull request](//help.github.com/articles/using-pull-requests) - this will automatically trigger a build test on travis-ci.org, and will allow the changes to be reviewed before acceptance, modification request, or rejection
  - any subsequent commits you push to your development branch will automatically be added to the PR
  - you should [reference the original issue](//github.com/blog/1506-closing-issues-via-pull-requests) in your pull request, so it gets closed automatically when the PR is merged,
- delete your development branch:
  - if the PR is merged, GitHub will allow you to delete your development branch, keeping your fork clean for future work