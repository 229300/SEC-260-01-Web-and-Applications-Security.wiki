### Set up Apache for Virtual Hosts

* sudo systemctl start httpd
* sudo systemctl enable httpd
* sudo systemctl status httpd

### Test that Apache works:
* sudo curl -s http://10.0.17.151/ | grep -i "powered by rocky linux"

### Create the vhosts webroot directory

* sudo -i
* cd /var/www/
* mkdir vhosts

### Create the first Virtual Host (last name)
* mkdir -p /var/www/vhosts/scott.com/html
* echo "Hello from scott.com" | sudo tee /var/www/vhosts/scott.com/html/index.html
***

### Interesting!
You could also do it manually:

If you prefer using a text editor, you could instead do:

* sudo vi /var/www/vhosts/scott.com/html/index.html
* Type: Hello from scott.com

**(echo | tee does it all at once)**
***

### Create Apache configuration file for Virtual host
* sudo vi /etc/httpd/conf.d/scott.com.conf

Should look like:
<img width="496" height="204" alt="image" src="https://github.com/user-attachments/assets/5be8270f-8019-4224-94e3-0ffcd624c135" />

### Restart Apache/HTTPD
* sudo systemctl restart httpd
* sudo systemctl status httpd

### Set up Second Virtual Host (first name)
* mkdir -p /var/www/vhosts/daniel.com/html
* echo "Hello from daniel.com" | sudo tee /var/www/vhosts/daniel.com/html/index.html

### Create Apache configuration file for Second Virtual host (first name)
* sudo vi /etc/httpd/conf.d/daniel.com.conf

Should look like:
<img width="499" height="209" alt="image" src="https://github.com/user-attachments/assets/3c337c2f-993b-4c22-b06d-2ccfff982bf2" />

### Restart Apache/HTTPD Again
* sudo systemctl restart httpd
* sudo systemctl status httpd

### Connect to the different sites and Power up Windows VM

### Editing Host File 

You can update the DNS names in the local Hosts file:

On Kali: Edit the /etc/hosts file

* sudo vi /etc/hosts (On Kali)

Should look like:
<img width="705" height="571" alt="image" src="https://github.com/user-attachments/assets/0ce5579c-338b-4a3f-994c-b355c60acecc" />

On Windows: C:\Windows\System32\drivers\etc\hosts

* Navigate to the path and open **hosts** with notepad as administrator 

Should look like:
<img width="797" height="718" alt="image" src="https://github.com/user-attachments/assets/91aa9301-23b0-434a-85b8-72ba05e3c6db" />


### Telnet both first & last websites after installing it as needed

* scott.com should look like:
<img width="465" height="522" alt="image" src="https://github.com/user-attachments/assets/b3b00264-a31c-4c7c-a312-d9e8b0c2000d" />

* daniel.com should look like:
<img width="440" height="521" alt="image" src="https://github.com/user-attachments/assets/8ce5e9ab-085b-4693-8820-01a3d19371f7" />

***

### Cat
* cat /etc/httpd/conf.d/scott.com.conf
* cat /etc/httpd/conf.d/daniel.com.conf

Should look like: 
<img width="629" height="498" alt="image" src="https://github.com/user-attachments/assets/f0fbbdfa-43f8-4800-a9dd-f0b9632e39a9" />

* cat /var/www/vhosts/scott.com/html/index.html
* cat /var/www/vhosts/daniel.com/html/index.html

Should look like:
<img width="1249" height="281" alt="image" src="https://github.com/user-attachments/assets/d3933abf-4353-4926-acf3-2b155eebfab6" />

