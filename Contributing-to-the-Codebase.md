Before starting, please read the [company style guide](https://github.com/bglen/ProjectSource/wiki/Company-Style-Guide) and download and install all neccesary packages, libraries, git, IDEs, and other tools that you will need in order to contribute meaningfully.

## GitHub Flow

[Introduction to GitHub Flow](https://guides.github.com/introduction/flow/)

Each repository for ProjectSource will utilize a GitHub Flow branching strategy to simplify the method for contributing and adding features. There are other strategies such as environment branches, however this is the simplest method to organize the concurrent addition of multiple features.

Your contributions to the codebase start with your fork of the main repository, 

`bglen/ProjectSource` for the Static Marketing Site

`bglen/ProjectSourceWeb` for the desktop and mobile web sites

`bglen/ProjectSourceAndroid` for the Android Release

In your github fork, you need to keep your master branch clean, by clean I mean without any changes, like that you can create at any time a branch from your master. **Each time that you want to commit a bug or a feature, you need to create a branch for it, which will be a copy of your master branch.**

Once the bug fix or feature is completed, you can create a pull request of the forked branch that will allow your feature to be merged in to the master branch on `bglen/ProjectSource`.

When you do a pull request on a branch, you can continue to work on another branch and make another pull request on this other branch, and your pull request will only show the finished additions.

Before creating a new branch, pull the changes from upstream. Your master needs to be up to date in order for your new branch to also be up to date.

### Through Terminal:

Create the branch on your local machine and switch in this branch :

`$ git checkout -b [name_of_your_new_branch]`

Change working branch :

`$ git checkout [name_of_your_new_branch]`

Push the branch on github :

`$ git push origin [name_of_your_new_branch]`

When you want to commit something in your branch, be sure to be in your branch. Add -u parameter to set upstream.

You can see all branches created by using :

`$ git branch`
Which will show :

`* approval_messages`
` master`
` master_clean`
Add a new remote for your branch :

`$ git remote add [name_of_your_remote]`
Push changes from your commit into your branch :

`$ git push [name_of_your_new_remote] [name_of_your_branch]`
Update your branch when the original branch from official repository has been updated :

`$ git fetch [name_of_your_remote]`
Then you need to apply to merge changes, if your branch is derivated from develop you need to do :

`$ git merge [name_of_your_remote]/develop`
Delete a branch on your local filesystem :

`$ git branch -d [name_of_your_new_branch]`
To force the deletion of local branch on your filesystem :

`$ git branch -D [name_of_your_new_branch]`
Delete the branch on github :

`$ git push origin :[name_of_your_new_branch]`
The only difference is the : to say delete, you can do it too by using github interface to remove branch : https://help.github.com/articles/deleting-unused-branches.

If you want to change default branch, it's so easy with github, in your fork go into Admin and in the drop-down list default branch choose what you want.