# Overview
Our project serves as a multi-server environment utilizing Windows and Linux environments to demonstrate centralized logging and automated hardening using Ansible.

# Table of Contents
- [System Security Plan (SSP)](https://byu.box.com/s/o7a79eyre9v8nmh82v5zy2em499yxxvv)
- Architecture Diagram
- [Compliance Scan Reports](reports\report-overview.md)
- Automation Packages
    - [Dallas](dallas\hardening.yaml)
    - [Ponyboy](ponyboy\hardening.yaml)
    - [Johnnycade](johnnycade\hardening.yaml)
- Demonstration Video
- [Lessons Learned](lessons-learned.md)

# Recreating this Environment
The following instructions outline how to recreate our environment from Proxmox, server by server:

## Ponyboy

## Dallas
1. Install the [Windows Server 2022 ISO](https://www.microsoft.com/en-us/evalcenter/download-windows-server-2022).
2. Configure with default settings.
3. Clone the [HardeningKitty Repo](https://github.com/scipag/HardeningKitty).
4. Run the initial scan and save result.
5. From the Ansible Controller (`sodapop`), clone the [Ansible Lockdown Repo](https://github.com/ansible-lockdown/Windows-2022-CIS).
6. Create a hardening playbook, noting disruptive controls that might remove connection/requiredfunctionality to skip
7. Run the playbook. 
8. Return to `dallas` and rerun the HardeningKitty scan, making sure to save the result as a different name compared to the baseline scan.

## Johnnycade

## Sodapop
1. Install xyz
