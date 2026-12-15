---
title: How to create merge Pull Requests active branches
aliases:
  - /maintainers-guide/creating-merge-pull-requests/
---
# Creating merge Pull Requests for all active branches

## What it is
We need to progress on the next minor/major version and the maintained patch version. 

## Merge Pull Request

Here is the explanation of how you should create your merge pull request (from the `1.7.8.x` to `8.0.x` branch in this example):

- Clone the repository locally
- You’ll need to checkout/create branches for both your source branch and your target branch, or update them if you already have them locally
  - `git checkout -b 1.7.8.x origin/1.7.8.x && git checkout -b 8.0.x origin/8.0.x`
  - `git checkout 1.7.8.x && git pull && git checkout 8.0.x && git pull`
- Once both the required branches are fetched locally and up to date you can create your merge branch (recommended) and merge the source branch in your target branch
  - `git checkout 8.0.x && git checkout -b merge-178-80 && git merge 1.7.8.x`
- At this point, you may have some conflicts that you will need to fix before you can commit them. Finally, you’ll have to push your merge branch to your fork repository.
  - `git push fork merge-178-80 -u`
- ⚠️ About `docs/CHANGELOG.txt` on `8.0.x` branch, you don’t have to retrieve the changes from `1.7.8.x` branch.
- You can now create the Pull Request on GitHub, one important detail in the description table you must **use ME as the category**
- Usually, these Merge pull requests are performed frequently to keep them as small as possible, if we respect this frequency the content shouldn’t be too important and we have a few risks that they can create some unexpected side effects. So most of the time we don’t need functional QA on those PRs. But of course, the PR’s CI must be fully green and you should run the automatic campaign test on your merge PR (see the section below).

## Running automatic tests on a Pull Request

In some cases to help the QA team or to allow the validation of a PR more quickly, you may need to run the automatic test for a specific PR. Lucky for us we have a very convenient tool that allows doing this, so let’s say you need to validate a PR with ID number #12345:

- The tool is the **UI tests campaigns** workflow of the core repository: it runs from your own fork of PrestaShop (for example [https://github.com/jolelievre/PrestaShop](https://github.com/jolelievre/PrestaShop)), with the GitHub runners of your account
- Make sure the `develop` branch of your fork is up to date by syncing it, the workflow is not listed otherwise
- Go to your fork repository and then go to **Actions** and select **UI tests campaigns** workflow
- You can now launch a manual workflow by clicking on **Run workflow** where you need to specify a few parameters:
  - **Pull request to test**: The id of the PR you wish to test (in our example `12345`). For your own PR you can leave it empty and select the branch of the PR in **Use workflow from** instead
  - **Database**: `mysql` or `mariadb`, a PR is validated with one run for each (`8.2.x` is tested with MySQL only)
  - **PHP version**: select the one you need or keep the default value
- The PR is always merged into its target branch before the tests: there is nothing to select for this, merge Pull Requests and regular contributions are tested the same way
- The same can be done from the command line, see the [README of the UI tests](https://github.com/PrestaShop/PrestaShop/blob/develop/tests/UI/README.md#how-to-run-the-campaigns-on-github)
- Now you can let the workflow run, it is strongly advised to copy the URL to your created run and post it as a comment in the related PR because it’s hard to tell runs apart from your list so it will save time for everyone.
- You can now wait for the workflow to run. Be aware that some tests may be failing but you should **always compare them to the nightly run reports** [https://nightly.prestashop.com/](https://nightly.prestashop.com/) Because some branches may be in an unstable state during development, it doesn’t necessarily mean that your PR has introduced a bug, the bug may have already present. In case of doubts always ask for the QA team’s opinion.
