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

2) Harden Request Filtering (block risky extensions/verbs)

* In IIS Manager, select mushu > double‑click Request Filtering > File Name Extensions tab > Actions: Deny File Name Extension…; add exe, bat, cmd, ps1, config (repeat for each)

Looks Like:
<img width="1046" height="724" alt="image" src="https://github.com/user-attachments/assets/6f75be13-a581-4313-9f4c-683249809bde" />

* Click the arrow until the Verbs tab > Actions: Deny Verb…; add TRACE, TRACK, DEBUG; OK; ensure only GET, HEAD, POST are allowed if your app needs no others
* Reload the site

Looks Like:
<img width="1043" height="718" alt="image" src="https://github.com/user-attachments/assets/965b9db2-c338-40b2-b135-c9b27932954c" />

***

3) Strengthen logging (enable site logging and key fields)
* In IIS Manager, select mushu > Logging; ensure Format = W3C and Directory = C:\inetpub\logs\LogFiles; click Select Fields… 

Most of it is checked but add:

* check host, bytes sent/received; OK; Apply

Looks like: 
<img width="815" height="432" alt="image" src="https://github.com/user-attachments/assets/4ebfaa0f-4ce6-43b2-8387-88a719a411ec" />

* Apply Changes
***

4) Enable HSTS to enforce HTTPS on clients

* In IIS Manager, select Sites > mushu > open HTTP Response Headers
* Actions > Add… Name: Strict-Transport-Security; Value: max-age=31536000; includeSubDomains
* Click OK
* Test by browsing https://10.0.17.91 and **checking response headers** (f12, Network, Click IP) for Strict-Transport-Security

While HSTS is Enabled Response Header looks like (What I want): 
<img width="1409" height="1063" alt="image" src="https://github.com/user-attachments/assets/b8481437-d87b-46ae-91e0-3d585eb5ab16" />


(NOT-ENABLED) Before HSTS is Enabled Response Header looks like:
<img width="1249" height="936" alt="image" src="https://github.com/user-attachments/assets/f7936e64-51a9-4bc7-9f10-4c056486074d" />
