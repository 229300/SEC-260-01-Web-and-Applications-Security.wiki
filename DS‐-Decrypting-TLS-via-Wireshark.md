Open the Start Menu, then:

Type "Advanced System Settings" into the search bar.

Click on “View advanced system settings” from the search results

Create a new System Variable:
* Variable name: SSLKEYLOGFILE
* Variable Value: c:\Users\champuser\sslkeylog.log
* If the previous bullet point doesn't work then just go to the path c:\Users\champuser

Test Logging

* Kill all running instances of any browser (if any)
* Open Chrome and go to any HTTPS website
* Look in File Explorer for logfile you created above
* Open in Notepad - you should see some key info recorded
* Do not go on to the next step until you see key data
* Close the .log file

Install Wireshark

* Go to chrome and download Wireshark 64 bit
* Install Wireshark 
* Accept the defaults for the install including the install of WinPCap
* **Do not** check the box to install USB Capture

Configure Wireshark

* Open up Wireshark > Edit > Preferences
* Click on Protocols and browse to TLS
* Under Pre Master Secret Log File - browse to the file you created above

Restart Wireshark

* Start a capture
* Browse to https://192.168.4.243 until you see its page display
* Stop capture
* View results and filter on IP address above
* You should see GET Requests and Responses decrypted, as well as the content.

In Wireshark

* Filter ip by: ip.addr == 192.168.4.243
* Find the HTTP/1.1 200 OK (text/html)
* Go to Line-based text data



