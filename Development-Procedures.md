The following page breaks down the procedures to follow for the development of the ADMU JTA Website. If you're a developer, you're on the right page.

At the beginning of each sprint, officially beginning on May 21, 2018, you will be assigned a feature story from the [UXSociety Trello board](https://trello.com/b/mDttqwhO/uxsociety).

## Branches used

It is important to understand which branches you can work on. In essence, you will never directly be working on the `dev` or `master` branches, as you will be creating feature story branches that will be merged onto the `dev` branch once the feature has been developed. Branches are organized in the following way:

| branch name | description | quality bar |
| ----------- | ----------- | ----------- |
| master      | testing branch | deployed to netlify CI for testing |
| dev         | current development branch | commits organized by feature stories merged from other branches |

## Starting A New Feature Story

- Make sure your local `dev` and `master` branches are up-to-date
  - Check that both branches are clean with no pending changes: `git status`
  - If clean, then pull remote branches: `git pull origin <branch>`
- Create a new branch from `dev`: `git branch <new-branch>`
- Switch into your new branch and start developing: `git checkout <new-branch>`

## Wrapping Up A Feature Story

- Issue a Pull Request in GitHub and make sure it is set to merge to `dev`
- After your feature story has been reviewed and approved, schedule deployment with the project manager
- When ready to deploy, make sure your local `dev` and `master` branches are up-to-date. (`git status` and `git pull` commands)
- Merge your branch in the Pull Request
- Checkout your local `dev` branch and pull your latest merge
- Checkout your local `master` branch and merge `dev` into it: `git merge dev`
- Push your local `master` branch to the repo: `git push origin master`
- Delete your branch in the Pull Request
- Delete your local branch: `git branch -D <new-branch>`

## Reviewing A Pull Request

- Check code for logic, readability, and that it follows best-practices
- Pull the branch and run it locally to make sure it works and doesn't break something else
- Comment, Approve, or Request changes to the Pull Request