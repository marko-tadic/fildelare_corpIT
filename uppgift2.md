# Task 2 - Vagrant

Using Visual Studio Code, I installed Vagrant and configured the file like this: 
```
Vagrant.configure("2") do |config|
  config.vm.box = "oraclelinux/10"
  config.vm.box_url = "https://oracle.github.io/vagrant-projects/boxes/oraclelinux/10.json"

  config.vm.provider "virtualbox" do |vb|
    vb.memory = "1024"
    vb.cpus = 1
  end

  config.vm.synced_folder ".", "/vagrant", disabled: true

  config.vm.define "corpit_nfs_server" do |s|
    s.vm.hostname = "corpit-nfs-server"
    s.vm.network "private_network", ip: "192.168.56.28"
    s.vm.provider "virtualbox" do |vb|
      vb.memory = "1024"
      vb.cpus = 1
    end
  end

  config.vm.define "corpit_nfs_client1" do |s|
    s.vm.hostname = "corpit-nfs-client1"
    s.vm.network "private_network", ip: "192.168.56.243"
    s.vm.provider "virtualbox" do |vb|
      vb.customize ["modifyvm", :id, "--nictype2", "virtio"]
    end
  end

  config.vm.define "corpit_nfs_client2" do |s|
    s.vm.hostname = "corpit-nfs-client2"
    s.vm.network "private_network", ip: "192.168.56.201"
    s.vm.provider "virtualbox" do |vb|
      vb.customize ["modifyvm", :id, "--nictype2", "virtio"]
    end
  end
end
```

### Configuration Notes
* **Resources:** Configured the VirtualBox VMs to be lightweight with `1024 MB` of memory and a single vCPU.
* **Synced Folders:** Disabled automatic folder sharing between the host computer and the virtual machines.
* **Networking:** Used the `192.168.56.0/24` subnet, as it is VirtualBox's default for host-only networks, and assigned static IP addresses to the server and the two clients.
* **NIC Type:** Set `nictype2` to `virtio` on the clients for faster network performance and lower CPU usage (`nictype2` refers to the second Network Interface Card, and `virtio` stands for virtualization I/O, a paravirtualization standard).

### Running the Environment
To spin up and verify all three virtual machines from the terminal:
1. Run `vagrant up` to download the box and create the VMs in VirtualBox.
2. Run `vagrant status` to confirm that all three machines are running.
