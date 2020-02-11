Install Git from [git-scm.com](http://git-scm.com/download). Before
committing your changes, remember to set your user name and email

```sh
$ git config --global user.name "<var>Firstname Lastname</var>"
$ git config --global user.email "<var>your_email@youremail.com</var>"
```

## Cloning repository

To clone OT Git repository:

```sh
# clone OT
$ git clone git@github.com:dita-ot/dita-ot.git
$ cd dita-ot
```

By default, GitHub repository will become `origin` remote and the
`master` branch is checked out. To work on current development branch:

```sh
# check out development branch
$ git checkout -b B_MT1-5-3 origin/B_MT1-5-3
```

## Pulling updates

To pull the latest code from GitHub:

```sh
# update source
$ git pull origin
```

## Creating commits

To commit your changes, first add the changed files to stage and then
commit:

```sh
# add to stage
$ git add new.file modified.file
# commit
$ git commit -s -m "Commit message"
```

All commits to DITA-OT Git repository must be signed. See [Signing your work](https://www.dita-ot.org/dco) for more info.

See [commit message
conventions](http://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html).
In DITA-OT Git repository the first line should be

> `Capitalized, short (50 chars or less) summary #123456`

Where the trailing number is the GitHub issue.

## Pushing commits to SF

To push updates to GitHub repository:

```sh
# make sure you're in sync with SF
$ git pull origin
# fix merge conflicts if there are any
# push changes
$ git push origin
```

To keep the log cleaner, combine multiple local commits to a single
commit either by cherry-picking or rebasing.

## Combining local commits

You can combine (squash) local commits to a single commit *before*
pushing to remote repository. To combine last 3 commits:

```sh
$ git rebase -i HEAD~3
```

See [gitready.com
article](http://gitready.com/advanced/2009/02/10/squashing-commits-with-rebase.html)
for a good example of the whole process.

It is recommended to combine all commits of a local branch before
creating a pull request. This avoids, that your local history becomes
part of the history of the main project. The following example implies
that your feature branch is called **myfeature** and is branched of
**develop**. The commands break all commits on the branch **myfeature**
and add all files to the stage.

```sh
git checkout myfeature
git reset $(git merge-base develop myfeature)
git add -A
```

Make sure that **-A** did not add unwanted files (e.g. temporary files)
to the commit.

## Fixing mistakes

If you’ve messed up the working tree, but haven’t yet committed your
mistake, you can return the entire working tree to the last committed
state with

```sh
$ git reset --hard HEAD
```

Creating a new commit that reverts an earlier change is very easy; to
revert the most recent commit:

```sh
$ git revert HEAD
```

If the problematic commit is the most recent commit, you can edit the
working directory and update the index to fix your mistake, just as if
you were going to create a new commit, then run

```sh
$ git commit --amend
```

which will replace the old commit by a new commit incorporating your
changes, giving you a chance to edit the old commit message first. Do
**not** amend to commits that have already been pushed to the remote
repository.

## Resources

  - [Pro Git](http://progit.org/book/)
  - [Git User's
    Manual](http://www.kernel.org/pub/software/scm/git/docs/user-manual.html)
  - [Git Reference](http://gitref.org/)
  - [Fork Git client for MacOS and Windows](https://fork.dev/home)
