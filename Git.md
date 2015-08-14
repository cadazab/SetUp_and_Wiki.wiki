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
**Remote** reefers to the server where the repository is remotely hosted, for example a **GitHub** server, within Git a remote is identified with a url (The adress of the place in the internet where the information is stored) an a name. It is important to remark that the remote name is different to the repository name. The standard name for a remote is **origin**, but it is possible to assign any name to a remote.

**Branch**



###Github
```bash
git config --global user.username <UserName> #Add your Github account
git remote add <RemoteName> <URL> #Add a remote connection
git remote set-url <REMOTENAME> <URL> #Set a URL to a remote
git remote -v #View remote conections
git pull <RemoteName> <BranchName> #Pull in changes (Download)
git push <RemoteName> <BranchName> #Push changes (Upload)
```
