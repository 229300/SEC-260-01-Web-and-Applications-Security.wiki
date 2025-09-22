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

cd /etc/pki/tls/private

openssl req -new -key websrv.key -out websrv.csr
***
Generates a CSR (Certificate Signing Request)

Must use Joyce310 for Organization Name, Organizational Unit, Common Name.

This produces websrv.csr
***
# Phase 4: Transfer CSR to CA
From Web Server to CA