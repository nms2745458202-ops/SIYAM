Skip to content
Install GitHub Mobile for Android
GitHub Mobile for Android
Navigation Menu

 You signed in with another tab or window. Reload to refresh your session.
Ehmunna
Reverse-engineering-any-website-
Repository navigation
Code
Issues
Pull requests
Actions
Ehmunna
Reverse-engineering-any-website-
Public
About
No description, website, or topics provided.
Resources
Readme
Activity
Stars
4 stars
Watchers
0 watching
Forks
0 forks
Report repository
Ehmunna
Ehmunna
last week
Name	
README.md
last week
Repository files navigation
README
Reverse Engineering Any Website
Analyze any website and recreate it (design, layout, UI, colors, animations, functionality) using OpenCode with the REA MCP Tool inside Ubuntu (proot-distro) on Termux.

Requirements
Termux installed on your Android device
Ubuntu installed via proot-distro
OpenCode installed inside Ubuntu
REA MCP Tool configured in OpenCode
Step-by-Step Guide
Step 1: Login to Ubuntu
proot-distro login ubuntu
Step 2: Start OpenCode
opencode
Step 3: Paste the Prompt
Replace https://example.com with the website you want to clone:

Use the REA MCP Tool to thoroughly analyze this website: https://example.com

After analyzing it, recreate the exact same website with identical design, layout, UI, colors, animations, and functionality. Build a fully working, responsive website that looks and behaves as closely as possible to the original.
Wait until OpenCode finishes building the website.

📂 Copy the Project to Your Phone Storage
Step 4: Exit Ubuntu and Termux
Exit from Ubuntu, then exit Termux.

Step 5: Allow Storage Access
Open Termux again and run:

termux-setup-storage
Tap Allow when the permission popup appears.

Step 6: Login to Ubuntu Again
proot-distro login ubuntu
Step 7: Copy the Project Folder
cp -r /root/devyasin-site /sdcard/Download/
📁 Replace devyasin-site with your actual project folder name.

Your website files will now be in your phone's Download folder.

✅ Summary
Step	Action
1	proot-distro login ubuntu
2	opencode
3	Paste the prompt with the target URL
4	Exit Termux
5	termux-setup-storage
6	proot-distro login ubuntu
7	cp -r /root/<project-folder> /sdcard/Download/
⚠️ Disclaimer
Use this only for learning and personal projects. Do not copy or publish other people's websites, content, or branding without permission.

Releases
No releases published
Contributors
1
 (1)
@Ehmunna
EhmunnaEH MUNNA
Footer
© 2026 GitHub, Inc.
Footer navigation
Terms
Privacy
Security
Status
Community
Docs
Contact
Manage cookies
Do not share my personal information
# SIYAM
