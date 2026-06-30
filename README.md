# Devops_2026
To learn DevOps with AI in 2026
1. Setup Environment 
 Before starting any tool or programing language, go with the pre-installation steps, configuration setup.
 To start Devops learning process it requires atleast 50GB Storage space to install and setup the Docekr, kubernetes, Terraform, VSCode, WSL etc.
 We will analyze your C: drive first. We will not delete anything blindly.
Step 1 (10 minutes): Check Storage Usage
Go to:

Settings → System → Storage

Take screenshots of these pages:

Storage Overview
Installed Apps
Temporary Files

Step 2 (5 minutes): Empty the Recycle Bin

Right-click Recycle Bin → Empty Recycle Bin

Sometimes this alone frees several GB.

Step 3 (10 minutes): Disk Cleanup
Press Windows Key
Search Disk Cleanup
Select C: Drive
Click Clean up system files
Select:

✅ Temporary Internet Files

✅ Temporary Files

✅ Windows Update Cleanup

✅ Delivery Optimization Files

✅ DirectX Shader Cache

✅ Thumbnails

✅ Windows Error Reporting

❌ Don't select Downloads unless you're absolutely sure.

After cleaning, restart your laptop.

Step 4 (10 minutes): Check Large Folders

Open File Explorer and check the size of these folders:

Downloads
Desktop
Documents
Videos
Pictures

Move large videos or installers to another drive if possible.

Step 5 (15 minutes): Check Installed Software

Open:

Settings → Apps → Installed Apps

Sort by Size.

Take a screenshot of the top 20 largest applications.

Don't uninstall anything until I review it. Some applications (like Docker, WSL, or development tools) are important for our journey.

Step 6 (10 minutes): Check Docker Usage

Open PowerShell and run:

docker system df

Then run:

docker images

And:

docker ps -a