## **Task 3** Ansible

To automate the setup of an NFS server and two NFS clients, I used **Vagrant** (run from Windows) to provision three virtual machines in VirtualBox, and **Ansible** (run from WSL/Ubuntu) to handle all configuration:
- `corpit_nfs_server` (192.168.56.28) - Exports the /srv/nfs/shared directory
- `corpit_nfs_client1` (192.168.56.243) - Mounts the shared directory at /mnt/nfs_shared
- `corpit_nfs_client2` (192.168.56.201) - Mounts the shared directory at /mnt/nfs_shared

1. Starting the server and two clients with vagrant using `vagrant up` with either powershell or git bash in VScode.
2. Copied Vagrant's private SSH keys from `.vagrant/machines/...` to `~/.ssh/` in WSL and restricted file permissions with `chmod 600` so SSH would accept them.
3. Created `inventory.ini` defining the nfs_server and nfs_client groups along with shared variables (paths, group name and GID)

I structured the playbook (nfs.yml) into two separate plays:

**Play1:** Configure the NFS server (hosts: nfs_server)
```bash
- name: configure nfs server
  hosts: nfs_server
  become: true
  tasks:
    - name: install nfs utils
      ansible.builtin.yum:
        name:
          - nfs-utils
          - acl
        state: present
    
    - name: create nfs shared group
      ansible.builtin.group:
        name: "{{ nfs_group  }}"
        gid: "{{ nfs_gid }}"
        state: present
      
    - name: add vagrant user to shared group
      ansible.builtin.user:
        name: vagrant
        groups: "{{ nfs_group }}"
        append: true
    
    - name: create export dir
      ansible.builtin.file:
        path: "{{ nfs_export_path }}"
        state: directory
        owner: root
        group: "{{ nfs_group }}"
        mode: "2770"
    
    - name: group rwx on export directory
      ansible.posix.acl:
        path: "{{ nfs_export_path }}"
        entity: "{{ nfs_group }}"
        etype: group
        permissions: rwx
        state: present

    - name: default acl for files/dirs to inherit groups rwx
      ansible.posix.acl:
        path: "{{ nfs_export_path }}"
        entity: "{{ nfs_group }}"
        etype: group
        permissions: rwx
        default: true
        state: present

    - name: configure /etc/exports
      ansible.builtin.lineinfile:
        path: /etc/exports
        line: "{{ nfs_export_path }} {{ hostvars[item]['ansible_host'] }}(rw,sync,no_root_squash,no_all_squash)"
      loop: "{{ groups['nfs_client'] }}"
      notify: Re-export shares
    
    - name: enable and start nfs-server
      ansible.builtin.service:
        name: nfs-server
        state: started
        enabled: true
```

- Created the nfsshare group (GID 2000) and the export directory /srv/nfs/shared with the proper ownership and permissions
- Configured default ACLs on srv/nfs/shared so that all newly created files and subdirectories automatically inherit read and write permissions for the nfsshare group.
- Installed nfs-utils, started and enabled the NFS service, and allowed the required NFS services through the firewall (firewalld):
```bash
  - name: check if firewalld is active
      ansible.builtin.command: systemctl is-active firewalld
      register: firewalld_state
      changed_when: false
      failed_when: false
    
    - name: open nfs ports in firewalld
      ansible.builtin.firewalld:
        service: nfs
        permanent: true
        state: enabled
        immediate: true
      when: firewalld_state.stdout == "active"
```
- Added the export entry to /etc/exports by looping over groups[nfs_client] to grant access to both client IPs (rw,sync,no_root_squash,no_all_squash), paired with a handler that runs exportfs -ra whenever changes occur.
```bash
 handlers:
    - name: Re-export shares
      ansible.builtin.command: exportfs -ra
```

**Play 2:** Configure the NFS clients (hosts: nfs_client)
- Installed nfs-utils and created the matching nfsshare group (GID 2000) on both clients so the group ID aligns with the server.
- Created /mnt/nfs_shared and permanently mounted the server's NFS share using ansible.posix.mount (which also persists the mount in /etc/fstab.

The playbook was executed using:
```bash
ansible-playbook -i inventory.ini nfs.yml
```
## **Step by step below**

### Get started
1. Start the VMs (From PowerShell / Git Bash)
Navigate to the root project folder (`fildelare_corpIT`) and run
```bash
vagrant up
```

2. Prepare SSH keys (in WSL / Ubuntu):
```bash
mkdir -p ~/.ssh
cp .vagrant/machines/corpit_nfs_server/virtualbox/private_key ~/.ssh/nfs_server_key
cp .vagrant/machines/corpit_nfs_client1/virtualbox/private_key ~/.ssh/nfs_client1_key
cp .vagrant/machines/corpit_nfs_client2/virtualbox/private_key ~/.ssh/nfs_client2_key
chmod 600 ~/.ssh/nfs_*_key
```
3. Run the Ansible playbook (in WSL / Ubuntu):
```bash
cd Ansible
ansible-playbook -i inventory.ini nfs.yml
```

To verify a file created on client 1 is immediately accesible on client 2 (in WSL / Ubuntu):
```bash
ansible corpit_nfs_client1 -i inventory.ini -m shell -a "touch /mnt/nfs_shared/testfile.txt"
ansible corpit_nfs_client2 -i inventory.ini -m shell -a "ls -l /mnt/nfs_shared" 
```

