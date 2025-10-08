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
<img width="524" height="219" alt="image" src="https://github.com/user-attachments/assets/0c7ae624-ae5d-4d0f-a23b-2fdae4cc38ad" />

### Restart Apache/HTTPD
* sudo systemctl restart httpd
* sudo systemctl status httpd

### Set up Second Virtual Host (first name)
* mkdir -p /var/www/vhosts/daniel.com/html
* echo "Hello from daniel.com" | sudo tee /var/www/vhosts/daniel.com/html/index.html

### Create Apache configuration file for Second Virtual host (first name)
* sudo vi /etc/httpd/conf.d/scott.com.conf

Should look like:
