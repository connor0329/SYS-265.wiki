# Lab

### **Pre-configs FW01**

* Edit fw01 settings so that it has a LAN and WAN network adapter
![image](https://github.com/user-attachments/assets/6ad6fb46-e705-4d7d-8149-9953d16f79cc)

### **Config for FW01**

**WAN Config**

* Type "2" to Set IP addresses, Type "1" to select WAN
* "No" to config via DHCP
* Enter the new WAN IP address, "10.0.17.114", enter the bit count "24"
* Enter the Upstream Gateway, "10.0.17.2" 
* "No" to IPv6 address via DHCP
* Click "Enter" for no WAN IPv6 address
* "No" for revert to HTTP

**LAN Config**

* Type "2" to Set IP addresses, Type "2" to select WAN
* Enter the new LAN IP address, "10.0.5.2", enter the bit count "24"
* For a LAN press "Enter" for none
* Click "Enter" for no LAN IPv6 address
* "No" to enable the DHCP server
* "No" for revert to HTTP

### **WKS01 Config**

**Pre-config**

* Edit settings in vcenter so it is on the LAN

**Adding a Local Admin**

* Right click the Windows button in the bottom right, click on run
* Type "lusrmgr.msc" 
* Right click the "Users" folder, select "New User" 
* Fill out the field like this:

![image](https://github.com/user-attachments/assets/dcd3876d-e0db-4b78-83ef-6a66b26c2752)

* Double click the newly made user, "connor.mccracken-adm", select the "member of" tab
* Click "add", Type "Administrators, click "check names", click "ok"
* Click "apply" once you see "Administrator" in the member of field

**Network Config**

* Click the network icon in the bottom right, click "Network and Internet Settings"
* "Change Adapter Options", double click "Ethernet0", "Properties"
* Select "IPv4", "Properties" 
* Select "Use the following IP address 
* Fill out like this:

![image](https://github.com/user-attachments/assets/8df5b66d-8142-454c-8fb9-3fb9b11f043c)


**Setting Hostname**

* Right click the Windows button in the bottom right, click on run
* Type "sysdm.cpl"
* Click "change"
* Type your new hostname, "wks01-connor"
* Will require restart

**Config fw01 via Pfsense Web GUI**

* Open Chrome, in the search bar type "https://10.0.5.2"
* Username is "admin", password is "pfsense"
* Click next til you get to "General Information" 
* Change hostname to, "fw01-connor"
* Change domain to, "connor.local"
* Primary DNS sever is "8.8.8.8"
* Uncheck "block RFC1918 Private Networks" on Step 4
* Click next until you can select "finish"

### **AD01 config**

**Pre config**

* Edit settings in vcenter so it is on the LAN

**Admin Account**

* You are prompted immediately with "User's password must be changed before signing in", click Enter on "OK"  
   * New password is "Lacrossekid3"

**Network Config**

* Type "sconfig" in the shell
* Type "8" for network settings
* Type "1" to select the Network Adapter
* Type "1" to Set Network Adapter Address, type "S" for static IP
* Enter the IP, "10.0.5.5", enter the subnet mask, "255.255.255.0"
* Enter the default gateway, "10.0.5.2"
* Type "2" to enter the DNS server, enter the DNS server, "10.0.5.2"
* Type "4" to return to the main menu
* Type "2" to change the computer name, enter the new computer name "ad01-connor"
* Requires restart

**Installing AD**

* Type "powershell" to open Powershell
* Type "Install-WindowsFeature AD-Domain-Services -IncludeManagementTools"
* When finished with the above command type "Install-ADDSForest -DomainName connor.local"
* Will ask you to confirm via "Safe mode admin password"
* Type "y" when asked if you want the server to be configured as the domain controller

### **MGMT Config**

**Pre config**

* Edit settings in vcenter so it is on the LAN

**Admin Account**

* You are prompted immediately with "User's password must be changed before signing in", New password is "Lacrossekid3"

**Network Config**

* Click the network icon in the bottom right, click "Network and Internet Settings"
* "Change Adapter Options", double click "Ethernet0", "Properties"
* Select "IPv4", "Properties" 
* Select "Use the following IP address 
* Fill out like this:

![image](https://github.com/user-attachments/assets/e3eae4a8-e4b1-46c3-9323-e094b44c5bd6)


**Setting Hostname and Domain**

* Right click the Windows button in the bottom right, click on run
* Type "sysdm.cpl"
* Click "change"
* Type your new hostname, "mgmt01-connor"
* Will require restart
* Do the same thing
* Select domain, type "connor.local"
* You will be prompted to type in the domain Username, "Administrator" and Password, "Lacrossekid3"
* Will require another restart
* When relogging in select "Other Users"
* Type "Administrator@connor.local" for the username and "Lacrossekid3" for the password

**Installing Required Features on Server Manager**

* Open Server Manager
* Click "manage" in the top right, select "add roles or features"
* Click next til you get to "features"
* Check these boxes

![image](https://github.com/user-attachments/assets/722c296a-7a2c-418a-95b9-798b235275b6)

* Click next until you can Install

**Adding AD01 as a sever to Server Manager**

* Click "Manage", "Add server"
* Type "ad01-connor", click "find now", "Ok"

**Creating Domain Named Users**

Domain Admin

* Select the "AD DS" tab in server manager
* Right click "AD01-CONNOR", select "Active Directory Users and Computers"
* Right click "Users", "New", "User"
* Fill out like this:

![image](https://github.com/user-attachments/assets/49468e1f-7d7d-43dc-b3d2-b4661583b03d)

* Right click on the new user just made "Connor McCracken (adm)", "Add to a group"
* In the "Enter the objects name to select" field type "Domain Admins"

Local User

* Follow the first 3 steps from above (Domain Administrator Account)
* Fill out the fields like this:

![image](https://github.com/user-attachments/assets/9c9085b5-0859-4048-a79b-87bc3c6f9dcf)


**Creating a Reverse Lookup Zone for the 10.0.5 network**

* Open server manager, click the DNS tab
* Right click on "AD01-CONNOR", select "DNS Manager"
* Right click "Reverse Lookup Zones"
* Select "New Zone"
* Click next until you get to Network ID, type "10.0.5"
* Click next until finished

**Creating A & PTR records in Forward Lookup Zone**

* Click the dropdown for "Forward Lookup Zones"
* Right click "connor.local", select "New Host"
* Add records for mgmt01-connor (10.0.5.10), wks01-connor (10.0.5.100), fw01-connor (10.0.5.2), and ad01-connor (10.0.5.5)

### **Joining wks01-connor to the domain**

* Open IPv4 internet properties, change the DNS server to "10.0.5.5"
* Right click the windows icon, select run
* Type "sysdm.cpl", change the domain to "connor.local"
* Enter the username "Administrator" and password "Lacrossekid3"


# Important Facts

**What is a WAN and what is it used for**

* A WAN is a large network that connects multiple smaller networks (LANs) over long distances
   * Connects different locations
   * Allows communication across long distances
   * Enables internet access for local networks (LANs)

**What is a LAN and what is it used for**

* A LAN is a small, private network that connects devices within a limited area, like a home, office, or campus
   * Connects devices within a building or campus
   * Allows local file sharing, printing, and communication
   * Provides internal networking without internet dependency
   * Acts as the foundation for connecting to a WAN

* Enables fast, local communication between computers, servers, printers, and other devices

**Why are mgmt01 and ad01 seperate**

* mgmt01 acts as a management server for remotely administering other systems (like ad01)
   * Hosts the DHCP service and other network tools
   * Runs DHCP and remote administration tools
* ad01 hosts Active Directory, which manages domain authentication, user accounts and policies
   * Servers as the primary DNS server for the network
   * Handles authentication and DNS for the domain

**What is a domain and what is it used for**

* A domain in networking is a centralized system that manages users, computers, and resources under a single identity structure
   * Centralized Authentication - Users log in with one account across multiple devices
   * Access Control- Administrators set permissions for files, printers, and applications
   * Policy Management - Group Policies enforce security and configurations across all devices
* ad01 is the domain controller, managing authentication and user accounts 
* wks01, mgmt01, and other machines join the domain, allowing centralized management
* Users log in with domain credentials instead of local accounts

**What is a Reverse Lookup Zone and what is it used for**

* A Reverse Lookup Zone is a DNS configuration that maps IP addresses to hostnames
   * Stores PTR records for reverse DNS queries
   * Handles lookups from 10.0.5.5 to ad01-connor

**What are A and PTR records and what are they used for**

* A Record maps a domain name -> IP address
   * ad01-connor -> 10.0.5.5
* PTR record maps an IP address -> Domain Name
   * 10.0.5.5 -> ad01-connor