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

### ****

### **Deliverable 1.  Screenshot showing only your Powershell commands & output on AD01 via MGMT01:**

<img width="697" alt="image" src="https://github.com/user-attachments/assets/a0f6ea10-0ad0-4c18-9df0-395e65051f9b" />




# Important Facts

### **What is a GPO**

* A Group Policy Object (GPO) allows administrators to enforce settings like security policies, software installations, and other system configurations across multiple machines

**How it works in the lab**

1. Creating a GPO - You create a new GPO named "Deploy SW" within the software Deploy OU
2. Software Deployment - You use this GPO to deploy Putty's .msi package to client machines in the OU
3. Application Assignment - The software is assigned to install automatically when users log into their computers
4. Enforcement via gpudate - After creating the GPO running "gpudate /force" makes sure the settings are applied
5. Validation - You verify the installation by checking Event Viewer and PowerShell logs on wks01



