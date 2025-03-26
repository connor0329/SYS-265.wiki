# Lab

### **Install Root CA on AD01**

**Install**

* On mgmt01 open server manager
* Select All servers, right click "ad01", add roles and features
* Click next until server roles, select "Active Directory Certificate Services"
* Click next until "roles services", make sure "Certification Authority" is checked 
* Click next until install

**Config**

* Click the Flag with an exclamation mark (!), click "configure AD CS"
* For credential type in your domain admin user and password
* For role services check "Certificate Authority"
* For setup type select "Enterprise CA"
* For CA Type select "Root CA"
* For private key select "Create new private key"
* For cryptography select, "SHA512" Hash algorithm and "4096" key length
* For common name make sure its filled out "connor-AD01-CONNOR-CA"
* Validity period "7 years"
* Certificate database is "C:\Windows\system32\CertLog"
* Select configure to finish

### **Install the AD CS Management Tools on mgmt01**

* Select All servers, right click mgmt01, add roles and features
* Click next until "features"
* Scroll down and expand Remote Server Administration tools
   * Then expand Role Administration Tools
   * Expand Certificate Service Tools
   * Check "Certificate Authority Tools
* Click next to install

### **Install the Subordinate CA on mgmt01**

**Install**

* On server manager click all servers, right click mgmt01, add roles and features
* On server roles select "Active Directory Certificate Services
* Click next until role services
   * Check "Certificate Authority" and "Certification Authority Web Enrollment"
* Click next until install

**Config**

* 



# Deliverables 

### **Deliverable 1. Screenshot of Root CA’s certificate.**

<img width="405" alt="image" src="https://github.com/user-attachments/assets/84a2e1c2-04a5-4f0b-8428-c5c86b2a6334" />

Screenshot showing I successfully created a Root CA certificate

# Important Info