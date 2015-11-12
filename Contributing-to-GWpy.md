This page outlines the recommended development procedure for new developments to the GWpy package. These instructions are largely modelled on [those used for jQuery](//contribute.jquery.org/commits-and-pull-requests/).

In short, the procedures are

1. open a new issue on GitHub:
  - when you find a bug you would like to fix, or have an idea for some new functionality, please [open a new issue on GitHub](//github.com/gwpy/gwpy/issues/new) - this will allow us to discuss the changes before you start development,
- fork the GWpy repository:
  - always develop on a [fork](//help.github.com/articles/fork-a-repo) of the upstream GWpy repository,
- OR, update an existing fork:
  - make sure your fork is linked to the upstream repo: `git remote add upstream https://git.ligo.org/detchar/pre-O1-detchar-paper.git`
  - then sync the master branch from the upstream repo to your fork: `git pull --rebase upstream master`
- create a new branch on your fork:
  - it is recommended to [develop on a branch](//doc.gitlab.com/ee/workflow/forking_workflow.html#creating-a-fork) made specifically for this change - this leaves the `master` branch of your fork as a landing place for upstream changes from other developments,
- make some commits and `git push` them to your fork on git.ligo.org,
- submit a merge request:
  - once all changes are tested and ready, please push your branch to your fork on git.ligo.org, then create a merge request on //git.ligo.org/detchar/pre-O1-detchar-paper - this will allow the changes to be reviewed before acceptance, modification request, or rejection,
  - any subsequent commits you push to your development branch will automatically be added to the request
- delete your development branch:
  - if the request is merged, git.ligo.org will allow you to delete your development branch, keeping your fork clean for future work