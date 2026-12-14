# SSH Attack and Detect: Failed Login Simulation

A small home lab project: simulate failed SSH logins against my own Linux VM , find them in the logs , and count them with a script.

# Goal
Show what a brute-force style login attempt looks like in a log , and turn the detection into a repeatable script.

# Environment
- Kali Linux in VirtualBox, on a NAT network
- Only my own machine was used (localhost)
- Tools: `systemctl`, `ssh`, `journalctl`, `grep`, `wc`, `bash`

# Steps

1. Setup: start the target
SSH was off at first, then started and confirmed listening on port 22.

`sudo systemctl start ssh` and `ss -tulpn | grep :22`

<img width="1920" height="347" alt="image" src="https://github.com/user-attachments/assets/3ff4b88c-0682-4f67-aa5c-214e1f333f47" />

<img width="1920" height="835" alt="image" src="https://github.com/user-attachments/assets/b4675f22-5f9c-4919-8756-2cacf353bb39" />

<img width="1280" height="185" alt="image" src="https://github.com/user-attachments/assets/541903b9-8094-49b4-8ed2-5e9e011dbad5" />


2. Attack: failed logins
I tried to log in as a user that does not exist (`fakeuser`) with wrong passwords. Two connections of three attempts each gave 6 failures.

`ssh fakeuser@localhost`

<img width="1280" height="557" alt="image" src="https://github.com/user-attachments/assets/5cfb93af-8518-45e3-a319-78c1fafc05a4" />


3. Detect: read the logs
`sudo journalctl -u ssh | tail -30`

The log recorded `Invalid user fakeuser` and a `Failed password` line for each attempt, all from the same source (`::1`, my own machine).

<img width="1920" height="901" alt="image" src="https://github.com/user-attachments/assets/99e2cb69-ea17-4811-b762-2d4872d322db" />


4. Measure: count the failures
`sudo journalctl -u ssh | grep "Failed password" | wc -l` returned **6**, matching the attempts I made.

<img width="1688" height="244" alt="image" src="https://github.com/user-attachments/assets/66e11389-8846-4389-b6b6-5e3dd8693260" />


5. Automate: a script
`scripts/count_fails.sh`:

```bash
#!/bin/bash
echo "Failed SSH logins:"
sudo journalctl -u ssh | grep -i "Failed password" | wc -l
```
<img width="1920" height="485" alt="image" src="https://github.com/user-attachments/assets/d3d1a484-3fd6-438c-91f2-ba45a1a1355e" />
<img width="1920" height="536" alt="image" src="https://github.com/user-attachments/assets/2aa6e6ce-bed9-4a3a-be29-33382263389a" />



6. Cleanup
SSH was stopped afterwards with `sudo systemctl stop ssh`.

<img width="1920" height="585" alt="image" src="https://github.com/user-attachments/assets/89ade82f-ec77-46e2-b70f-8d94507c8980" />


# What it means
Repeated failed logins for a nonexistent user from one source in a short time is the pattern of a brute-force attempt.

# How I would detect it in a real system
Count failed logins per source address over a time window and alert above a threshold (for example, 5 failures in a minute).

# How it could be hardened
- Use SSH keys instead of passwords
- Limit failed attempts and block repeat offenders
- Do not expose SSH to the internet unless needed

# What I learned
I learned how a failed SSH login appears in the server log, and how `journalctl`, `grep` and `wc -l` turn that log into a count a script can repeat.

# Next steps
Repeat the exercise across two machines so the logs show a real attacker address, then add a Windows version using Event Viewer.
