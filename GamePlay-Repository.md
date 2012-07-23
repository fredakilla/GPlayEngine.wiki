# Branches
The repository has 2 developer branches 'master' and 'next' branches. There is also a 'gh_pages' which is only used for doxygen api-docs.

## 'master' branch
This contains the latest stable release of the software that has been released.

## 'next' branch
This contains the next version of the branch we are working towards. This is the branch you will work of of.

# Github Developer Setup
To develop on a [issue/feature](https://github.com/blackberry/GamePlay/issues?milestone=&page=1&state=open) in a given [milestone](https://github.com/blackberry/GamePlay/issues/milestones) you must first setup your local fork.
Here are the steps to create your development environment from our 'next' branch for developement on the next release milestone:

1. Create your own developer fork.
Use the **Fork** button on the github website.

2. Checkout the 'next' branch:
`git checkout next`

3. Add 'upstream' remote:
`git remote add upstream https://github.com/blackberry/GamePlay.git`

## Pull from blackberry/GamePlay 'next'
To pull adhoc changes from the main blackberry/Gameplay 'next' branch:
`git pull upstream next`

## Submit your changes
Use the [Pull Request](https://github.com/blackberry/GamePlay/pull/new/next) page from the website. All submitted changes should be from your fork'ed next branch to the blackberry/GamePlay 'next' branch. 
 