# git-interview-questions-and-answers

## Git and GitHub Interview Questions

1. **What is Git?**  
   Git is a version control system that tracks changes to files and supports collaboration.  
   **Example:** Run `git init` to start tracking a project with Git.

2. **What is GitHub?**  
   GitHub is an online platform for hosting Git repositories and collaborating on code.  
   **Example:** Push a local Git repository to GitHub so teammates can access it.

3. **What is a repository?**  
   A repository contains a project's files and their version history.  
   **Example:** `git clone https://github.com/user/project.git` copies a repository to your computer.

4. **What is the difference between Git and GitHub?**  
   Git tracks version history; GitHub hosts Git repositories and provides collaboration tools.  
   **Example:** You can use Git locally without GitHub.

5. **What is a commit?**  
   A commit is a saved snapshot of changes in a repository.  
   **Example:** `git commit -m "Add login page"` records staged changes.

6. **What is the staging area?**  
   It is where you select changes to include in the next commit.  
   **Example:** `git add README.md` stages that file.

7. **What is a branch?**  
   A branch is an independent line of development.  
   **Example:** `git switch -c feature/search` creates and switches to a new branch.

8. **How do you check the status of your working directory?**  
   Use `git status` to see modified, staged, and untracked files.  
   **Example:** After editing `app.js`, `git status` shows it as modified.

9. **How do you view commit history?**  
   Use `git log`.  
   **Example:** `git log --oneline` shows a compact list of commits.

10. **What is the difference between `git fetch` and `git pull`?**  
	`git fetch` downloads remote changes without integrating them; `git pull` downloads and integrates them.  
	**Example:** Use `git fetch origin` to inspect updates before merging them.

11. **How do you send local commits to GitHub?**  
	Use `git push` to upload commits to a remote repository.  
	**Example:** `git push origin main` pushes your local `main` branch to `origin`.

12. **What is a remote in Git?**  
	A remote is a reference to a repository hosted elsewhere.  
	**Example:** `git remote -v` lists configured remotes such as `origin`.

13. **What is a pull request?**  
	A pull request proposes changes from one branch to another for review and discussion.  
	**Example:** Open a pull request to merge `feature/search` into `main`.

14. **What is a merge conflict?**  
	A merge conflict occurs when Git cannot automatically combine changes to the same part of a file.  
	**Example:** If two branches change the same line in `README.md`, edit the file to resolve the conflict, then commit the resolution.

15. **How do you merge a branch?**  
	Switch to the target branch, then merge the source branch.  
	**Example:** Run `git switch main` followed by `git merge feature/search`.

16. **What is the difference between merging and rebasing?**  
	Merging combines histories and may create a merge commit; rebasing replays commits on top of another branch.  
	**Example:** `git rebase main` replays your current branch's commits on top of `main`.

17. **What does `.gitignore` do?**  
	It tells Git which untracked files or directories to ignore.  
	**Example:** Add `node_modules/` to `.gitignore` to avoid tracking installed dependencies.

18. **How do you undo changes that have not been committed?**  
	Use `git restore --staged` to unstage a file, or `git restore` to discard working-directory edits.  
	**Example:** `git restore --staged app.js` unstages the file while keeping its edits.

19. **What is a fork on GitHub?**  
	A fork is your own GitHub copy of another user's repository.  
	**Example:** Fork an open-source project, make changes in your copy, then submit a pull request.

20. **What is a Git tag?**  
	A tag marks a specific commit, often to identify a release.  
	**Example:** `git tag v1.0.0` marks the current commit as version 1.0.0.

21. **How do you delete a branch locally and remotely?**  
	Use `git branch -d branch_name` to delete locally and `git push origin --delete branch_name` to delete remotely.  
	**Example:** `git branch -d feature/login` and `git push origin --delete feature/login`.

22. **How do you stash changes?**  
	Use `git stash` to temporarily save uncommitted changes.  
	**Example:** `git stash` saves changes; `git stash pop` restores them.

23. **What is a detached HEAD state?**  
	It means you are not on a branch, but on a specific commit.  
	**Example:** `git checkout <commit-hash>` puts you in detached HEAD.

24. **How do you revert a commit?**  
	Use `git revert <commit-hash>` to create a new commit that undoes the changes.  
	**Example:** `git revert a1b2c3d`.

25. **How do you see the difference between two commits?**  
	Use `git diff commit1 commit2`.  
	**Example:** `git diff HEAD~1 HEAD` shows changes between the last two commits.

26. **How do you rename a branch?**  
	Use `git branch -m new_name`.  
	**Example:** `git branch -m main master`.

27. **How do you list all branches?**  
	Use `git branch` for local and `git branch -r` for remote branches.  
	**Example:** `git branch -a` lists all branches.

28. **How do you configure your Git username and email?**  
	Use `git config --global user.name "Your Name"` and `git config --global user.email "you@example.com"`.  
	**Example:** `git config --global user.name "Alice"`.

29. **How do you clone a specific branch?**  
	Use `git clone -b branch_name <repo_url>`.  
	**Example:** `git clone -b develop https://github.com/user/project.git`.

30. **How do you squash commits?**  
	Use interactive rebase: `git rebase -i HEAD~n` and mark commits as squash.  
	**Example:** `git rebase -i HEAD~3` to squash the last 3 commits.