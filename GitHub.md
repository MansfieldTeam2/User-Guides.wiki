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

    git config --global user.name "Jane Doe" git config --global user.email 
    "doej01@mounties.mansfield.edu" But this creates a problem if you are 
    doing pair programming or have different users working on your computer. 
    To handle another worker using your computer temporarily set the user name 
    for the repository they are working on as shown below without the --global option.
    git config user.name "Bob Smith" git config user.email "smithb01@mounties.mansfield.edu" 
    And when the original user comes back then set it back to that user:
    git config user.name "Jane Doe" git config user.email "doej01@mounties.mansfield.edu"

When pair programming do the following:

    git config user.name "Jane Doe and Bob Smith"

To see your local settings type:

    git config user.name
git config user.email

## Make Changes

Lists all new or modified files to be commited

    $ git status

Snapshots the file in preparation for versioning

    $ git add [file]

Unstages the file, but preserve its contents

    $ git reset [file]

Shows file differences not yet staged

    $ git diff

Shows file differences between staging and the last file version

    $ git diff --staged

Records file snapshots permanently in version history

    $ git commit -m "[descriptive message]"


## Configure Tooling

Sets the name you want atached to your commit transactions

    $ git config --global user.name "[name]"

Sets the email you want atached to your commit transactions

    $ git config --global user.email "[email address]"

Enables helpful colorization of command line output

    $ git config --global color.ui auto

## Group Changes

Lists all local branches in the current repository

    $ git branch

Creates a new branch

    $ git branch [branch-name]

Switches to the specified branch and updates the working directory

    $ git checkout [branch-name]

Combines the specified branch’s history into the current branch

    $ git merge [branch]

Deletes the specified branch

    $ git branch -d [branch-name]

## Create Repositories

Creates a new local repository with the specified name  
  
    $ git init [project-name]

Downloads a project and its entire version history

    $ git clone [url]

## Refactor File Names

Deletes the file from the working directory and stages the deletion

    $ git rm [file]

Removes the file from version control but preserves the file locally

    $ git rm --cached [file]

Changes the file name and prepares it for commit

    $ git mv [file-original] [file-renamed]

## Review History

Lists version history for the current branch

    $ git log

Lists version history for a file, including renames

    $ git log --follow [file]

Shows content differences between two branches

    $ git diff [first-branch]...[second-branch]

Outputs metadata and content changes of the specified commit

    $ git show [commit]

## Suppressing Tracking

A text file named .gitignore suppresses accidental versioning of files and paths matching the specified patterns

    *.log
    build/
    temp-*

Lists all ignored files in this project

    $ git ls-files --other --ignored --exclude-standard

## Redo Commits

Undoes all commits afer [commit], preserving changes locally

    $ git reset [commit]

Discards all history and changes back to the specified commit

    $ git reset --hard [commit]

## Save Fragments

Temporarily stores all modified tracked files

    $ git stash

Lists all stashed change sets

    $ git stash list

Restores the most recently stashed files

    $ git stash pop

Discards the most recently stashed change set

    $ git stash drop

## Synchronize Changes

Downloads all history from the repository bookmark

    $ git fetch [bookmark]

Combines bookmark’s branch into current local branch

    $ git merge [bookmark]/[branch]

Uploads all local branch commits to GitHub

    $ git push [alias] [branch]

Downloads bookmark history and incorporates changes

    $ git pull

 