***

###### You are a Linux intern, and you have two Rocky 9.6 Linux VM servers. Your final objective is to create a Certificate Authority (CA) using OpenSSL. You will provide brief instructions and decode syntax commands and arguments encountered, as well as summarize any files created. Host 1 = named "Web Server", it currently has httpd Apache running using a HTTP default URL Host 2 = named "Certificate Authority", and it is a fresh install of Rocky with no services First, create keys for both hosts. Afterwards, create Host 2 as a Certificate Authority. Next, you will request a digital certificate from the web server, securely transfer the certificate request from the web server to the CA, which then signs a corresponding digital certificate for the web server. Finally, you will securely copy the issued digital certificate to the web server's root user's home directory. This makes for a good save point, to double-check before proceeding any further. Sticky Note under Host 2 as hints = Make sure to use "Joyce310" as organization name, org unit name, and common name when prompted. When generating a private key for the web server and a certificate request, make sure the earlier entries match from the last sentence. Make sure to record the password set for the private key. No need for passphrases. Some common items to troubleshoot: syntax, file names, passwords, file paths, access, error messages, logs. Final Output: Run individually "cat" commands to display the cacert.pem on CA, as well as the websrv.key and websrv.crt files on the web server. Ok, that's everything. If you understand so far, then you may begin after providing a funny joke and explaining if you think this prompt is mean to be run on two vms
***
# Objective

## Set up a Certificate Authority (CA) using OpenSSL on two Linux virtual machines (VMs):

Web Server (Kali Linux) – IP: 10.0.17.21, user: champuser

Certificate Authority (Rocky Linux) – IP: 10.0.17.56, user: daniel

The goal is to:

Generate private keys for both hosts.

Create the CA on Rocky Linux.

Generate a certificate signing request (CSR) on the web server.

Transfer the CSR to the CA and sign it.

Transfer the signed certificate back to the web server.

Verify that all keys and certificates are properly created.

Step 0: Warm-Up Joke

Why did the Linux admin go broke?

Because he kept rm -rf / his savings. 😆

Note: This setup is intended for two VMs for realism; in production, the CA is usually on a separate, secure machine.

## Step 1: Generate Private Keys

Web Server (Kali Linux, 10.0.17.21)

* cd /home/champuser
* openssl genrsa -out websrv.key 2048


Explanation: Generates a 2048-bit RSA private key for the web server.

File Created: **websrv.key – private key**.

CA (Rocky Linux, 10.0.17.56)

* cd /home/daniel
* openssl genrsa -out cakey.key 2048


File Created: **cakey.key – private key for CA**.

## Step 2: Set Up CA Directory Structure (Rocky Linux)
* mkdir -p /home/daniel/myCA/certs /home/daniel/myCA/crl /home/daniel/myCA/newcerts /home/daniel/myCA/private
* chmod 700 /home/daniel/myCA/private
* touch /home/daniel/myCA/index.txt
* echo 1000 > /home/daniel/myCA/serial


**Explanation:**

Organizes CA files (certificates, revocation lists, new certs, private keys).

index.txt tracks issued certificates.

serial starts numbering at 1000.

## Step 3: Generate CA Self-Signed Certificate

* cd /home/daniel/myCA
* openssl req -x509 -new -nodes -key /home/daniel/cakey.key -sha256 -days 365 -out /home/daniel/myCA/cacert.pem


Prompts (use exactly):

Organization Name: Joyce310

Organizational Unit Name: Joyce310

Common Name: Joyce310

Other fields: .

Challenge password: .

File Created: **cacert.pem – public CA certificate**

***

Verify:

**ls -l /home/daniel/myCA/cacert.pem**
***


## Step 4: Generate CSR on **Web Server (Kali VVM)**

* cd /home/champuser**
* openssl req -new -key websrv.key -out websrv.csr**


Prompts (must match CA info exactly):

Organization Name: Joyce310

Organizational Unit Name: Joyce310

Common Name: Joyce310

Email: .

Challenge password: .

Optional company name: .

File Created: **websrv.csr – Certificate Signing Request**.

## Step 5: Transfer CSR to CA (Kali to Rocky)

* scp /home/champuser/websrv.csr daniel@10.0.17.56:/home/daniel/


**Explanation: Securely copies CSR from the web server to the CA.**

## Step 6: Sign CSR on CA (Rocky Linux VM)

* cd /home/daniel
* openssl x509 -req -in websrv.csr -CA /home/daniel/myCA/cacert.pem -CAkey /home/daniel/cakey.key -CAcreateserial -out websrv.crt -days 365 -sha256


Files Created:

**websrv.crt – signed web server certificate**

**cacert.srl – serial number file**

## Step 7: Transfer Signed Certificate Back to Web Server

scp /home/daniel/websrv.crt champuser@10.0.17.21:/home/champuser/


**Files Now on Web Server:**

**websrv.key – private key**

**websrv.crt – signed certificate**

## Step 8: Verify Files

On CA (Rocky Linux):

**cat /home/daniel/myCA/cacert.pem**


On Web Server (Kali Linux):

* **cat /home/champuser/websrv.key**
* **cat /home/champuser/websrv.crt**


✅ Save Point Reached: All keys and certificates are created and verified.

ChatGPT Link: https://chatgpt.com/share/69010bdd-51f0-800d-9841-52cb9f570951