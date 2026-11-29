

1. You accidentally committed code to the wrong branch. What would you do?
Answer

"If the commit has not been pushed, I would move the commit to the correct branch using a soft reset. This keeps my changes intact while removing the commit from the wrong branch.

If the commit has already been pushed, I would avoid rewriting shared history. Instead, I would use cherry-pick to move the commit to the correct branch and revert it from the wrong branch."

Commands

Not pushed:

git reset --soft HEAD~1
git checkout correct-branch
git commit -m "Moved commit to correct branch"


Already pushed:

git checkout correct-branch
git cherry-pick <commit-id>

git checkout wrong-branch
git revert <commit-id>

2. You pushed a bug to production. How would you fix it?
Answer

"My priority would be restoring the application quickly. I would use git revert because it creates a new commit that safely undoes the bad changes without rewriting history."

Commands
git log --oneline

git revert <commit-id>

git push origin main

3. Your feature branch is several weeks old. How would you sync with the latest changes?
Answer

"I would first pull the latest changes from the main branch. Depending on the team's strategy, I would either merge or rebase."

Commands

Merge Approach

git checkout feature-branch
git fetch origin
git merge origin/main


Rebase Approach

git checkout feature-branch
git fetch origin
git rebase origin/main

4. You are in the middle of development and a production issue comes in.
Answer

"I would temporarily save my work using Git Stash, fix the production issue, and then continue my development."

Commands
git stash

git checkout main

# Fix production issue

git commit -m "Production fix"

git checkout feature-branch

git stash pop

5. You accidentally deleted a branch. How do you recover it?
Answer

"I would use Git Reflog to identify the commit where the branch existed and create the branch again."

Reflog maintains a history of HEAD and branch movements, which makes recovery possible

Commands
git reflog

git checkout -b recovered-branch <commit-id>

6. Another developer force-pushed to the branch. What would you do?
Answer

"First I would fetch the latest changes and understand what happened. If my local changes are not required, I can reset my branch. Otherwise, I would preserve them and rebase them."

Commands
git fetch origin

git reset --hard origin/main


or

git fetch origin
git rebase origin/main

7. How do you resolve merge conflicts?
Answer

"When Git cannot automatically merge changes, I manually review both versions, keep the correct code, test it, and complete the merge process."

Commands
git merge feature-branch


Resolve conflicts manually.

git add .

git commit

8. Team member wants only one commit from your branch.
Answer

"I would use Cherry-Pick because it allows moving only a specific commit without merging the entire branch."

Commands
git cherry-pick <commit-id>

9. Sensitive credentials were accidentally pushed to GitHub.
Answer

"My first action would be revoking the exposed credentials. Then I would remove them from the repository and rewrite history if required."

Commands

Remove secrets:

git rm config.properties


Rewrite history (example):

git filter-branch


Push cleaned history:

git push --force

10. You have five commits and want one clean commit in the PR.
Answer

"I would use interactive rebase and squash the commits to maintain a clean commit history."

Commands
git rebase -i HEAD~5


Then change:

pick
squash
squash
squash
squash

11. You forgot a file in the last commit.
Answer

"If the commit hasn't been pushed, I would amend the previous commit."

Commands
git add missing-file.txt

git commit --amend

12. How would you identify who changed a specific line of code?
Answer

"I would use Git Blame to find the author and commit responsible for that line."

Commands
git blame file.java


or

git log -p file.java

13. Deployment failed after a release. How would Git help?
Answer

"I would compare recent commits and identify what changed between the last working version and the failed deployment."

Commands
git log --oneline

git show <commit-id>

git diff <good-commit> <bad-commit>

14. How would you release a hotfix while a large feature is in progress?
Answer

"I would create a hotfix branch from the production branch, deploy the fix, and merge it back into the development branch."

Commands
git checkout main

git checkout -b hotfix


After fix:

git commit -m "Hotfix"

git checkout main
git merge hotfix

git checkout develop
git merge hotfix

15. How would you find the exact commit that introduced a bug?
Answer

"I would use Git Bisect. It performs a binary search through commits and quickly identifies the problematic commit."

Commands
git bisect start

git bisect bad

git bisect good <good-commit>


During analysis:

git bisect good


or

git bisect bad


Reset when finished:

git bisect reset

16. Someone asks you to remove the last commit but keep the code changes.
Answer

"I would use a soft reset. The commit is removed, but the changes remain staged."

Commands
git reset --soft HEAD~1

17. Someone asks you to remove the last commit and discard all changes.
Answer

"I would use a hard reset because it removes both the commit and the associated changes."

Commands
git reset --hard HEAD~1

18. A deleted file needs to be restored. How would you do it?
Answer

"I would find the commit where the file existed and restore it from that commit."

Commands
git log --all -- file.txt


Restore file:

git checkout <commit-id> -- file.txt

19. How do you compare your branch before raising a PR?
Answer

"Before creating a pull request, I compare commits and code differences against the target branch."

Commands
git diff main..feature-branch

git log main..feature-branch

20. CI/CD pipeline failed after your commit. What would you do?
Answer

"I would inspect the latest commit, compare changes, check logs, and if necessary use Git Bisect to locate the issue."

Commands
git log

git show <commit-id>

git diff

git bisect start

Most Frequently Asked Git Commands in Interviews
git clone
git init
git status
git add .
git commit -m ""
git push
git pull
git fetch
git branch
git switch
git checkout
git merge
git rebase
git stash
git stash pop
git cherry-pick
git revert
git reset
git reflog
git blame
git diff
git log
git bisect
