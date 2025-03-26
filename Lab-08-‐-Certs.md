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

* Click the Flag with an exclamation mark (!), click "configure AD CS"
* For credential type in your domain admin user and password
* For role services check "Certificate Authority" and "Web Enrollment"
* For setup type select "Enterprise CA"
* For CA Type select "Subordinate CA"
* For private key select "Create new private key"
* For cryptography select, "SHA512" Hash algorithm and "4096" key length
* For common name make sure its filled out "connor-MGMT01-CONNOR-CA"
* On Certificate request select "Send a certificate request to the parent CA" and select ad01

### **Create an Issue Certificate Template**

* Right click mgmt01, Certificate authority, select certificate templates
* Right click user, select duplicate template
* In general change the name to "Champ Lab User"
* In extensions select Application Policies, edit, add, smart card logon
* In security, select Authenticated Users, check read, enroll, and autoenroll
* Click ok
* Right click certificate templates, new, select Champ Lab User

### **Configure GPO for auto enrollment**

* Open Group Policy Management
* Expand until connor.local, right click connor.local, creat a GPO, name it "Champ Lab Users"
* Right click the new GPO, edit
* User Configuration > Policies > Windows Settings > Security Settings > Public Key Policies
* Right click "Certificate Services Client - Auto-Enrollment"
   * Enable it 
   * Check renew and update
   * Apply


# Deliverables 

### **Deliverable 1. Screenshot of Root CA’s certificate.**

<img width="405" alt="image" src="https://github.com/user-attachments/assets/84a2e1c2-04a5-4f0b-8428-c5c86b2a6334" />

Screenshot showing I successfully created a Root CA certificate

### **Deliverable 2. Screenshot of Sub-CA’s certificate.**

<img width="407" alt="image" src="https://github.com/user-attachments/assets/a1d4e5b7-969b-4b72-bc3f-fcab8dac7e4e" />

Screenshot showing I successfully created the sub CA

### **Deliverable 3. Screenshot of successfully applied GPO via gpresult /r.**

<img width="849" alt="image" src="https://github.com/user-attachments/assets/d9fc6b0d-6b8f-4035-ac3e-e1f0734601b4" />

Screenshot showing Champ Lab Users being applied

### **Deliverable 4. Screenshot of successfully applied custom cert template including Smart Card Logon issued to a domain user account via GPO.**

<img width="831" alt="image" src="https://github.com/user-attachments/assets/b88cf150-30cb-40f7-a36f-b70f6564b1b9" />

Screenshot showing the custom cert template 

### **
Deliverable 5. Screenshot of the 3 Windows domain host**

<img width="1041" alt="image" src="https://github.com/user-attachments/assets/74267972-a962-46cd-96ca-8511ad2dd750" />

Screenshot showing the ad01, wks01, and mgmt01 in the WAC dashboard

# Important Info