# Internal File Sharing solution for CorpIT

## Background
CorpIT is migrating away from cloud-based SaaS services to strengthen its IT sovereignty and reduce reliance on external providers. The company has already replaced Windows with Oracle Linux and Microsoft Office with LibreOffice. 

## My task as system administrator
The goal of this project is to replace Microsoft OneDrive with an on-premises, self-hosted solution for file management and folder sharing. All company data will be stored and managed exclusively on CorpIT's own servers.

## Architecture & Overview

The infrastructure runs on three Oracle Linux virtual machines managed via **Vagrant** and provisioned automatically with **Ansible**, bridged to a Windows host machine:
![Infrastructure](images/structure.png)
