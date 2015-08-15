###Start and configure a new repository 
```bash
git init #inside the repository folder
git config --global user.name <Name>
git config --global user.email <email@example>
```

###Commit changes
```bash
git status #It displays files where changes have been made
git diff #Show the difference between the file now and how it was at your last commit
git add <FileName> #Add 
git add. #Add all files changes
git commit -m "<change description>" #Commit changes
```

###Remotes and Branches 
**Remote** reefers to the server where the repository is remotely hosted, for example a **GitHub** server, within Git a remote is identified with a url (The adress of the place in the internet where the information is stored) and a name. It is important to remark that the remote name is different to the repository name. The standard name for a remote is **origin**, but it is possible to assign any name to a remote.

![](https://github.com/cadazab/machine-learning/blob/master/images/remotes.png)

**Branch** is like a copy of the repository where you can experiment and do modifications with any risk of damage, but with the complete environment to realize tests. It is useful in cases like; do a new feature, or repair some issue. The name of the principal or producction Branch is **Master**.

![](https://github.com/cadazab/machine-learning/blob/master/images/branches.png)

###Remote configuration
```bash
git config --global user.username <UserName> #Add your Github account
git remote add <RemoteName> <URL> #Add a remote connection
git remote set-url <REMOTENAME> <URL> #Set a URL to a remote
git remote -v #View remote conections
git pull <RemoteName> <BranchName> #Pull in changes (Download)
git push <RemoteName> <BranchName> #Push changes (Upload)
```

###Fork and Clone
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

###Create and work on a branch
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









