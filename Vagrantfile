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