# Internal File Sharing solution for CorpIT

## Background
CorpIT is migrating away from cloud-based SaaS services to strengthen its IT sovereignty and reduce reliance on external providers. The company has already replaced Windows with Oracle Linux and Microsoft Office with LibreOffice. 

## My task as system administrator
The goal of this project is to replace Microsoft OneDrive with an on-premises, self-hosted solution for file management and folder sharing. All company data will be stored and managed exclusively on CorpIT's own servers.

## Architecture & Overview

The infrastructure runs on three Oracle Linux virtual machines managed via **Vagrant** and provisioned automatically with **Ansible**, bridged to, in my case, a Windows host machine:
![Infrastructure](images/structure.png)
- `corpit-nfs-server`: Central file server exporting the shared directory over NFS (for Linux clients) and **Samba** (for Windows/macOS hosts).
- `corpit-nfs-client1` & `corpit-nfs-client2`: Oracle Linux workstations that automatically mount the shared directory at `/mnt/nfs_shared`.
- Host Machine (Windows/macOS): Connects to the same underlying directory over SMB via `\\192.168.56.28\corpit_delad`

## Key technical highlights

- **Automated Setup**: A single `VagrantFile` spins up all three Oracle Linux VMs, and **Ansible** handles the heavy lifting, installing packages, setting up NFS exports and mounting the shared folder automatically.
- **Seamless file sharing**: Both NFS and Samba point to the exact same folder (`/srv/nfs/shared`). By using a shared nfsshare group, Sambas `force group` setting, and default Linux ACLs (`setfacl`), files created on Windows can be edited on Linux right away--and vice versa.
- **Locked down & secure**: The firewall only allows the exact NFS and Samba services needed, and SELinux (`samba_share_t`) is properly configured so Oracle Linux stays protected without blocking file access.

## Screenshots

![Vagrant Status](images/vagrantstatus.png)
- *Vagrant status*
---
![Ansible Status](images/ansiblestatus.png)
- *Ansible status*
---

![Cross-platform](images/sambatest.png)
![Sync](images/corpittest.png)
- *Files created on either client appear immediately in Windows File Explorer, and vice versa*

*LLM has been used for troubleshooting and improving visual layout*
