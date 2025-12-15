# Git
- Git is a program
- Version management software
- VCS

- Commit is a record in Git database

Area:

1. Working Area
    |
(copy operation) : git add
    |
    V
2. Staging Area (*)
    |
(move operation) : git commit
    |
    V
3. Repository




## git init
Creates git Database

## git status
Shows status of **Working Directory** & Staging Area

## git log
Shows commits/record in the git database

## git add
**Working Area** -> Staging Area

## git commit
## git commit -m "<message>"
Creates record/commit from all the files in the staging area.




Day 2
---

- HEAD
It is a pointer that represents the current viewing state.
It could be moved to another commit to view its content.

HEAD --> BRANCH --> commit (9b68794) (Normal)


HEAD --> commit (e48b428) (Headless)

## git checkout
Checkout moves the HEAD to the specified branch/commit

## git help <command>
Shows help for a git command

## git branch <branch-name>
Creates branch with the <branch-name>

A branch is just a label to identify a commit/record.

## git clone <address>
Creates a ditto of a repository from another location.



///////
git only tracks file that we want it to



## git remote
## git push
## git pull
## git config


- [x] git add
- [x] git commit
- [x] git init
- [x] git log
- [x] git status

git checkout
git branch
git config
git clone
git push
git pull
git stash
git reset
git merge
git rebase
git reflog

git remote
git fetch
git blame