# Lab

### **Prepare an OU, user and workstation**

**Create a Test OU on ad01 via mgmt01**

* Launch mgmt01
* Open Server Manager, All servers, right click ad01, Active Directory and Computers
* Right click "connor.local", new, organizational unit, for name type "Test OU"

**Move your non-adm user and wks01 into Test OU**

* Select "Computers", right click "WKS01-CONNOR", move, select "Test OU"
* Select "Users", right click the non-adm user (connor1 mccracken), move, select "Test OU"

### **Use PowerShell on AD01 via MGMT01 to figure out how to create another OU called “Software Deploy**

* Launch Server manager, All servers, right click ad01, select PowerShell
* Create a new Organizational Unit called "Software Deploy"
   * New-ADOrganizationalUnit -Name 'Software Deploy' -ProtectedFromAccidentalDeletion $FALSE
* Move the non-adm user (connor1 mccracken) from the "Test OU" to the "Software Deploy" OU
   * Move-ADobject 'CN=connor1 mccracken,OU=Test OU,DC=connor,DC=local' -TargetPath 'OU=Software Deploy,DC=connor,DC=local'
* Move wks01 from the "Test OU" to the "Software Deploy" OU
   * Move-ADobject 'CN=wks01-connor,OU=Test OU,DC=connor,DC=local' -TargetPath 'OU=Software Deploy,DC=connor,DC=local'
* Delete the Test OU
   * Remove-ADOrganizationalUnit -Identity "OU=Test OU,DC=connor,DC=local" -Recursive -Confirm:$false

### **Create a Share on mgmt01**

**Add the File Server and File Server Resource Manager roles on mgmt01**

* Open server manager, all servers, right click mgmt01, add roles and features
* Click next to "Server Roles", click the dropdown for File and Storage Services, File and iSCSI Services, check File Server and File Server Resource Management
* Click next til install

**Make the new share**

* File and Storage Services, Shares, right click in the open space, new share, select the SMB Quick Share, chose mgmt01 server
* Name the share "Software", click next until you can Create
* Copy the msi file into the new share
   * Right click Software, open share, this will put you in the shares file path
   * Drag a drop an msi installer executable from downloads into the shares file path

### **Add the Group Policy Management Feature on mgmt01**

* Right click mgmt01, add roles or features, click next til features, select "Group Policy Management"

### **Create a new GPO "Deploy SW" in the Software Deploy OU**

* Click tools in Server Manager, Group Policy Management
* Select domains, connor.local, software deploy, right click create a gpo, name it "Deploy SW"

### **Edit the new GPO**

* Right click on "Deply SW", edit 
* Click the dropdown for "software settings" under "computer configuration", right click software installation, new, package, find the file path where your stored the PuTTY msi file, select that file
* Log onto wks01, run "gpudate /force"



### **Deliverable 1.  Screenshot showing only your Powershell commands & output on AD01 via MGMT01:**

<img width="697" alt="image" src="https://github.com/user-attachments/assets/a0f6ea10-0ad0-4c18-9df0-395e65051f9b" />

Screenshot showing the commands i used to make the software deploy OU and move wks01 and as well as my non-adm user into that OU, as well as the test OU beung removed

### **Deliverable 2.  Screenshot showing WKS01 under regular named account, doing a quick test of the new Share on MGMT under your regular named account on WKS01 displaying regular account, hostname & share with Putty’s .msi in it, as below:**

<img width="735" alt="image" src="https://github.com/user-attachments/assets/0ef0ff70-eb1a-496c-8583-3317885e60fb" />

Screenshot showing I am able to access my new share via wks01

### **Deliverable 3:  
One screenshot of Event Viewer using the GUI displaying the only single System information event log from the source Application Management Group Policy which validates “The install of application PuTTY release 0.80 (64-bit) from policy Deploy SW succeeded” on WKS01.
One screenshot of Powershell displaying the only single System information event log from source Application Management Group Policy which validates “The install of application PuTTY release 0.80 (64-bit) from policy Deploy SW succeeded” on WKS01.**

<img width="721" alt="image" src="https://github.com/user-attachments/assets/c1b87596-ace0-421f-b3f3-f76bb9a2cf75" />

<img width="700" alt="image" src="https://github.com/user-attachments/assets/a85cd8c9-e43c-4409-a322-c17376f5ac5e" />

# Important Facts

### **What is a GPO**

* A Group Policy Object (GPO) allows administrators to enforce settings like security policies, software installations, and other system configurations across multiple machines

**How it works in the lab**

1. Creating a GPO - You create a new GPO named "Deploy SW" within the software Deploy OU
2. Software Deployment - You use this GPO to deploy Putty's .msi package to client machines in the OU
3. Application Assignment - The software is assigned to install automatically when users log into their computers
4. Enforcement via gpudate - After creating the GPO running "gpudate /force" makes sure the settings are applied
5. Validation - You verify the installation by checking Event Viewer and PowerShell logs on wks01

### **What is a share**

