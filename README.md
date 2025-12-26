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

Day 3
---

local: Self / own device

remote: Cloud / Server


## git remote add <remote-name> <url>
## git remote show
## git remote show <remote-name>

## git push --set-upstream <remote-name> <branch>




Day 4
---

## git push --set-upstream <remote-name> <branch>
shorthand notation:
git push -u idli main
## git push

## git stash
Moves all working directory changes to a stash
- Stash is a stack data structure.

## git stash list
Shows what is in the stash


## git reset <commit/branch>
Moves branch to designated place

Orphan commit
Commit not accessible by any branch
(because it exist in the future)

Day 5
-----

## git blame <file-path>
Shows the blame for the file
## git blame -L <start>,<end> <file-path>
Shows blame for only the line range specified

## git config

// Global configuration
user.name = "Afroz"

// Repo/Local configuration
user.name = "Bakra"

Local config will take priority

## git config --list --global
Shows global that has different value than its default

## git config --list
Shows combined list

--global
Global only

--local
Local only



---


## git pull
Download + git reset thatbranch

## git fetch
Donloads only



- [x] git add
- [x] git commit
- [x] git init
- [x] git log
- [x] git status

- [x] git checkout
- [x] git branch
- [x] git config
- [x] git clone
- [x] git push
- [x] git pull
- [x] git fetch
- [x] git stash
- [-] git reset
- [ ] git merge
- [ ] git rebase
- [x] git reflog

- [x] git remote
- [x] git blame