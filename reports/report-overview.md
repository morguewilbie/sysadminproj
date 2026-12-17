# Report Overview

Compliance scans were run on both Linux servers (`ponyboy` and `johnnycade`) and one Windows server `dallas` before and after hardening to highlight compliance progress after running the hardening playbooks. This directory contains reports from each of the aforementioned servers and are consolidated in this document.

## Ponyboy


## Dallas

![alt text](../assets/dallas-preharden.png)
HardeningKitty was used for compliance scans on this Windows machine. Prior to executing the hardening playbook, `dallas` earned a **HardeningKitty score of 3.51**, and a calculated **compliance score of 30.48%** (146 passed/479 total checks).

![alt text](../assets/dallas-postharden.png)
After running the hardening playbook, `dallas` earned a **HardeningKitty score of 5.59**, and a calculated **compliance score of 88.56%** (426 passed/481 total checks), passing the compliance requirement of 85%. 

## Johnnycade

![alt text](../assets/johnny-preharden.png)
Prior to executing any hardening, `johnnycade` earned an **OpenSCAP score of 51.7%**.

![alt text](../assets/johnny-postharden.png)
After executing multiple iterations of hardening, `johnnycade` achieved an **OpenSCAP score of 80.51%**.

# Sodapop

No scans were run on `sodapop`.