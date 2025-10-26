## 1. Common Attack Type Protection
### XSS Attack:- 

Open a browser and request a "simulated" bad page from your server with the <script> tag at the end of URL. Such as:

* Type in Windows VM browser- http://192.168.1.20/??<script>XSS_Attack</script>

Monitor the modsec_audit.log in the /var/log/httpd folder:

* In Apache (Rocky VM 1) type: sudo tail -f /var/log/httpd/modsec_audit.log

##### A request section showing your encoded <script> payload in ARGS or REQUEST_URI, tied to the matched 941 rule

Should be able to see:
<img width="1419" height="886" alt="image" src="https://github.com/user-attachments/assets/5a2ecf03-5a97-48cf-a536-96bed0f54752" />

### Directory Traversal Attack:- 
##### Directory traversal attacks can create a lot of damage by accessing system related files that should not be available to web users. For example /etc/passwd, .htaccess, etc.

Open a browser and attempt a simulated directory traversal using a URL like the one below:

Monitor the modsec_audit.log in the /var/log/httpd folder

* In Apache (Rocky VM 1) type: sudo tail -f /var/log/httpd/modsec_audit.log

* In Windows VM Browser- http://10.0.17.151/?../../boot

##### The block is typically triggered by CRS’s LFI/path traversal rules in the 930 rule group, which cover patterns like /../ and encoded variants

Should look like:
<img width="1417" height="889" alt="image" src="https://github.com/user-attachments/assets/77ad3e9c-4c35-4b90-a1b2-bc85d1cd4a6d" />


As you can see Mod Security blocks request as it contains directory traversal.

### Telnet web client:
<img width="730" height="429" alt="image" src="https://github.com/user-attachments/assets/97dab36d-0508-4202-a18f-5bc8ca70c661" />



