# Table of Contents
1. [Initialize](#initialize)
2. [Add a box](#add-a-box)
3. [Use a box](#use-a-box)
4. [Configure X11  ](#configure-x11)
5. [Boot the Vagrant machine](#boot-the-vagrant-machine)
6. [SSH into the machine](#ssh-into-the-machine)
7. [Synced Folders](#synced-folders)
8. [Terminate the machine](#terminate-the-machine)

###Initialize 
It is recommend to create a new folder, and then start the virtual environment within
```bash
mkdir [DirName]
cd [DirName]
vagrant init
```

###Add a box

To search a box (work environment), use the next [link](https://atlas.hashicorp.com/boxes/search). After choice a box, you can configure the vagrant file:

```bash
vagrant box add [box name]
```

###Use a box
Edit the file **vagrantfile** with a text editor and modify as follows:

```bash
Vagrant.configure("2") do |config|
  config.vm.box = "[box name]"
  ...
end
```

###Configure X11  
To enable the X11 forwarding, edit the file **vagrantfile** as follows: 

```bash
Vagrant.configure(2) do |config|
    ...
    config.ssh.forward_x11 = true
end
```

###Boot the Vagrant machine
```bash
vagrant up
```

###SSH into the machine
```bash
vagrant ssh
```
If you want to use x11 forwarding:
```bash
vagrant -X ssh
```

###Synced Folders
To work in a folder shared between the virtual and the local machine go to **/vagrant**
```bash
cd /vagrant
```
The files here will be located in the local machine in **[DirName]**

###Terminate the machine
Back in your host machine type:
```bash
vagrant destroy
```