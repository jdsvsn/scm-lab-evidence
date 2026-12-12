# Session 1 Reflection

**Name:** Jude Paru Laurence
**Method:** All local work in this repository was done with the Git command line (Git Bash, Git 2.53 on Windows).

## Q1. Why is a commit history useful when maintaining software?

A commit history records every change with its author, date and message, so a maintainer can see what changed, when, and why. For example, if a bug appeared after the `.gitignore` was added, I could run `git log --oneline` and see that commit `05d9f56` ("Add .gitignore") came right after `984e524` ("Add student name to README"), then use `git diff 984e524 05d9f56` to see exactly what that change introduced. Small, clearly described commits make it quick to find the change that caused a problem and to undo only that change instead of guessing. Without history, I would only have the current files and no way to know how they got there.

## Q2. What is the difference between Git and GitHub?

Git is the version control program that runs on my own computer; I used it to `git init`, commit, branch and merge `scm-lab-evidence` entirely offline before GitHub knew it existed. GitHub is an online service that hosts Git repositories and adds collaboration features on top, such as pull requests, issues and Actions. My exercise repository `introduction-to-github` was created and completed mostly through GitHub's website, where a bot used GitHub Actions to check each step. My `scm-lab-evidence` repository started as a purely local Git repository, and only became a GitHub repository when I added `origin` and ran `git push -u origin main`.

## Q3. What risk does working on a branch and using a pull request reduce?

Working on `my-first-branch` and opening pull request #2 kept `main` safe while my change was still being made. It reduces the risk of putting broken or unreviewed work straight into the version everyone else depends on. The pull request gave a place to look at the change, run the automatic checks and discuss it before merging. If the change had been wrong, I could have closed the pull request and `main` would never have been affected.

## Q4. Which commands changed only my computer and which changed GitHub?

`git init`, `git add`, `git commit`, `git switch`, `git merge`, `git branch -d`, `git restore`, `git diff`, `git status`, `git log` and `git remote add` only changed (or only read) my local repository. `git push -u origin main` and the teammate's `git push` were the only commands that changed GitHub, because they uploaded commits to the remote. `git clone` and `git pull` read from GitHub but only changed my computer, by copying or downloading commits into a local folder. In short: commit saves locally, push publishes.

## Concept table (corrected after comparing with Appendix A)

| Term | My definition |
|---|---|
| Repository | A project folder together with its complete history of commits, stored in the `.git` folder. |
| Working tree (working directory) | The actual files I can see and edit on disk for the currently checked-out branch. |
| Staging area (index) | The list of changes I have selected with `git add` to go into the next commit. |
| Commit | A saved snapshot of the staged files with a message, author, date and a unique ID. |
| Branch | A movable pointer to a line of commits, so work can happen in parallel without touching `main`. |
| Merge | Combining the commits of one branch into another, either by fast-forward or with a merge commit. |
| Remote | Another copy of the repository on a server, such as `origin` on GitHub. |
| Push / Pull / Clone | Push uploads my commits to a remote; pull downloads new commits and integrates them; clone copies a whole remote repository to my computer for the first time. |
