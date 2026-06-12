# LIinux-Git-Notes
 LINUX BASICS 
📌 What is Linux?

Linux = Operating system used on:

Servers 🌐
Cloud (AWS, VPS) ☁️
DevOps tools ⚙️

Almost all DevOps work happens on Linux.

📁 1. File & Directory Commands
📍 Show current location
pwd

👉 “Where am I?”

📍 List files
ls
ls -l
ls -a

👉 See files in folder

📍 Change directory
cd folder_name
cd ..
cd ~
📍 Create folder
mkdir my_project
📍 Create file
touch app.py
📍 Delete file/folder
rm file.txt
rm -rf folder_name
📄 2. File View Commands
cat file.txt
nano file.txt
less file.txt

👉 Read or edit files

⚙️ 3. System Commands
whoami        # current user
uname -a      # system info
top           # running processes
clear         # clean screen
🔥 4. Process Commands
ps aux        # running processes
kill -9 PID   # stop process
🌐 5. Networking (DevOps Important)
ping google.com
curl http://localhost:5002
📦 6. Package Install (Ubuntu)
sudo apt update
sudo apt install nginx


 GIT 
📌 What is Git?

Git = Version control system

👉 Tracks code changes

☁️ What is GitHub?

GitHub = Cloud storage for Git projects

🔧 BASIC GIT FLOW
Write Code → Git Add → Git Commit → Git Push → GitHub
📁 1. Start Git
git init

👉 Start tracking project

📌 2. Check status
git status

👉 Shows changes

➕ 3. Add files
git add .

👉 Add all files

💾 4. Commit changes
git commit -m "first commit"

👉 Save snapshot

🌐 5. Connect GitHub
git remote add origin https://github.com/username/repo.git
🚀 6. Push code
git push -u origin main
📥 7. Clone repo
git clone https://github.com/username/repo.git
🔄 8. Pull updates
git pull
🌿 9. Branching (VERY IMPORTANT)
git branch feature
git checkout feature

OR

git checkout -b feature
🔀 10. Merge branch
git merge feature
🧠 GIT SIMPLE UNDERSTANDING
Working Directory → Staging → Commit → Remote (GitHub)
🚀 REAL DEVOPS WORKFLOW
git add .
git commit -m "update"
git push
🔥 MOST IMPORTANT COMMANDS (MEMORIZE)
Linux:
ls, cd, mkdir, rm, cat, ps, top
Git:
git init
git add .
git commit -m ""
git push
git pull
git clone
🎯 INTERVIEW ONE-LINE ANSWERS
❓ What is Git?

👉 Version control system to track code changes.

❓ What is Linux?

👉 Open-source OS used in servers and DevOps.

❓ Why GitHub?

👉 Cloud platform to store and collaborate on Git projects.
