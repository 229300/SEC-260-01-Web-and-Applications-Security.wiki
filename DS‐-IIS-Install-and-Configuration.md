## IIS Install and Configuration

# How to install Server Manager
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

