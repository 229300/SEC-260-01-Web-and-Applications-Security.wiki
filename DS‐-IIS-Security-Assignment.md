## Using my IIS Server from the previous Lab:

1. Locate 4 URLs on the Internet that discuss how to secure the IIS  web server

2. Post the 4 URLs as part of your submission:

* https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-r2-and-2012/jj635855(v=ws.11)
* https://www.hypercomply.com/blog/improve-iis-security
* https://www.upguard.com/blog/10-steps-for-improving-iis-security
* https://4sysops.com/archives/owasp-modsecurity-web-application-firewall-waf-for-iis/

3. Select 4 security controls that you will implement into your IIS web server

1) Enforce HTTPS with a self‑signed cert and bind on 443
* Start Powershell as an administrator
* Run: New-SelfSignedCertificate -DnsName "10.0.17.91" -FriendlyName "mushu-selfsigned" -CertStoreLocation "Cert:\LocalMachine\My"

##### This creates a certificate in the Local Machine “Personal” store that IIS can use for bindings

Bind HTTPS 443 to the mushu site

* In IIS Manager, click Sites > mushu > Actions pane > Bindings… > Add…
* Set Type = https, IP address = All Unassigned, Port = 443, Host name = leave blank for IP access, SSL certificate = mushu-selfsigned, then OK > Close

Now there are 2 site bindings:
<img width="731" height="579" alt="image" src="https://github.com/user-attachments/assets/d673ec70-1e4e-452c-9b9c-da1c56b1c97f" />

<img width="891" height="526" alt="image" src="https://github.com/user-attachments/assets/7933a1c2-e7f8-4edc-ba38-b9985af75405" />

* Under Actions, click Restart to apply the new binding
* In a browser on the VM, go to https://10.0.17.91 and proceed past the warning **(expected with self‑signed)** to confirm the site loads over TLS

Pics of Success:
<img width="1418" height="1072" alt="image" src="https://github.com/user-attachments/assets/4a9ecb82-c7d5-4120-bc85-aa62388605e4" />

***

2) 