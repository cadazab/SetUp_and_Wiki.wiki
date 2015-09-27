## Basic operations with Vagrant

To search a box (work environment), use the next [link](https://atlas.hashicorp.com/boxes/search).

###Initialize 
It is recommend to create a new folder, and then start the virtual environment within
```bash
mkdir [DirName]
cd [DirName]
vagrant init
```

###Add a box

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
