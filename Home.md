## Welcome to the geometry-smash wiki!

You can find some helpful [`git` commands](git-commands) in the section of this wiki.

## Preparing your codeanywhere system

The default editor in the codeanywhere machine is [vim](https://www.vim.org/) which has a somewhat unusual user interface. An easier to use alternative is [nano](https://www.nano-editor.org/) which you will have to install with:

~~~
sudo apt-get install nano
~~~

## Configuring git

Please configure `git` by running

~~~
git config --local pull.ff only
git config --local pull.rebase preserve
git config --local push.default simple
git config --local user.name "Your Name"
git config --local user.email your@email
git config --local core.editor nano
~~~

## Creating  a new branch

In order to got code changes back to GitHub we will work through "pull requests" [[1]](https://help.github.com/articles/about-pull-requests/). Before you start changing code you need to create a new branch:

~~~
git branch --set-upstream-to origin feature_x origin/master
~~~

Please choose a unique name for the branch. So instead of calling it `feature_x` you could call it `issue_22` (if there is also an issue #22 for it) or `experiment-nick`.

Now checkout that new branch:

~~~
git checkout feature_x
~~~

and start working :smile:!

## Pushing a branch to GitHub

Once you create and check out a new branch you can push it to GitHub by running:

~~~
git push --set-upstream origin feature_x
~~~

## Updating your repository

In order to update your repository from GitHub, run the following command:

~~~
git remote update --prune
git rebase origin/master master
~~~