# Challenges-In-Course
# Top Challenges on the Course

## 1. Not Understanding Key Commands for AWS Instances and Virtual Machines

**Status:** In Progress

**Challenge:** One of the most challenging parts of the course was getting familiar with the key commands used to manage AWS instances and virtual machines. Initially I found it difficult to remember which commands to use and when, particularly around SSH connections, file transfers, and managing running processes on the VM.

**Key commands I struggled with:**
- `ssh -i ~/.ssh/key.pem ubuntu@<ip>` - connecting to an EC2 instance via SSH
- `scp -i ~/.ssh/key.pem file.txt ubuntu@<ip>:~/` - copying files to the VM
- `chmod 400 key.pem` - setting correct permissions on the key file before SSH
- `sudo systemctl restart nginx` - restarting Nginx after config changes
- `pm2 start index.js` - running a Node app in the background
- `sudo apt update && sudo apt upgrade -y` - updating the VM before installing software

**How I solved it / What I tried:** I made a note of each command as I used it throughout the course and kept a personal cheatsheet to reference. Repeating the deployment process multiple times also helped reinforce the commands through practice.
