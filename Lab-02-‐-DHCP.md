# Lab

### **Setting up DHCP on mgmt01**

**Install**

* Open server manger, click "manage" in the top right, "add roles or features"
* Click next until you get to server selection, click on "mgmt01"
* In "Server Roles" scroll down and check "DHCP Server" 
* Click next until you can install

**Setup**

* Go back to the main page of Server Manager
* Click "tools" in the top right, select "DHCP"
* Click the dropdown for "mgmt01-connor" in the left panel, right click "IPv4", select "New Scope"
* Name the Scope, "SYS265 DHCP Scope"
* Set the IP address range to, "Start IP address: 10.0.5.150" "End IP address: 10.0.5.175"
* Set the subnet mask "255.255.255.0"
* Click next until you get to IP lease duration, keep it default and skip "Add Exclusions and Delay
* Make sure "Yes I want to configure these options now"" is selected
* Add the "Router (Default Gateway) "10.0.5.2"
* Add the DNS Server, "Server name: ad01-connor" "IP address: 10.0.5.5"
* Click next until you can "Finish"

**Authorize the Server**

* Click the flag with a yellow ! mark, select "Complete Configuration
* In the "Authorization" tab, click "Commit"
* Find the "DHCP" tab in the home of Server Manger
* Right click "mgmt01-connor", click "Refresh"

**Verify DHCP functionality**

* Launch "wks01"
* Log in via the domain admin, "Username: connor.mccrakcen-adm" "Password: Lacrossekid3"
* Edit the IPv4 properties so that "wks01", "Obtain an IP address automatically"
* Open command prompt
* Type "ipconifg /release", then type "ipconfig /renew"
* Verify the assigned IP with "ipconfig /all"

**Create a Powershell script that provides data about the, Named Domain User, IPv4 address, DHCP Server's IP, Gateway's IP, and DNS's IP**

* Log into wks01 as domain admin "Username: connor.mccrakcen-adm" "Password: Lacrossekid3"
* Open Notepad fill out the script like this:

<img width="1114" alt="image" src="https://github.com/user-attachments/assets/7dcbe4fb-3493-49b3-ae0c-2b805894ec0c" />


* Save the script as "dhcp_check.ps1"
* To allow scripts on your system type, "Set-ExecutionPolicy RemoteSigned -Scope CurrentUser"
* Open Powershell in administrator
* Change your directory to where the file was saved, "cd C:\connor.mccracken-adm.CONNOR\Desktop
* Run the script "./dhcp_check.ps1"

# Important Facts

**What is DHCP and what is it used for**

* DHCP is a network service that automatically assigns IP addresses and other network settings (like gateway, subnet mask, and DNS) to devices on a network

**What are we using DHCP for in our Environment**