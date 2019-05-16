# Table of Contents
1. [Start and configure a new repository](#start-and-configure-a-new-repository)
2. [Commit changes](#commit-changes)
3. [Remotes and Branches](#remotes-and-branches)
4. [Remote configuration](#remote-configuration)
5. [Fork and Clone](#fork-and-clone)
6. [Create and work on a branch](#create-and-work-on-a-branch)
7. [Collaborators](#collaborators)
8. [Pull Requests] (#pull-requests)
9. [Merge](#merge)
10. [General GitHub Workflow](#general-github-workflow)
11. [Caching your GitHub password in Git](#caching-your-github-password-in-git)
12. [Recomended links](#recomended-links)


### Start and configure a new repository 
```bash
git init #inside the repository folder
git config --global user.name <Name>
git config --global user.email <email@example>
```

### Commit changes
```bash
git status #It displays files where changes have been made
git diff #Show the difference between the file now and how it was at your last commit
git add <FileName> #Add 
git add. #Add all files changes
git commit -m "<change description>" #Commit changes
git commit -am "<change description>" #by using the -a switch with the commit command to automatically
           "add" changes from all known files (i.e. all files that are already
           listed in the index) and to automatically "rm" files in the index
           that have been removed from the working tree, and then perform the
           actual commit
```

### Remotes and Branches 
**Remote** reefers to the server where the repository is remotely hosted, for example a **GitHub** server, within Git a remote is identified with a url (The adress of the place in the internet where the information is stored) and a name. It is important to remark that the remote name is different to the repository name. The standard name for a remote is **origin**, but it is possible to assign any name to a remote.

![](https://github.com/cadazab/machine-learning/blob/master/images/remotes.png)

**Branch** is like a copy of the repository where you can experiment and do modifications with any risk of damage, but with the complete environment to realize tests. It is useful in cases like; do a new feature, or repair some issue. The name of the principal or producction Branch is **Master**.

![](https://github.com/cadazab/machine-learning/blob/master/images/branches.png)

### Remote configuration
```bash
git config --global user.username <UserName> #Add your Github account
git remote add <RemoteName> <URL> #Add a remote connection
git remote set-url <REMOTENAME> <URL> #Set a URL to a remote
git remote -v #View remote conections
git pull <RemoteName> <BranchName> #Pull in changes (Download)
git push <RemoteName> <BranchName> #Push changes (Upload)
```

### Fork and Clone
When you **fork** a repository, you're creating a copy of it on your GitHub account. Your fork begins its life as a remote repository. Forks are used for creating your own version of a project or contributing back fixes or features to the original project.

To **fork++, go to that site of the repository and click the fork button at the top right. 

If you want to work on the repository locally, you can clone it:

```bash
git clone <URL>
```

After the **fork** and **clone** of a repository, you will continue working in your remote, then if you want to have the last changes from the original repository, you have to add a new remote (the remote of the original repository). This remote is commonly called **upstream**.

 ```bash
git remote add upstream <URL>
git remote -v #View remote connections
```

**Remark:** it is not possible to push in this new remote, because you can not modify someone else repository without authorization, you just can pull.

![](https://github.com/cadazab/machine-learning/blob/master/images/fork.png)

### Create and work on a branch
 ```bash
git remote add upstream <URL>
git branch <BranchName> #Create a new branch
git checkout <BranchName> #Move onto a branch 
git branch #List the branches
git branch -m <NewBranchName> #Rename a branch you're currently on
git status #Verify what branch you're working on
```

You can create and switch to a branch in one line:
 ```bash
git checkout -b <BranchName>
```

### Collaborators
**Collaborators** are other GitHub users who are given permission to make edits to a repository owned by someone else. To add collaborators to a project, visit the repository's GitHub page and click the 'Settings' icon on the right side menu. Then select the 'Collaborators' tab. Type in the username to add and click 'Add'.

If you are working with other people, it is important to stay up to date with the latest state.

 ```bash
git fetch --dry-run #See changes to the remote before you pull in
git pull <RemoteName> <RemoteBrach> #Pull in changes
```

### Pull Requests 
When you make changes and improvements to a project you've forked, often you'll want to send those changes to the maintainer of the original and request that they pull the changes into the original so that everyone can benefit from the updates - that's a ***pull request***.

![](https://github.com/cadazab/machine-learning/blob/master/images/pullrequest.png)

How to do a ***pull request**:
1. Visit the original repository you forked on GitHub
2. Click 'Pull request' on the right-side menu, then 'New pull request'.
3. Select the branch with the changes you want to submit.
4. Click 'Create pull request'
5. Add a title and description to the changes you're suggesting the original author pull in.
6. Click 'Send pull request'!

### Merge
When you are working on a branch, and you decided that the changes you have made are ready for production, then you want to merge this branch with the **master** branch.

![](https://github.com/cadazab/machine-learning/blob/master/images/merge.png)

 ```bash
git checkout <BranchName> #Change the branch you're working on
git merge <BranchName> #Merge a branch into current branch
git branch -d <BranchName> #Delete a local branch
git push <REMOTENAME> --delete <BranchName> #Delete a remote branch
```
### General GitHub Workflow
The next diagram show the general workflow in GitHub, if you want to collaborate with someone else repository, the first step before create a branch, will be create a **fork** in your own repository.

[workflow](https://guides.github.com/introduction/flow/index.html)

### Caching your GitHub password in Git
The commands bellow work only in **linux**, to see how to do it in other OS, follow the next [link](https://help.github.com/articles/caching-your-github-password-in-git/)

```bash
git config --global credential.helper cache #Set git to use the credential memory cache
git config --global credential.helper 'cache --timeout=3600' #Set the cache to timeout after 1 hour (setting is in seconds)
```

### Recomended links
[GitBook](https://git-scm.com/book/en/v2)



