# Overview
Our project serves as a multi-server environment utilizing Windows and Linux environments to demonstrate centralized logging and automated hardening using Ansible.

# Table of Contents
- [System Security Plan (SSP)](https://byu.box.com/s/nfjxtn1cob0fv1vymenoq5qf6j0qkcmw)
- [Architecture Diagram](https://byu.box.com/s/sd7n50lwg1qq0ztw9xibdmznetreynlx)
- [Compliance Scan Reports](reports/report-overview.md)
- Automation Packages
    - [Dallas](dallas/hardening.yaml)
    - [Ponyboy](ponyboy/hardening.yaml)
    - [Johnnycade](johnnycade/hardening.yaml)
- [Demonstration Video](https://byu.box.com/s/80s4tfb68ni3ouzscvs0rqff2921lq65)
- [Lessons Learned](lessons-learned.md)

# Recreating this Environment
![alt text](assets/Architecture-Diagram.png)
The following instructions outline how to recreate our environment from Proxmox, server by server:

## Ponyboy
1. Install the [Ubuntu 22.04.05 ISO](https://releases.ubuntu.com/jammy/) on Proxmox and go through configuration.
2. Download the [SCAP Security Repo](https://github.com/ComplianceAsCode/content)
```
wget https://github.com/ComplianceAsCode/content/releases/download/v0.1.79/scap-security-guide-0.1.79.zip
unzip scap-security-guide-0.1.79.zip
```

## Dallas
1. Install the [Windows Server 2022 ISO](https://www.microsoft.com/en-us/evalcenter/download-windows-server-2022) on Proxmox and complete initial configuration.
2. Download the [HardeningKitty Repo](https://github.com/scipag/HardeningKitty) and import.
```
Import-Module .\HardeningKitty.psm1
```
3. Download and extract [Winlogbeat](https://www.elastic.co/docs/reference/beats/winlogbeat/winlogbeat-installation-configuration) into C:\Program Files\Winlogbeat and in the new directory, run to install the service.
```
cd "C:\Program Files\Winlogbeat"
.\install-service-winlogbeat.ps1
```
4. Test connectivity with `Sodapop` and configure `winlog.yaml`
```
ping 172.19.9.101

Inside winlog.yml:
winlogbeat.event_logs:
  - name: Application
  - name: Security
  - name: System

output.logstash:
  hosts: ["172.19.9.101:5044"] 
```
5. Start the Winlogbeat service.
```
Start-Service winlogbeat
```

## Johnnycade
1. Install the [Ubuntu 22.04.05 ISO](https://releases.ubuntu.com/jammy/) on Proxmox and go through configuration.
2. Update and install necessary dependencies and organize environment for hardening.
```
sudo apt update
sudo apt install -y git curl unzip wget python3 rsyslog libopenscap8 docker.io
sudo systemctl enable --now docker
mkdir cis
cd ~/cis
```
3. Download the [SCAP Security Repo](https://github.com/ComplianceAsCode/content)
```
wget https://github.com/ComplianceAsCode/content/releases/download/v0.1.79/scap-security-guide-0.1.79.zip
unzip scap-security-guide-0.1.79.zip
```
4. Download [Docker Security Bench](https://github.com/docker/docker-bench-security)
5. If hardening has been run, explicitly add a ufw rule to allow outbound traffic to `Sodapop`.
```
sudo ufw allow out to 172.19.9.101 port 5140 proto tcp
```
6. Configure ryslog for forwarding to `Sodapop`.
```
echo '*.* @@172.19.9.101:5140' | sudo tee /etc/rsyslog.d/60-graylog.conf
sudo systemctl restart rsyslog
```

## Sodapop
1. Install the [Ubuntu 24.04 ISO](https://releases.ubuntu.com/noble/) and complete configuration
2. Install Ansible, [Graylog](https://go2docs.graylog.org/current/downloading_and_installing_graylog/installing_graylog.html), and dependencies.
```
sudo apt update
sudo apt install -y ansible python3-winrm git sshpass
ansible-galaxy collection install ansible.windows:2.7.0
ansible-galaxy collection install community.windows:2.1.0
```
3. Clone this project repo
```
cd sysadminproj/sodapop
nano .env
```
4. Initialize Graylog and note initial startup credentials
```
sudo docker compose up -d
sudo docker compose logs graylog | grep -i password
```
5. Continue Graylog configuration on the running web interface at `172.19.9.101:9000`.