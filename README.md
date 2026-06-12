# LIinux-Git-Notes
  Linux Basics
What is Linux?

Linux is an operating system used mostly in servers, cloud systems, and DevOps work.
If you want to work in DevOps, Linux is a must.

📁 Basic File & Folder Commands
Where am I right now?
pwd

Shows your current location in the system.

See files in a folder
ls
ls -l
ls -a

Used to list files and folders.

Move between folders
cd folder_name
cd ..
cd ~

Used for navigation.

Create folder
mkdir folder_name
Create file
touch file.txt
Delete file or folder
rm file.txt
rm -rf folder_name
📄 Viewing files
cat file.txt
nano file.txt
less file.txt
cat → quickly view file
nano → edit file
less → scroll file
⚙️ System commands
whoami
uname -a
top
clear
who you are logged in as
system information
running processes
clear screen
 Process commands
ps aux
kill -9 PID

Used to see and stop running processes.

🌐 Networking (basic DevOps use)
ping google.com
curl http://localhost:5002

Used to check internet or API responses.

 Installing packages (Ubuntu)
sudo apt update
sudo apt install nginx

Used to install software on Linux.

Git Basics
What is Git?

Git is a tool that tracks changes in your code.
So you don’t lose history and can go back anytime.

What is GitHub?

GitHub is just a website where you store your Git projects online.

🔧 Basic Git Flow
write code → add → commit → push → GitHub
Start Git in project
git init
Check status
git status

Shows what changed in your project.

Add files
git add .

Adds all files to staging area.

Save changes
git commit -m "first commit"

Saves a snapshot of your code.

Connect to GitHub
git remote add origin https://github.com/username/repo.git
Send code to GitHub
git push -u origin main
Download project from GitHub
git clone https://github.com/username/repo.git
Get latest changes
git pull
Branching (very useful)
git checkout -b feature

Creates a new branch.

Merge branch
git merge feature
 Simple Git concept
Working folder → Staging → Commit → GitHub
 Real daily workflow

Most of the time you only use:

git add .
git commit -m "update"
git push

 Quick interview answers
What is Linux?

Linux is an operating system used for servers and development work.

What is Git?

Git is a tool used to track changes in code.

What is GitHub?

GitHub is a cloud platform where we store Git repositories.
