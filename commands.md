# Command Log

| Command | Where | What it does | Why I used it |
|---|---|---|---|
| `ssh honeypi4@192.168.1.188` | Mac | Connects to the Pi over SSH (`user@address`) | Control the Pi from my laptop |
| `sudo apt update && sudo apt full-upgrade -y` | Pi | Refreshes the software list, then installs all updates (`-y` auto-answers yes). `&&` runs the second command only if the first succeeds | Start from a fully patched system |
| `ssh-keygen -t ed25519` | Mac | Generates a key pair; `-t` picks the key type, ed25519 is modern and secure | Set up key-based login |
| `ssh-copy-id honeypi4@192.168.1.188` | Mac | Copies my public key to the Pi's `authorized_keys` | So the Pi recognizes my key |
| `sudo nano /etc/ssh/sshd_config.d/00-hardening.conf` | Pi | Opens the nano editor as admin to create an SSH server config. Added `PasswordAuthentication no` and `PermitRootLogin no` | Block password and root logins over SSH |
| `sudo sshd -t` | Pi | Checks the SSH config for errors without applying it, if nothing comes back then no errors | Avoid breaking SSH with a typo |
| `sudo sshd -T \| grep -i passwordauthentication` | Pi | `-T` prints the active settings, `\|` (pipe) sends them to `grep`, which searches, ignoring case (`-i`) | Confirm passwords are really off |
| `sudo systemctl restart ssh` | Pi | Restarts the SSH service so the new settings take effect | Apply the config |
| `ssh -o PubkeyAuthentication=no honeypi4@192.168.1.188` | Mac | `-o` sets an option, here turning key login off for one attempt | Prove password login is blocked |
| `passwd` | Pi | Changes the user's password | Replace a password that was exposed |
| `exit` | Both | Closes the SSH session | Return to my own machine |
| `sudo shutdown now` | Pi | Safely shuts down system, stops services, saves pending data to disk, then halts, `now` skips default minute wait | Avoid corrupting SD card when unplugging Pi |
| `sudo apt install ufw -y` | Pi | Installs `ufw` (Uncomplicated Firewall) | Raspberry Pi OS Lite doesn’t come with a firewall set up |
| `sudo ufw default deny incoming` | Pi | Blocks all incoming connections unless a rule allows them | Ensures forgotten services will be blocked |
| `sudo ufw default allow outgoing` | Pi | Lets the Pi make outgoing connections freely | Allows me to still install updates |
| `sudo ufw allow from 192.168.1.0/24 to any port 22 proto tcp` | Pi | Allows incoming SSH (port 22, TCP) only from devices on my home network | Allows me to keep my SSH access |
| `sudo ufw enable` | Pi | Turns the firewall on | A firewall is useless if it’s not on |
| `sudo ufw status verbose` | Pi | Shows whether it’s active, the defaults, and the rules | Allows me to check my work |
| `sudo ss -tlnp` | Pi | Lists listening TCP ports and the programs that own them (`-t` TCP, `-l` listening, `-n` numeric, `-p` process) | Check what’s exposed; only SSH was listening |
# Git Commands

| Command | Where | What it does | Why I used it |
|---|---|---|---|
| `git clone https://github.com/gsayegh2004/Raspberry_Pi_Honeypot.git` | Mac | Downloads a copy of my GitHub repo to my computer | Work on the project locally |
| `cd Raspberry_Pi_Honeypot` | Mac | Changes into the repo folder | Git commands only work inside the repo |
| `git add README.md commands.md` | Mac | Stages the files, marking them for the next commit | Choose which changes to save |
| `git commit -m "message"` | Mac | Saves a snapshot of the staged changes with a message | Create a record of what changed |
| `git push` | Mac | Uploads my commits to GitHub | Back up the work and publish it |
| `git status` | Mac | Shows which files are changed or staged | Check where I am before committing |
