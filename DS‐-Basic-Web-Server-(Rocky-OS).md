## Installing a Simple Rocky OS Web Server 

Login to **champuser** --> password: Ch@mpl@1n!25

### Create a new user with my own password

* sudo useradd -m daniel && sudo passwd daniel

### Add **daniel** to the wheel group (Rocky's "admin" group)

* sudo usermod -aG wheel daniel

### Change my root account password from champlain password

* sudo passwd root

### Change the system hostname to whatever is appropriate 

* sudo hostnamectl set-hostname scottVM (or scottCA whichever I want)
* exit

***
## Setup Apache/HTTPD

* ip addr
* ping -c1 google.com

**IF SUCCESSFUL INSTALL APACHE/HTTPD** 

* dnf install -y httpd (might take a while)

### **Enable** the HTTP Daemon (HTTPD) and **start** the Apache/HTTPD service and check **status** (1-line)

* sudo systemctl enable httpd && sudo systemctl start httpd && sudo systemctl status httpd | grep -i "active"

### Allow HTTP through the firewall

* sudo firewall-cmd --permanent --add-port=80/tcp (should display success)
* sudo firewall-cmd --reload

### Verify the firewall is open
* sudo firewall-cmd --query-port=80/tcp

## Testing My Server

* ip addr
* sudo curl -s http://10.0.17.14 | grep -i "powered by rocky linux"

### Prepare Rocky to use apps like a web browser

* sudo dnf install -y dnf-plugins-core
* sudo dnf install -y epel-release
* sudo dnf config-manager --set-enabled crb
* sudo dnf update -y (takes a awhile)
* sudo dnf install -y lynx
* sudo lynx http://10.0.17.14

