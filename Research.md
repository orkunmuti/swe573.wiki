# Git

Git is a version control system developed by [Linus Torvalds](https://tr.wikipedia.org/wiki/Linus_Torvalds). Git is used among software development teams a lot to manage the software development process. Without git it will be really hard to keep track of the different versions of projects. One of the best part of Git is that, it only keeps the differences between versions, so it is rather compact way to keep file history.

## Working directory
It is the directory that you initiated your git repository by writing the command "git init". Git keeps tracks of the differences in your files if you prefer to track them. At this stage, the differences are only available locally until they are committed.

## Commits

Commits are a way to save your differences to your files in your working directory. By committing changes, the HEAD moves to the new commit and changes are saved in commit. There is reference to every commit by their hash name.

## HEAD

Head is the place that determines which commit you are referring to recently. HEAD does not necessarily point to the latest commit.

## Branches

Branches are like the starting points to your commit history. You checkout to a branch and commit your changes accordingly. There may be lots of branches like a tree. For example, if you want to experiment on some feature but haven't decided on whether to add it to the project, it is possible to work on a branch and later merge with the master branch.

## Staging

Before you commit your changes, you should stage them by running the code " git add -filename ". Only the differences in the staged files be included in the commit.

## Storage platforms

Storage platforms are a way to store your version controlled files somewhere on the internet with a good looking interface and makes it easy to work with other people. One of them is GitHub, there are others like GitBucket, TortoiseGit, GitLab etc.

## Pushing

It is a way of copy your local changes to a remote repository like GitHub. By this way, it is possible to work collaboratively on software projects as a team.

## Pulling

It is a way of copying the latest changes from the remote repository to your local repository.

## Cloning

It is a way of cloning a remote repository to your local directory. You do clone a project first if you want to start working on it.

### Notes

I watched these two videos on PluralSight to gain better knowledge on Git:

* [The Big Picture](https://www.pluralsight.com/courses/git-big-picture)
* [Mastering Git](https://www.pluralsight.com/courses/mastering-git)