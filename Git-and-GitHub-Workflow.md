# Cloning
In order to clone the repository to do development locally, one can use the HTTPS or the SSH method. Both of these methods are explained in detail at [this link](https://docs.github.com/en/free-pro-team@latest/github/creating-cloning-and-archiving-repositories/cloning-a-repository). Remember that when taking the SSH approach, you will have to create an SSH key for your device and copy it onto your Keys in GitHub, and when using HTTPS you will have to login locally when using the repo. Instructions on SSH key generation and adding it to your GitHub account can be found at [this link](https://dev.to/maedahbatool/generating-a-new-ssh-key-and-adding-it-to-github-137j).

# Branches
Branches should be created with each new feature being worked on, and no two people should be working on the same branch at the same time.

## Branch Creation
Be sure to use the naming convention of `GitHubUsername/feature-name` to be able to easily track and manage active branches. Branches can be created using the following sequence of commands:

```bash
git checkout master
git checkout -b GitHubUsername/feature-name
```

## Branch Merging
Once a feature is finished on a branch, it is time to check this branch into the central code base by integrating into `master`. It is important that when integrating the code you've worked on that you do not break anything already in `master`, and that your code gets reviewed by other members of the team. To ensure seamles integration with `master`, run the following commands while on your feature branch:

```bash
git pull origin master
git merge master
```

It is very possible that after running these commands, new code added to `master` since you branched from it will cause conflicts with your code. In this case, you will encounter __Merge Conflicts__, which is indicated by an error message similar to this: `Automatic merge failed; fix conflicts and then commit the result.` In this case, these conflicts will need to be resolved before completing the merge.

Within the files that have conflicts, there will be something that looks like th following wherever a merge conflict occurred:

```
<<<<<<< HEAD
This is an edit I made on this branch.
=======
This is an edit from the master branch that is in conflict with mine.
>>>>>>>
```

Choose to either keep or remove your current changes and correct these conflicts as necessary in all locations where the above format has occurred, indicating a conflict. VSCode has some very convenient features to help make this easier. Then, run the following commands:

```bash
git add *
git commit -m "Resolved merge conflicts"
```

The changes should now be merged, and your branch should now be able to automatically merge with master. The last step in this process is to create a pull request to initiate a code review, which is covered in its own section.

__To Think About__: Rebasing before creating a PR to ensure only one commit is added to the `master` history at a time (for easier and cleaner access to historical commits).

# Development
While developing on a feature branch, first ensure that you are on the correct branch before making any changes, by running a simple:

```bash
git checkout GitHubUsername/my-feature-branch
```

Once on the correct branch, to ensure your local code is up to date with the code on `origin`, run a:

```bash
git pull
```

Make any desired changes to your code, and after doing so (or at somewhat regular intervals to ensure constant saving), run the following commands to commit and push your code back up to the `origin`:

```bash
git add *   # or the names of specific files you would like to add
git commit -m "Descriptive commit message"
git push
```

Simply repeat this process while continuing to work on the same feature. When finished with a feature, following the merge and then the PR (pull request) workflows described in their respective sections.

# Pull Requests
Once work on a branch is ready for code review, and it has been merged with master to resolve any conflicts that might arise, it is time to create a Pull Request in GitHub. Prior to making a pull request, it is important to squash all commits on the branch into one single commit using a rebase. This practice is crucial, as it helps to make the version history between commits much easier to track, because using this practice, each commit on `master` corresponds to a completed feature. For help on rebasing, see the following section on the matter. Once done squashing commits using a rebase, it is time to create a pull request; log into GitHub and navigate to the code section of the repository in question, and select the branch you would like to integrate with `master` from the drop-down menu that is available. From that point, select the option that becomes available labeled `Pull request`.

Although it should be selected automatically, ensure that your branch is labeled with "compare", and pointing the the "base" of `master`. Since you handled all merge conflicts, you should also see a green checkmark next to the words "Able to merge".

Leave any comments you fell relevant to help explain the changes that were made, then select `Create pull request`.

Once the PR has been created, your code review has been initiated. __Do not__ merge the code until the code has been reviewed and approved by __at least__ one teammate. See the section on Code Reviews for more information on that topic.

# Rebasing
__TODO__

# Code Reviews
Code reviews are an essential part of a profession software engineering workflow, since they help the team understand what their teammates are working on while also encouraging everyone to help better the code of the entire team, guaranteeing that no line of code gets added without at least two pairs of eyes having seen it.

To begin a code review of a teammate's feature, navigate to the `Pull requests` header in the repository on GitHub. Select from the list of PRs the feature that you would like to review, then select the `Files changed` header to look at the code that was changed. On any particular line of code, press the `+` that appears when your cursor is on it to leave a comment or ask a question (and thus initiate a review).

As the reviewer, do not approve the branch until all threads you initiate are resolved. If you do not start any threads because you think the code is ready to go, you may approve. Once these conditions are met, you may approve the branch to be merged.

As the developer of the branch, do not `Merge pull request` until you have approval by the reviewer after resolving all threads, which can be done by making the necessary edits to correct the error or change in question, then selecting `Resolve conversation`. Once the branch is merged into master, ensure you delete that branch you were working on.