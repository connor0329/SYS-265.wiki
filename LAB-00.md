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
 