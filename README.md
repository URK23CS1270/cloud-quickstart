# cloud_quickstart
📊 Cloud Monitoring – VM with Startup Script (Apache)

Using Google Cloud Platform

💻 Step 1: Create VM Instance
Go to:Navigation Menu → Compute Engine → VM instances
Click Create Instance

⚙️ Step 2: Basic Configuration
Name: vm-apache
Region/Zone: keep default (e.g., us-central1-a)
Machine type: e2-micro (or default)

📜 Step 3: Add Startup Script
Scroll to Advanced options
Click Management → Startup script
Paste this script:
#!/bin/bash
apt-get update
apt-get install -y apache2
systemctl start apache2
systemctl enable apache2

🌐 Step 4: Allow HTTP Traffic
👉 While creating VM:
Tick ✅ Allow HTTP traffic

🚀 Step 5: Create Instance
Click Create

🌍 Step 6: Verify Apache Installation
After VM starts, go to VM instances page
Copy External IP
Open in browser:http://<EXTERNAL_IP>

✅ You should see: Apache2 Default Page (It works!)


📊 (Optional for Monitoring – if needed)
Go to: Navigation Menu → Monitoring
Open Dashboards
View VM metrics (CPU, memory, etc.)
✅ Final Outcome
VM created
Startup script executed automatically
Apache installed and running
Web page accessible via browser
📝 What to write

“A VM instance was created and a startup script was configured to automatically install and start the Apache web server. The installation was verified by accessing the VM via its external IP.”

if error:
SSH into VM and run:

sudo systemctl status apache2
If NOT running:
sudo apt update
sudo apt install -y apache2
sudo systemctl start apache2
sudo systemctl restart apache2

🌐 5. Try again
Open:http://35.221.46.47

✅ Expected Result
You should see:👉 “Apache2 Ubuntu Default Page – It works!”
