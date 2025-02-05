# Lab

### **Web01 setup**

* Make sure before powering up that it is on the LAN
* Login, Username (root) Password (Ch@mpl@1n!22)
* Open nmtui, "nmtui"
* Fill out Ipv4 configurations like this:

![image](https://github.com/user-attachments/assets/d9e678da-614a-44c9-8d72-5551c1cfe687)

* Change hostname via nmuti to, "web01-connor"


### **Configure fw01 SNMP service**

* Power on wks01
* Login as domain admin, Username (connor.mccracken-adm@connor.local) Password (Lacrossekid3)
* Open up chrome and go to pfsense, "https://10.0.5.2"
   * Username (admin) Password (pfsense)
* Click on the 3 lines in the top right, services, SNMP
* Fill out the fields like this:

![image](https://github.com/user-attachments/assets/daa2bb8f-c7c7-44eb-9fed-1f710bd9b464)

* Swap out system contact for your name, Connor McCracken

**Restart SNMP**

* Click the 3 lines in top right again, status, services
* Locate the SNMP service
* Restart it by clicking the restart icon (two arrows in a circular formation)


### **nmon01 Configuration**

**Network Config**

* Make sure it is on the LAN
* Open nmtui
* Fill out like this:

![image](https://github.com/user-attachments/assets/20a3eec5-984c-4033-b8f4-374847ef0fb3)

**Hostname**

* Change hostname to "nmon01-connor"

**PTR record**

* Go on mgmt01
* Open server manager
* Click the DNS tab, right click on "AD01-CONNOR", select "DNS Manager"
* Go to Forward Lookup Zones, right click "connor.local", add new host
* Fill out like this:

![image](https://github.com/user-attachments/assets/17279c0d-d0d4-4704-ae9b-10c0e48dcc63)


**Creating sudo named user**

* Type "sudo adduser connor"
* Type "sudo passwd connor", make the passwd "Lacrossekid3"
* Add the user to the wheel (sudo) group, "sudo usermod -aG wheel connor"
* Login as the new user to make sure everything was done correctly

**Disable Root SSH Login**

* Edit the SSH config file, sudo vi /etc/ssh/sshd_config
* Look for the line, "PermitRootLogin yes", change it to "no" instead of "yes"

### **Install and Test SNMP Client on nmon01**

* Make sure you are on mgmt01
* Open powershell, type "ssh connor@nmon01-connor", it will ask you to type in the password (Lacrossekid3)
* Once ssh'd in type, "sudo yum install net-snmp-utils"

### **Install SNMPD (a SNMP Server) on web01**

* Make sure you are on mgmt01
* Open powershell, type "ssh root@web01-connor", it will ask you to type in the password (Ch@mpl@1n!22)
* Once ssh'd in type, "sudo yum install net-snmp-utils net-snmp"

### **Make a backup copy of /etc/snmp/snmpd.conf and create a new/blank version**

**Backup copy**

* Type "sudo cp /etc/snmp/snmpd.conf /etc/snmp/snmpd.conf.bak"

**Edit the original snmpd.conf file**

* Type "sudo vi /etc/snmp/snmpd.conf"
* Remove all of the contents inside and replace with this:

![image](https://github.com/user-attachments/assets/88211740-7f54-4c24-900a-e230c33c1ecc)

### **Enabling and starting the snmpd service as well as checking the status**

* To enable snmpd, type "sudo systemctl enable snmpd"
* To start snmpd, type "sudo systemctl start snmpd"
* To check the status, type "sudo systemctl status snmpd", should say "active (running)"

### **Allow port 161/udp or the snmp service through the firewall permanently**

* Type "sudo firewall-cmd --permanent --add-port=161/udp"
* Type "sudo firewall-cmd --reload"

### **Install SNMP Service on AD01**

* Open Sever Manager on Mgmt01
* Click "Manage" (top-right corner), Select Add Roles and Features
* Click next until you get to "Server Selection", select "ad01-connor", click next 
* Skip "Roles" go to the "Features" tab
* Scroll down until you find "SNMP Service", check the box, click next
* Install the feature

### **Install SNMP Tools on MGMT01**

* Open Sever Manager on Mgmt01
* Click "Manage" (top-right corner), Select Add Roles and Features
* Click next until you get to "Server Selection", select "mgmt01-connor", click next 
* Skip "Roles" go to the "Features" tab
* Scroll down to Remote Server Administration Tools, expand Feature Administration Tools 
* Look for and select SNMP Tools, Click Next

### **Enable Remote Management on AD01**

* Open Server manger
* Select "All Servers" in Server Manager, right click "ad01-connor", select "Windows Powershell"
   * Will prompt you with a password "Lacrossekid3"
* Type in Powershell, "Set-NetFirewallRule -DisplayGroup "Remote Event Log Management" -Enabled True"

### **SNMP Service Security Properties on AD01** 

* Open Server manger
* Select "All Servers" in Server Manager, right click "ad01-connor", select "Computer Management"
* Click the dropdown  "Services and Applications", "Services", Locate "SNMP Service", double click it
* Select the security tab, Click "add" under "Accepted Community Names", type "SYS265"
* Click "add" under "Accept SNMP packets from these hosts", type "nmon01-connor"
* Apply, Ok
* Exit, right click "ad01-connor", select "Restart Server"


# Important Facts

**What is SNMP and what is it used for**

* SNMP is a network protocol used to monitor and manage network devices like routers, switches, servers, and firewalls
   * Network Monitoring- Tracks device performance, uptime, and status
   * Fault Detection- Alerts admins when devices go down or exceed thresholds
   * Remote Configuration- Adjusts settings on SNMP-enabled devices
   * Traffic Analysis- Monitors bandwidth usage and network activity
* How SNMP works
   * SNMP Agents run on network devices to collect devices
   * SNMP Managers (like monitoring tools) query agents for information
   * Community Strings (like passwords) control access to SNMP data
   * MIB (Management Information Base) stores structured data for SNMP queries
* How it works in our setup
   * SNMP in enabled on fw01, web01, and ad01 to collect system data
   * nmon01 queries SNMP properties to monitor device health
   * Community strings secure SNMP access

