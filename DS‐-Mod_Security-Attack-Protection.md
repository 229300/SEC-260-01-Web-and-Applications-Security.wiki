## 1. Common Attack Type Protection
Now your web server is ready to protect against common attack types like XSS, SQL Injection, Protocol Violation, etc. as we have installed Core Rule and turned on Rule Engine

### XSS Attack:-
Open a browser and request a "simulated" bad page from your server with the <script> tag at the end of URL. Such as:

* http://192.168.1.20/??<script>XSS_Attack</script>


Monitor the modsec_audit.log in the /var/log/httpd folder

* tail -f /var/log/httpd/modsec_audit.log
* Open your browser: http://192.168.1.20/??<script>XSS_Attack</script>

I get a 

Stop monitoring with Command C

