## 1. Common Attack Type Protection
### XSS Attack:- 

Open a browser and request a "simulated" bad page from your server with the <script> tag at the end of URL. Such as:

* Type in Windows VM browser- http://192.168.1.20/??<script>XSS_Attack</script>

Monitor the modsec_audit.log in the /var/log/httpd folder:

* In Apache (Rocky VM 1) type: sudo tail -f /var/log/httpd/modsec_audit.log

Should be able to see:
<img width="1419" height="886" alt="image" src="https://github.com/user-attachments/assets/5a2ecf03-5a97-48cf-a536-96bed0f54752" />

