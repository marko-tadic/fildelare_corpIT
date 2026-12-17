# Task 1 - NFS server and Linux clients. 
I've cloned an already existing VM 3 times and set up one of them as a NFS server for CorpIT and the other two into clients. I modified the VMs to constrain the resources for both the NFS server and the client by using VBoxManage to reduce stress on the host computer. I gave them minimal configuration, removed the graphics as to only run them headless and verified it by doing: 
```bash
VBoxManage showvminfo <VMname> | grep -Ei 'memory|cpus|vram'
```

I set up the NFS with a directory under /srv to share the data
```bash
sudo mkdir -p /srv/nfs/share
sudo chown $USER:$USER /srv/nfs/share
```
Then added my clients ip address so they are allowed to connect to the NFS server in /etc/exports. Because there are two clients I added them both with
```bash
/srv/nfs/share <ip_address>(rw,sync,no_subtree_check) <ip_address>(rw,sync,no_subtree_check)
``` 
and opened the firewall to the NFS service
```bash
sudo firewall-cmd --permanent --add-service=nfs
```

On the client side, I installed NFS and mounted the servers shared folder to read and write file to it. 
```bash
sudo dnf install -y nfs-utils
sudo mkdir -p /mnt/nfs/share
sudo mount -t nfs <server_ip>:/srv/nfs/share /mnt/nfs/share
```

and made the mount permanent by adding it to /etc/fstab.

