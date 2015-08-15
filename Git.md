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

###Remotes And Branches
**Remote** reefers to the server where the repository is remotely hosted, for example a **GitHub** server, within Git a remote is identified with a url (The adress of the place in the internet where the information is stored) and a name. It is important to remark that the remote name is different to the repository name. The standard name for a remote is **origin**, but it is possible to assign any name to a remote.

![](https://github.com/cadazab/machine-learning/blob/master/images/remotes.png)

**Branch** is like a copy of the repository where you can experiment and do modifications with any risk of damage, but with the complete environment to realize tests. It is useful in cases like; do a new feature, or repair some issue. The name of the principal or producction Branch is **Master**.

![](https://github.com/cadazab/machine-learning/blob/master/images/branches.png)

###Remote
```bash
git config --global user.username <UserName> #Add your Github account
git remote add <RemoteName> <URL> #Add a remote connection
git remote set-url <REMOTENAME> <URL> #Set a URL to a remote
git remote -v #View remote conections
git pull <RemoteName> <BranchName> #Pull in changes (Download)
git push <RemoteName> <BranchName> #Push changes (Upload)
```

###Clone and Fork


