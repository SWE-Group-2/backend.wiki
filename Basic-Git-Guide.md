## Why Branch?
Generally when implementing a new feature, you will want to create a new branch for it. This will allow you to make changes without affecting the (hopefully) working/stable code in the main branch and prevent new changes that are accepted into the main branch from affecting your work.
## Creating a New Branch
Can be done graphically using your IDE or in terminal you would run
```shell
git checkout -b new-branch-name
```
assuming of course you are on the `main` branch and have pulled the latest changes. For naming conventions, basic idea: descriptive and concise. For something fancier see [here](https://medium.com/@abhay.pixolo/naming-conventions-for-git-branches-a-cheatsheet-8549feca2534).
## Commits
Good practice to keep commits (reasonably) small. For example, suppose you have made changes to three files
1. `user_api.py`: added a login method to user 
2. `README.md`: added how to run code to readme
3. `config.py`: fixed a typo that stopped code from running

Ideally these would be three different commits. 
```bash
git add config.py
git commit -m "fix: typo that broke code"
git add user_api.py
git commit -m "feat: added login method"
git add README.md
git commit -m "chore: updated readme"
git push
```
As for commit name / description conventions, I use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/#summary) but that's just a preference, no need to unless you want to. Again short and descriptive within reason.
## Pull Requests (PR)
When you are done implementing the feature you would like, it's time to get ready to merge into main.
* Before opening the pull request, you should merge the main branch into your branch first and fix any merge conflicts (got scolded by Ajarn Piti for not doing this myself lmao). 
```
git checkout main
git pull
git checkout your-branch
git merge main
```
* Following the PR etiquette that Ajarn Piti went over in class, if required, provide an overview of what changes you made and why + any other important information or things you're worried about in the description of the PR.
* Request someone to review the PR. They will (hopefully) give constructive feedback or a LGTM.

If you want the team to see your progress, you can also open a *draft PR* -- a PR that cannot yet be merged but can be seen.