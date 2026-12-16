# Successes

# Challenges
- Iteratively changing the hardening playbook for `dallas`
    - Running the playbook took ~30 minutes and our initial tests would be interrupted because some hardening steps 

# What We Would Do Differently
- Security-focused configuration
    - This project contains multiple "bandaid fixes" and design decisions prioritizing efficient setup (i.e. NTLM/WinRM for the connection between `sodapop` and `dallas`) rather than full security. This setup required specific hardening steps to be skipped, and 

# Recommendations