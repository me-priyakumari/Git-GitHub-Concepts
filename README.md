# Git-GitHub-Concepts in detail
# 1. What is Git?
Git is a Version Control System (VCS).
It tracks changes in your project.
It keeps the complete history of your project.
It works locally (on your laptop).
Git works even without an internet connection.

Simple definition:

Git is software that tracks and stores different versions of your project.

# 2. What is GitHub?

GitHub is an online platform that hosts Git repositories.

It is used for

Backup
Collaboration
Sharing projects
Pull Requests
Open Source

Simple definition

GitHub stores Git repositories online.

# 3. Git vs GitHub
Git	GitHub
Software	Website
Tracks versions	Stores repositories online
Works locally	Works online
Can work without internet	Needs internet for syncing
# 4. Repository (Repo)

Repository = Project managed by Git.

Example

Calculator/
# 5. Local Repository

Stored on

✔ Your laptop

Contains

Project
.git folder
# 6. Remote Repository

Stored on

✔ GitHub

# 7. .git Folder

Created using

git init

Contains

commits
branches
remote information
Git configuration

Git actually works using this hidden folder.

# 8. Git Lifecycle
Write Code

↓

Save File

↓

git status

↓

git add

↓

Staging Area

↓

git commit

↓

Local Git Repository

↓

git push

↓

GitHub
# 9. git init
git init

Meaning

Start Git inside a project.

Creates

.git
# 10. git status
git status

Shows

modified files
staged files
untracked files
current branch
# 11. git add
git add .

Moves changes to the staging area.

Git now knows

Include these changes in the next commit.

# 12. Staging Area

Temporary area before commit.

Working Directory

↓

Staging Area

↓

Commit
# 13. git commit
git commit -m "Added Login"

Creates a snapshot.

Very Important

Commit is stored

✔ On your laptop

Not on GitHub.

# 14. Local vs GitHub

After

git commit

Project

✔ Laptop

✖ GitHub

Only after

git push

Project

✔ Laptop

✔ GitHub

# 15. git push
git push origin main

Uploads commits to GitHub.

# 16. origin

Origin is the alias (nickname) of the remote repository.

Example

origin

↓

https://github.com/Priye/Calculator.git
# 17. main

Default branch.

Usually the official branch.

# 18. Branch

A branch is another line of development.

Example

main

↓

login-feature

Allows experimentation without affecting main.

# 19. Current Branch
git branch

Example

* main
login-feature
means current branch.

You can work on only one branch at a time.

# 20. Create Branch
git branch login-feature

or

git checkout -b login-feature

or

git switch -c login-feature
# 21. Switch Branch
git checkout login-feature

or

git switch login-feature
# 22. Rename Branch
git branch -m main

Renames the branch.

# 23. Delete Branch
git branch -d login-feature

Force

git branch -D login-feature
# 24. Detached HEAD

Example

HEAD detached

Means

You are not on any branch.

Return

git switch main
# 25. Clone
git clone <url>

Automatically

✔ Downloads project

✔ Creates .git

✔ Sets origin

✔ Downloads commits

✔ Downloads branches

No need for

git init

or

git remote add origin
# 26. git remote add origin
git remote add origin <url>

Meaning

Connect local repository to GitHub.

Used only when creating a new project.

# 27. git remote -v

Shows connected repositories.

# 28. git push -u origin main

First push.

Meaning

Push and remember

Local main

↓

origin/main

Later

git push

is enough.

# 29. Fork

Fork is a GitHub feature.

Creates your own GitHub copy.

Original Repository

↓

Fork

↓

Your Repository
# 30. Pull Request

A request

Please merge my changes.

Workflow

Code

↓

Commit

↓

Push

↓

Pull Request

↓

Review

↓

Merge
# 31. Merge

Combines two branches.

# 32. Merge Conflict

Occurs when two people edit the same lines.

Git asks which version to keep.

# 33. git pull
git pull

Downloads

Merges

latest changes.

# 34. git fetch
git fetch

Downloads latest changes.

Does NOT merge.

# 35. git log
git log

Shows commit history.

# 36. git diff
git diff

Shows changes before commit.

# 37. git restore
git restore filename

Undo uncommitted changes.

# 38. git show
git show

Shows details of a commit.

# 39. git remote remove origin

Removes remote connection.

# 40. git remote set-url origin

Changes GitHub repository URL.

# 41. Company Workflow
Clone Repository

↓

Pull Latest Changes

↓

Create Feature Branch

↓

Code

↓

git status

↓

git add .

↓

git commit

↓

git push

↓

Pull Request

↓

Review

↓

Merge

↓

Deployment