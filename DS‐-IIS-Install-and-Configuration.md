## IIS Install and Configuration

### How to install Server Manager
Using Computer Management
Right-click the Windows logo on your taskbar and select Computer Management.​

Under Local Users and Groups, select Users.

Right-click in the space and choose New User. Set the username and password (choose "Password never expires" for convenience).

After creation, double-click the user and go to the Member Of tab.

Click Add..., type Administrators, and click OK. Now your new user has administrator privileges.

On Admin acct:

My VM is Windows 10/11 Pro/Enterprise
Install RSAT to get Server Manager: Settings > Apps > Optional features > Add an optional feature > search “RSAT” and install the RSAT components; Server Manager will then appear under Start > Windows Tools.​

RSAT is only supported on Pro, Enterprise, or Education; it will not install on Home editions regardless of activation, which is the most common reason Server Manager doesn’t show


***


# After Assignment Instructions Changed

## I. Install IIS on Windows Client
* Type control panel in Windows search bar
* Then click Programs
* At Programs and Features, click Turn Windows features on or off. A new pop up window will open
* Then at the Windows Features pop up screen, locate Internet Information Services and click the check box beside it. This will check the default sub-features
* To select & features, click the + sign beside Internet Information Services, confirm Web Management Tools/IIS Management Console. Leave defaults, and then click OK
* When the installation is completed click Close
* Type IIS in Windows Search and launch the IIS Manager

To verify that IIS installed successfully, enter the following into a web browser on the Windows host:

* http://10.0.17.91

You should see the default IIS Welcome page.

##### I originally loaded my Apache's basic html page because the proxy was set to 10.0.17.151 on port 80.  So I got rid of it, and it loaded as it should.

Looks Like: 
<img width="1418" height="1065" alt="image" src="https://github.com/user-attachments/assets/85ad9e37-038b-4298-9641-d26cd9e1faf0" />

## II. Add a Website to IIS
* Open IIS Manager
* In the Connections pane, right-click the Sites node in the tree under the server name, and then click Add Website.
* In the Add Website dialog box, enter a friendly name for your website in the Site name box
* In the Physical path box or click the browse button (…) to navigate the file system
* Browse to c:\inetpub and Make a New Folder called SEC260Site
* Where it says Binding leave the defaults it should be on Port 80
* Check "Start Website Immediately" and click OK

Looks like: 
<img width="802" height="933" alt="image" src="https://github.com/user-attachments/assets/13d2eaa8-9146-4383-b3a9-5e3c2f9ba6b7" />

* Accept warning for duplicate binding - this means that our new site will be used instead of the default site
* In IIS Manager click Default Website and look to the right, under Manage Website click "Stop"
* Then, Highlight my new website (mushu) and click "Start"

## III. Configure Anonymous Authentication
##### Anonymous authentication gives users access to the public areas of your website without prompting them for a user name or password. You can configure anonymous authentication by using the default anonymous user account (IUSR), or you can set up a local user account for anonymous users.

* In IIS Manager on my new webiste (mushu) double-click Authentication
* On the Authentication page, select Anonymous Authentication
* In the Actions pane, click Edit to set the security principal (user credentials)
* In the Edit Anonymous Authentication Credentials dialog box, **select Application pool identity**. 

### **By default, this identity is the IUSR account.**
* Click OK

Looks like: 
<img width="598" height="303" alt="image" src="https://github.com/user-attachments/assets/b4bbf1ce-55b0-404e-ad2f-b6c25513234e" />

## IV. Set "Default Document"
* Open Notepad
* Add some text to a file like: "SEC 260 Test Page for Daniel"
* Within Notepad, save file as "sec260.html" on your desktop and Make sure to change Save as type to "Any"
* Then move the .html file to c:\inetpub\SEC260Site
* Go to IIS Manager and clink on my website
* Double click Default Document: then Add - Enter sec260.html
* Move sec260.html to the top of the list

Looks like:
<img width="1044" height="717" alt="image" src="https://github.com/user-attachments/assets/41fa489d-caae-4f88-b6a0-19853164f18d" />

* Click on my website in the Connections pane - and then Restart under Manage Website
* Reload your page from a browser - you should see your text from the sec260.html

Looks like:
<img width="1418" height="1066" alt="image" src="https://github.com/user-attachments/assets/985cf0e5-db9b-42ff-8f52-0c99dcb5ba78" />

### Screenshot of web server log's contents where you saw first displayed the default IIS Welcome page:

* In IIS click on my site > double-click Logging to confirm the Directory is %SystemDrive%\inetpub\logs\LogFiles
* In the Windows VM’s browser, go to http://10.0.17.91
* From IIS Manager > my site (mushu) > Logging, open Notepad > File > Open and browse to C:\inetpub\logs\LogFiles\W3SVC2, **then switch the file type filter to “All Files (.)”** and open the newest u_exYYMMDD.log.

Inside looks like: 
<img width="1418" height="1068" alt="image" src="https://github.com/user-attachments/assets/783ae192-1223-4ae1-8a93-fad85b035442" />

## VI. Lab Questions:
1. What is the default user account that runs IIS?

**IUSR is the default user account.**

2. Where is the path of the default location for websites with IIS?

**C:\inetpub\wwwroot​**

3. What is the default path for web server logs?

***C:\inetpub\logs\LogFiles\***