# What is Github?
Github is a repository hosting service. It provides access control and several collaboration features such as the wiki.

## Repository
A repository is a location where information/files can be stored. Each file has its own repository and a unique URL for that repository.

## How it began?
To understand Github you must first understand the "Git" in Github. Git was originally an open source version control system that was started by Linus Trivalds who happens to be the same person who created Linux.

## Version Control Systems
A Version Control System is when creators of the initial project are making continuous changes to the code and making new versions of that code. Usually before and after the initial release. Version Control Systems keep changes fluent and easy to make by the originator or someone collaborating with that person. Every developer can download the file, apply changes, and upload the latest file. Even if you are not a collaborator you can still download another's file to add your own code to update what makes the code unique to you as a developer. Github is not the only repository service, but is seen as one of the most efficient way to store file changes and ensures file integrity.

## Why Github?
Like other coding programs Github has a command line tool. Consequently, Github.com is the Hub where developers can save their projects and work with similar people as a result of Version Control Systems.

## D2L git username settings/pair programming guide

When you set up your first git repository on your own computer or dev server we typed (with your name in place of Jane Doe):

    git config --global user.name "Jane Doe" git config --global user.email "doej01@mounties.mansfield.edu" But this creates a problem if you are doing pair programming or have different users working on your computer. To handle another worker using your computer temporarily set the user name for the repository they are working on as shown below without the --global option.
git config user.name "Bob Smith" git config user.email "smithb01@mounties.mansfield.edu" And when the original user comes back then set it back to that user:
git config user.name "Jane Doe" git config user.email "doej01@mounties.mansfield.edu"

When pair programming do the following:

    git config user.name "Jane Doe and Bob Smith"

To see your local settings type:

    git config user.name
git config user.email

## Make Changes

    $ git status
Lists all new or modified files to be commited

    $ git add [file]
Snapshots the file in preparation for versioning

    $ git reset [file]
Unstages the file, but preserve its contents

    $ git diff
Shows file differences not yet staged

    $ git diff --staged
Shows file differences between staging and the last file version

    $ git commit -m "[descriptive message]"
Records file snapshots permanently in version history

## Configure Tooling

    $ git config --global user.name "[name]"
Sets the name you want atached to your commit transactions

    $ git config --global user.email "[email address]"
Sets the email you want atached to your commit transactions

    $ git config --global color.ui auto
Enables helpful colorization of command line output

## Group Changes

    $ git branch
Lists all local branches in the current repository

    $ git branch [branch-name]
Creates a new branch

    $ git checkout [branch-name]
Switches to the specified branch and updates the working directory

    $ git merge [branch]
Combines the specified branch’s history into the current branch

    $ git branch -d [branch-name]
Deletes the specified branch

## Create Repositories

    $ git init [project-name]
Creates a new local repository with the specified name

    $ git clone [url]
Downloads a project and its entire version history

## Refactor File Names

    $ git rm [file]
Deletes the file from the working directory and stages the deletion

    $ git rm --cached [file]
Removes the file from version control but preserves the file locally

    $ git mv [file-original] [file-renamed]
Changes the file name and prepares it for commit

## Review History

    $ git log
Lists version history for the current branch

    $ git log --follow [file]
Lists version history for a file, including renames

    $ git diff [first-branch]...[second-branch]
Shows content differences between two branches

    $ git show [commit]
Outputs metadata and content changes of the specified commit

## Suppressing Tracking

    *.log
build/
temp-*
A text file named .gitignore suppresses accidental versioning of files and paths matching the specified patterns

    $ git ls-files --other --ignored --exclude-standard
Lists all ignored files in this project

## Redo Commits

    $ git reset [commit]
Undoes all commits afer [commit], preserving changes locally

    $ git reset --hard [commit]
Discards all history and changes back to the specified commit

## Save Fragments

    $ git stash
Temporarily stores all modified tracked files

    $ git stash list
Lists all stashed change sets

    $ git stash pop
Restores the most recently stashed files

    $ git stash drop
Discards the most recently stashed change set

## Synchronize Changes

    $ git fetch [bookmark]
Downloads all history from the repository bookmark

    $ git merge [bookmark]/[branch]
Combines bookmark’s branch into current local branch

    $ git push [alias] [branch]
Uploads all local branch commits to GitHub

    $ git pull
Downloads bookmark history and incorporates changes
 