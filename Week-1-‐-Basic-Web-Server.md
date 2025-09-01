# Installing a Simple Rocky Linux Web Server (on Proxmox)

A step-by-step guide for setting up a basic Apache HTTP server on Rocky Linux via CLI, intended for Proxmox virtual environments.

## 1. Power on and Login

1. In Proxmox, select your Rocky VM and power it on.
2. Login using default credentials:
   - Username: champuser
   - Password: (see Canvas homepage)

## 2. Basic System Cleanup & User Setup

Create a new user:
sudo useradd -m YourFirstName
sudo passwd YourFirstName

Add your user to the wheel (admin) group:
sudo usermod -aG wheel YourFirstName

Change root password:
sudo passwd root

Set the hostname:
sudo hostnamectl set-hostname YourLastNameVM

Log out:
exit

Log back in with your new user. You should see something like:
[YourFirstName@YourLastNameVM ~]$

## 3. Network Check

Check your IP address:
ip addr

Look for a non-loopback IP like 10.0.17.28/24

Test internet connectivity:
ping -c1 google.com

Should return 0% packet loss.

## 4. Install Apache (HTTPD)

Install Apache:
sudo dnf install -y httpd

Enable, start, and check Apache status:
sudo systemctl enable httpd && sudo systemctl start httpd && sudo systemctl status httpd | grep -i "active"

Look for output showing "active (running)"

## 5. Configure the Firewall

Allow HTTP port 80:
sudo firewall-cmd --permanent --add-port=80/tcp

Reload the firewall:
sudo firewall-cmd --reload

Verify the port is open:
sudo firewall-cmd --query-port=80/tcp

Should return: yes

## 6. Test the Web Server

Test Apache using curl:
curl -s http://Your_IP_Here | grep -i "powered by rocky linux"

Should return a line showing "powered by Rocky Linux"

## 7. Prepare for CLI Web Browsing

Install required packages:
sudo dnf install -y dnf-plugins-core
sudo dnf install -y epel-release
sudo dnf config-manager --set-enabled crb
sudo dnf update -y
sudo dnf install -y lynx

## 8. View Apache Page with Lynx

Launch lynx browser:
lynx http://Your_IP_Here

Use arrow keys to navigate. You should see the Apache default test page and read the first two sentences.

## 9. Troubleshooting

View Apache logs if needed:
sudo journalctl -u httpd

You now have a running web server on Rocky Linux.
