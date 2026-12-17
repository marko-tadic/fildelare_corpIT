# Task 4

## Filesharing to Windows/macOS using Samba

To support the employees still using Windows or Mac, I configured Samba on `corpit-nfs-server` on the same underlying directory (`/srv/nfs/shared`) so everyone (Oracle Linux, Windows or MacOS) can read, write and collaborate on files in real time. 

## Step by step implementation

### 1. Installing Samba

On `corpit-nfs-server`, I installed the Samba server and client utilities:
```bash
sudop dnf install -y samba samba-common samba-client
```

### 2. Create a dedicated samba user and group permissions.

Samba maintains its own password database separate from standard Linux system accounts. To avoid permission conflicts between NFS users and SMB users:
    1. I created a `sambashare` group and a system user `smbuser` (without shell login access) belonging to both `sambashare` and the existing `nfsshare` group.
```bash
sudo groupadd sambashare
sudo useradd -M -s /sbin/nologin -G sambashare,nfsshare smbuser
``` 
    2. I set a Samba password for ``smbuser`:
```bash
sudosmbpasswd -a smbuser
```

### 3. Configure `/etc/samba/smb.conf`

After backing up the original `/etc/samba/smb.conf`, I added the `corpit_delad` share definition pointing directly to the NFS export directory (/srv/nfs/shared):

```bash
[corpit_delad]
   comment = CorpIT Shared Folder
   path = /srv/nfs/shared
   browseable = yes
   writable = yes
   guest ok = no
   valid users = @sambashare
   force group = nfsshare
   create mask = 0664
   directory mask = 0775
```

- `path = /srv/nfs/shared`: Ensures both NFS and Samba point to the exact same physical directory on the server.
- `valid users = @sambashare` & `guest ok = no`: Restricts access to authenticated Samba users only.
- `force group = nfsshare`: Forces all files and folders created via Windows/macOS to inherit the `nfsshare` group ownership so Linux NFS clients can immediately read and edit them. 
- `create mask = 0664` & `directory mask = 0775`: Guarantees group write permissions on newly created files and subdirectories.

I verified the configuration syntax using:
```bash
testparm -s
```

### 4. Configure ACLs, Firewall, and SELinux

Because Oracle Linux enforces strict permissions, firewall rules, and SELinux policies by default, three additional steps were required:

1. **Access Control Lists (ACLs)**: Applied default group ACLs on `/srv/nfs/shared` so new files automatically grant `rwx` access to `nfsshare`:
```bash
sudo setfacl -R -m g:nfsshare:rwx /srv/nfs/shared
sudo setfacl -R -d -m g:nfsshare:rwx /srv/nfs/shared
```

2. **Firewall (firewalld)**: Allowed SMB traffic through the host-only network:
```bash
sudo firewall-cmd --permanent --add-service=samba
sudo firewall-cmd --reload
```

3. **SELinux**: Labeled the shared directory with `samba_share_t` and enabled Samba read/write export policies:
```bash
sudo semanage fcontext -a -t samba_share_t "/srv/nfs/shared(/.*)?"
sudo restorecon -Rv /srv/nfs/shared
sudo setsebool -P samba_export_all_rw on
```

### 5. Enable and Start Samba Services

Finally, I started and enabled both `smb` (file sharing) and `nmb` (NetBIOS name resolution):
```bash
sudo systemctl enable --now smb nmb
```

 Verification & Troubleshooting
- **Local verification**: Tested authenticating and uploading a file locally via `smbclient//localhost/corpit_delad -U smbuser` and verified active sessions and user IDs with `sudo smbstatus`
- **Windows Host connection** Connected with Windows File Explorer via `\\192.168.56.28\corpit_delad` using `smbuser`
- **Cross-platform sync** Created and edited files from Windows File Explorer and verified via `ls -la /mnt/nfs_shared` on `corpit-nfs-client1` and `corpit-nfs-client2` that the changes appeared immediately across all systems.
- **Troubleshooting note** During setup, I initially pointed Samba to `/srv/nfs/share` instead of `/srv/nfs/shared` and used `force user = nobody`, which caused write denials once switched to the `nfsshare`-owned directory. Inspecting `smbstatus` and `/etc/exports` revelead the UID mismatch, which was resolved by removing `force user = nobody`, adding `smbuser` to `nfsshare`, applying `setfacl`, and clearing cached Windows SMB sessions (`net use * /delete /y`)

In accordance with the lab instructions for Task 4, an LLM was used as a guide and troubleshooting partner to structure the `smb.conf` settings, configure SELinux contexts (`samba_share_t`), and debug cross-protocol ACL permissions between NFS and Samba.
