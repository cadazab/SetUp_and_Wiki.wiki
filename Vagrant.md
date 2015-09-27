## Basic operations with Vagrant

To search a box (work environment), use the next [link](https://atlas.hashicorp.com/boxes/search).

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

###Boot a Vagrant environment
```bash
vagrant up
```

