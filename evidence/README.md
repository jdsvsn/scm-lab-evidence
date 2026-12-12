# TMA4093 Practical Activities 1 & 2: Evidence

**Student:** Jude Paru Laurence (99348) · GitHub: [jdsvsn](https://github.com/jdsvsn)
**Method:** All local work was done with the **Git command line** (Git Bash, Git 2.53.0 on Windows). Each `.txt` file in this folder is the copied terminal output of the commands, exactly as they ran. Screenshots of GitHub pages are in [`screenshots/`](screenshots/).

| Repository | URL |
|---|---|
| Evidence repository | https://github.com/jdsvsn/scm-lab-evidence |
| PA1 exercise: Introduction to GitHub | https://github.com/jdsvsn/introduction-to-github |
| PA2 exercise: Review pull requests | https://github.com/jdsvsn/review-pull-requests |
| PA2 exercise: Resolve merge conflicts | https://github.com/jdsvsn/resolve-merge-conflicts |

---

## Practical Activity 1: Git Fundamentals

| No. | Evidence |
|---|---|
| **E1** | [`S1_E1_git_setup.txt`](S1_E1_git_setup.txt): `git --version` (2.53.0.windows.1) and `git config --global --list` (user.name, user.email, init.defaultBranch=main) |
| **E2** | Repo: https://github.com/jdsvsn/introduction-to-github · Completion: [`screenshots/S1_E2_intro_completion.png`](screenshots/S1_E2_intro_completion.png) · PR: [`screenshots/S1_E2_intro_pr2.png`](screenshots/S1_E2_intro_pr2.png)<br>**Branch name:** `my-first-branch` · **Commit message:** `Add PROFILE.md` · **Pull request:** [#2 "Add my first file"](https://github.com/jdsvsn/introduction-to-github/pull/2) |
| **E3** | (1) Before merge, `session1-notes` one commit ahead of `main`: [`S1_E3_part1_before_merge.txt`](S1_E3_part1_before_merge.txt)<br>(2) After the fast-forward merge, 4 commits with both names on `8f165c3`: [`S1_E3_part2_after_merge.txt`](S1_E3_part2_after_merge.txt)<br>Earlier commits: [`S1_part3_1_commits.txt`](S1_part3_1_commits.txt) · `git restore` practice: [`S1_part3_2_restore.txt`](S1_part3_2_restore.txt) |
| **E4** | Repo: https://github.com/jdsvsn/scm-lab-evidence · Push / clone as teammate / pull: [`S1_E4_push_clone_pull.txt`](S1_E4_push_clone_pull.txt) · Commit history on GitHub (teammate commit `00f27cc` visible): [`screenshots/S1_E4_commit_history.png`](screenshots/S1_E4_commit_history.png) |
| **E5** | [`session1/reflection.md`](https://github.com/jdsvsn/scm-lab-evidence/blob/main/session1/reflection.md), pushed, with the corrected concept table |

---

## Practical Activity 2: Collaboration and Change Control

| No. | Evidence |
|---|---|
| Part 0 | [`S2_part0_prepare.txt`](S2_part0_prepare.txt): `git switch main`, `git pull`, `git status` |
| **E1** | Repo: https://github.com/jdsvsn/review-pull-requests · Completion: [`screenshots/S2_E1_review_completion.png`](screenshots/S2_E1_review_completion.png) · PR: [`screenshots/S2_E1_review_pr2.png`](screenshots/S2_E1_review_pr2.png)<br>**Notes:** (1) Pull request: **#2** "Update game over message" (`update-game` → `main`). (2) Reviewer: **jdsvsn** (myself; I also assigned myself). (3) Review type: **Comment**; GitHub does not allow Approve or Request changes on your own PR. (4) Suggested change: in `index.html`, replace `<h2 hidden>Game over, refresh to play again 🧑‍💻 🤖!</h2>` with `<h2 hidden>Game over! Want to play again?! Just click refresh. 🧑‍🚀!</h2>` ("Let's make it a bit more friendly"). It was applied as the commit "Make the end game experience more friendly", then the PR was merged. |
| **E2** | Repo: https://github.com/jdsvsn/resolve-merge-conflicts · Completion: [`screenshots/S2_E2_conflict_completion.png`](screenshots/S2_E2_conflict_completion.png) · PR #4: [`screenshots/S2_E2_conflict_pr4.png`](screenshots/S2_E2_conflict_pr4.png) · Markers and resolution: [`S2_E2_conflict_markers.txt`](S2_E2_conflict_markers.txt)<br>**Explanation:** The conflict was in `resume.md`. The branches `my-resume` and `main` both started from the same commit and both changed the same last line under *Leadership*: `my-resume` added "- Contributed to open source projects", while `main` added "- Built internal tools". Git could not decide which line was correct, so the pull request was blocked. I kept the `my-resume` version, as the exercise asks, because that branch is the resume being proposed. I removed the `main` line and all three marker lines, then committed the merge and merged PR #4.<br>*Note:* the exercise's Step 1 bot first failed with `startup_failure`, because since 2 Dec 2026 GitHub blocks `pull_request_target` on public repos by default (known issue [skills/resolve-merge-conflicts#76](https://github.com/skills/resolve-merge-conflicts/issues/76)). I added a repository Actions policy that allows the event, closed PRs #2 and #3, and reopened the PR as #4, which then completed normally. |
| **E3** | [`S2_E3_local_conflict.txt`](S2_E3_local_conflict.txt): the conflict markers (`<<<<<<< HEAD` staging / `=======` / production `>>>>>>> branch-b`), the chosen content "Deployment target: staging (production after approval)", and `git log --oneline --graph --all` showing merge commit `edd2edc` with two parents (`7696554`, `8af25f8`) |
| **E4** | Issue: https://github.com/jdsvsn/scm-lab-evidence/issues/1 · PR: https://github.com/jdsvsn/scm-lab-evidence/pull/2<br>Review comments: [`screenshots/S2_E4_pr2_conversation.png`](screenshots/S2_E4_pr2_conversation.png), [`screenshots/S2_E4_pr2_files_review.png`](screenshots/S2_E4_pr2_files_review.png) · Closed issue ("closed this as completed in #2"): [`screenshots/S2_E4_issue1_closed.png`](screenshots/S2_E4_issue1_closed.png)<br>Command line: [`S2_E4_branch_push.txt`](S2_E4_branch_push.txt), [`S2_E4_merge_cleanup.txt`](S2_E4_merge_cleanup.txt) |
| **E5** | Pushed to `scm-lab-evidence/session2/`: [`traceability-note.md`](https://github.com/jdsvsn/scm-lab-evidence/blob/main/session2/traceability-note.md), [`review-vs-audit.md`](https://github.com/jdsvsn/scm-lab-evidence/blob/main/session2/review-vs-audit.md), [`reflection.md`](https://github.com/jdsvsn/scm-lab-evidence/blob/main/session2/reflection.md) |

**Checklist:** ☑ PA1 E1–E5 · ☑ PA2 E1–E5 · ☑ PR description contains `Closes #1` · ☑ No password, token or private key is in any file or screenshot.
