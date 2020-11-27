# Introduction

There are multiple possible ways how project files can be managed:

* `No explicit management`: just have everything in the Unity project folder and work with it
* `Manual backups`: copy the Unity project folder somewhere else regularly to have a backup. This typically means it's all or nothing and multiple folders can be used for backups of different points in time
* `Version control`: all files are put under version control and the version control system keeps track of changes and backups.

For professional software development and even for small one-man solo projects version control is definitely a great recommendation and therefore the focus of this page.

There are multiple options to choose from. Due to popularity and powerful features [Git](https://git-scm.com/) will be explained here. The basic concepts apply to all version control systems though.

# Basic Terminology

* `Clone` will copy a repository from a server to the local PC
* `Commit` will add new local changes to the local version control. What you put in a single commit is up to you. Recommendable are small atomic changes to have a better overview later and to be able to selectively roll back changes in case that is required.
* `Push` will send all committed changes back to the server
* `Pull` will retrieve all changes from the server that were done by other users in the meantime
* `Merge` will resolve conflicts between files that were changed by other users and by you

# Setup

Git can be used just on your PC or in addition with a server to have a backup and place for others to retrieve the latest version from. 

## Local PC (Windows)

The minimum requirement is to have [Git for Windows](https://gitforwindows.org/) installed. This will enable command line access. Optionally and highly recommendable are visual tools that make everyday use easier. Preferable can also be an option to integrate directly into Windows Explorer. One of the best free tools available is [Tortoise Git](https://tortoisegit.org/).

This tutorial will assume the above tools are used.

## Hosting

There are multiple free hosters available. [Azure DevOps](https://azure.microsoft.com/en-us/services/devops/) is for example an excellent choice due to free private repositories with unlimited storage. 

* Create a new project there and then go to `Repos`
* Select the option to initialize the repository with a readme.md
* Click `Clone` where you will find a Git URL to copy

# Initial Setup

* Created a Unity project as stated in the [Installation](Installation) guide
* In Windows Explorer navigate to the parent folder where the new project was created (not inside the projetc folder)
* Right-click in an empty space and select `Git Clone...`
* If you copied the Git URL previously it should already be inserted, otherwise enter it now and press `OK`
* Delete the readme.me file
* Copy the contents of the Unity project folder into the newly cloned directory to be able to put it under version control
* Delete the remaining empty original Unity project folder
* You can rename the cloned folder now to anything you want, e.g. the original name again

# Daily Routine

* Right-click on the cloned folder and select `Git Commit`
* Select `All` files, enter a short message like "Added Awesome Feature X" and press `Commit`

In case there are multiple developers working on the project always perform a Pull first before pushing to integrate all remote changes and resolve any potential conflicts:
* Right-click on the cloned folder and select `TortoiseGit->Pull...` and press `OK`

Afterwards or when working as a single-dev:
* Right-click again on the cloned folder and select `TortoiseGit->Push...` and press `OK`

You have now successfully saved your changes locally and sent them to the Azure server. Repeat the Commit, Pull, Push steps for any new changes you want to persist.