## On Rocky Linux 2 VM

Login to daniel --> Type: daniel --> Password: In Phone Notes

Should display: daniel@ca-daniel
***
# Phase 1: Generate Keys on Both Hosts
### Move into a secure directory for keys
Go into root: Type: sudo -i

Type: cd /etc/pki/tls/private


Should look like:
<img width="439" height="88" alt="image" src="https://github.com/user-attachments/assets/0bbc3ffc-9413-4b7f-83c2-460d2a2c98e2" />
***


### Generate private key for web server (with password)
Type: openssl genrsa -aes128 -out websrv.key 2048

***
You will be prompted to "Enter PEM pass phrase" --> Same as passwd for daniel

Will now display **root@ca-daniel private**
***
### Make CA directories
* mkdir -p ~/CA/{certs,crl,newcerts,private}
* chmod 700 ~/CA/private
* touch ~/CA/index.txt
* echo 1000 > ~/CA/serial
***
### Generate private key for CA
* cd ~/CA/private
* openssl genrsa -out cakey.pem 4096
* chmod 600 cakey.pem

**Creates the directory structure OpenSSL expects for a CA**

**cakey.pem is the CA’s private key**
***
# Phase 2: Create Certificate Authority
### Still on Host 2 (CA server):
* cd ~/CA
* openssl req -x509 -new -nodes -key private/cakey.pem -sha256 -days 3650 -out cacert.pem

Breakdown of command: 
<img width="1098" height="401" alt="image" src="https://github.com/user-attachments/assets/0dc00f3f-50f8-49e0-82aa-3f9ea5152775" />

***
When prompted for info, enter:

* Organization Name: Joyce310
* Organizational Unit: Joyce310
* Common Name: Joyce310

**This creates cacert.pem → the public root CA certificate**
***
# Phase 3: Create CSR on Web Server
**Back on Host 1 (cd /etc/pki/tls/private)**

* cd /etc/pki/tls/private
* openssl req -new -key websrv.key -out websrv.csr
***
**Generates a CSR (Certificate Signing Request)**

**Must use Joyce310 for Organization Name, Organizational Unit, Common Name.**

**This produces websrv.csr**
***
# Phase 4: Transfer CSR to CA
From Web Server to CA:

Type: cp /etc/pki/tls/private/websrv.csr /root/CA/

***
# Phase 5: Sign Certificate on CA
On CA (Host 2):

* cd ~/CA
* openssl ca -in websrv.csr -out websrv.crt -cert cacert.pem -keyfile private/cakey.pem -days 825 -notext -md sha256

Breakdown of command: 
<img width="775" height="298" alt="image" src="https://github.com/user-attachments/assets/391a12aa-a8a9-46d0-9f57-01f723832455" />

**This issues websrv.crt**
***
# Phase 6: Transfer Certificate Back
From CA back to Web Server:

cp /root/CA/websrv.crt /root/

**Now websrv.crt lives in /root/ on the web server**
***

***

***
Objective

Set up a Certificate Authority (CA) using OpenSSL on two Linux virtual machines (VMs):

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