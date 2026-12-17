# Successes
- Sharing the Proxmox console
    - For simplicity, our team chose to share Maya's Proxmox instance, setting up all final project systems across the nodes set up for this class's labs. By doing so, all of our machines were in the same network and routed between one another easily and didn't pose any additional problems to our setup.

# Challenges
- Iteratively Changing the Playbook
    - Running the playbook for `Dallas` took ~30 minutes and our initial tests would be interrupted because some hardening steps would stop our Ansible Controller (`Sodapop`) from accessing the hardening system.
- Reaching Compliance
  - After running the hardening playbook and attempting to modify it to reach greater compliance, `Johnnycade` only reached 80% compliance on its OpenSCAP report.

# What We Would Do Differently
- Security-Focused configuration
    - This project contains multiple "bandaid fixes" and design decisions prioritizing efficient setup (i.e. NTLM/WinRM for the connection between `sodapop` and `dallas`) rather than full security. This setup required specific hardening steps to be skipped in our playbook.

# Recommendations
- Document
    - Students taking this class in the future should seriously consider taking professional and thorough documentation when completing each lab. Each of this class's labs were technically challenging and having documentation for accomplish each could be impressive in a portfolio. 
- Explore Proxmox
    - Students are given access to a Proxmox instance with generous resources for the duration of the semester