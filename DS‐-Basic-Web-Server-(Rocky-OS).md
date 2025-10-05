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