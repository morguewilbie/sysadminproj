# Successes
- Sharing the Proxmox console
    - For simplicity, our team chose to share Maya's Proxmox cluster, setting up all final project systems across the nodes set up for this class's labs. By doing so, all of our machines were in the same network and didn't pose any additional problems to our setup.
- Separate Server for Graylog
    - A fourth server is not outlined as a requirement in the instructions, but setting up `sodapop` as our separate and centralized logging server helped us keep our system functions organized.

# Challenges
- Iteratively Changing the Playbook
    - Running the playbook for `dallas` took ~30 minutes and our initial tests would be interrupted because some hardening steps would stop our Ansible Controller (`sodapop`) from accessing the target system.
- Reaching Compliance
  - After running the hardening playbook and attempting to modify it to reach greater compliance, `johnnycade` only reached 80.51% compliance on its OpenSCAP report. While this score was a significant improvement from the baseline, attempting to increase this score took a lot of time and didn't make much of a difference, and our score improvement capped around 80%. 

# What We Would Do Differently
- Intentional Configuration
    - This project contains multiple "bandaid fixes" and design decisions prioritizing efficient setup. This setup required specific hardening steps to be skipped in our playbook (such as those relating to WinRM). 

# Recommendations
- Document
    - Students taking this class in the future should seriously consider taking professional and thorough documentation when completing each lab. Each of this class's labs were technically challenging and having documentation for accomplish each could be impressive in a portfolio. 
- Explore Proxmox
    - Students are given access to a Proxmox instance with generous resources for the duration of the semester. While lab resources will be deployed in this environment, they will only take up one or two nodes and won't use much space. Students should consider using this opportunity to familiarize themselves with Proxmox by deploying additional machines and experimenting with networking configurations.