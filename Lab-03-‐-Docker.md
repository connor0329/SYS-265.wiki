# Lab

### **Docker01 Setup**

* Make sure it is on the LAN

**Network Config**

* Since the Docker system is running on Ubuntu 20.04 cloud server we will need to edit the "Netplan" config file to change the Network config
* Once in the config file edit and make these changes:

<img width="407" alt="image" src="https://github.com/user-attachments/assets/776f7046-1088-477c-a10e-e05ee3450998" />

* Here is a list of the few things you will need to edit or change
   * Uncomment "# network"
   * Network Interface: ens160
   * Addresses (Your static IP address): 10.0.5.12/24
   * Routes (Your Gateway Address): 10.0.5.2
   * Nameservers followed by Addresses (Your DNS Servers): 10.0.5.5 & 8.8.8.8
   * Search (Your domain): connor.local

**Hostname**

First Step

* To permanently change the hostname first you will need to modify the hostname file
* Type, "sudo vi /etc/hostname", once in edit the file like this:

<img width="180" alt="image" src="https://github.com/user-attachments/assets/5e53f399-a49e-4834-8610-809ccf3404a0" />

Second Step

* Next you will have to update the hosts file
* Type, "sudo vi /etc/hosts"
* Edit this line to be "docker01-connor":

<img width="445" alt="image" src="https://github.com/user-attachments/assets/e00c6dae-4eac-4a53-b65f-799a5160ff18" />

Third Step

* Since were using an Ubuntu Cloud Server, "cloud-init" might reset the hostname on reboot
* To stop this edit, "sudo vi /etc/cloud/cloud.cfg"
* Change the "preserve_hostame" line from "false" to "true":

<img width="589" alt="image" src="https://github.com/user-attachments/assets/a074b57c-8b91-43f9-8cfc-7b1e700fba20" />

Fourth Step

* To make sure everything worked we are going to reboot and check
* Type "sudo reboot"
* After rebooting, type "hostnamectl" to make sure it says "docker01-connor"

**Sudo Named User**

* Type "sudo adduser connor"
* Type "sudo usermod -aG sudo connor
* To verify that "connor" was added to the sudo group, type id connor
   * Should say "connor" is a part of the sudo group

**Disable Remote SSH**

* You will have to edit the SSH configuration file
* Type, "sudo vi /etc/ssh/sshd_config"
* In the config file find "PermitRootLogin", uncomment it and change "prohibt-password" to "no":

<img width="206" alt="image" src="https://github.com/user-attachments/assets/01a3e3bd-77a9-4096-a045-93b58cf27cb0" />

* After saving the changes in the config file restart sshd
* Type "sudo systemctl resart sshd"

**Updating DNS Records on mgmt01**

* Open Server Manager, go to the "DNS" tab
* Right ad01, select "DNS Manager"
* Click the dropdown for "Forward Lookup Zones", right click "connor.local", select New Host
* Name: docker01-connor, IP Address: 10.0.5.12

### **Docker Install**

* First update your existing packages, "sudo apt update", "sudo apt upgrade"
* Then reboot your system "sudo reboot"
* Next install some prerequisite packages that allow apt to use packages over HTTPS
   * Type "sudo apt install apt-transport-https ca-certificates curl software-properties-common" 
* Then add the GPG key for the official Docker repository on your system
   * Type "curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -"
* Add the Docker Repository to APT sources
   * Type "sudo add-apt-repository "deb [arch=amd64] 
     https://download.docker.com/linux/ubuntu focal stable""
* Install from the Docker repo instead of the default Ubuntu repo
   * Type "apt-cache policy docker-ce"
* Finally install Docker, "sudo apt install docker-ce"
* Check the status to make sure everything worked, "sudo systemctl status docker"
* You can also reference this website for everything: https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04

### **Adding my user "connor" to the Docker group**

* Type "sudo usermod -aG docker connor
* To apply the new group membership, type "su -connor"
   * Once signed back in type, "groups" to make sure "docker" is listed

### **Install Docker-Compose**

* The following command will download the 1.29.2 release and save the executable file at /usr/local/bin/docker-compose
   * This makes the software globally accessible as docker-compose
   * Type "sudo curl -L
     "https://github.com/docker/compose/releases/download/1.29.2/docker- 
     compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose"
* Next set the correct permissions so that the "docker-compose" command is an executable
   * Type "sudo chmod +x /usr/local/bin/docker-compose"
* Finally to verify the install was successful type, "docker-compose --version"



# Deliverables

### **Deliverable 1: Screenshot showing PuTTY or powershell SSH session from mgmt01 (use hostname, not ip address).  Elevate to root using sudo -i and within the session, ping champlain.edu.**

<img width="641" alt="image" src="https://github.com/user-attachments/assets/2c8143a2-7120-4cbc-9e71-4366ec3df387" />

* I SSH'd into docker01 using Powershell on mgmt01 via the docker hostname (docker01-connor), proving DNS was configured properly
* Then i elevated to root using "sudo -i" and pinged "champlain.edu"

### **Deliverable 2: Confirm the Docker Service is running and provide a screenshot similar to the one below**

<img width="652" alt="image" src="https://github.com/user-attachments/assets/50dfbf66-972c-4364-b7d6-1ea0a651c041" />

* Using systemctl I showed that status of Docker to confirm its running and working properly

### **Deliverable 3: Confirm that your sudo user can access and print out version information using a screenshot similar to the one below**

<img width="436" alt="image" src="https://github.com/user-attachments/assets/deaecae3-7058-4e78-8976-0699e574d1a3" />

* Logged in as my sudo user, "connor" I am able to print out docker version information since I added my user to the Docker group

### **Deliverable 4: After running the docker hello world application as your named user & providing a screenshot similar to the one below, explain what has happened?**

<img width="591" alt="image" src="https://github.com/user-attachments/assets/947cc7b9-1228-4b4d-a778-b88272225236" />

* First, my Docker client (CLI command) sent a request to the Docker daemon (background service) to run a container
* Second, The hello-world image was not found locally, so Docker pulled it from Docker hub, which is the public container registry 
* Third, Docker used the hello-world image to create and start a container 
   * This container runs a small program that prints a message that Docker is installed and working
* Finally, the container ran successfully and displayed the message to me, the client

### **Deliverable 5: Provide a screenshot similar to the one below that shows the docker-compose version**

<img width="359" alt="image" src="https://github.com/user-attachments/assets/60eb2986-ad74-4146-a200-52635ea6ac79" />

* You run this command to make sure their was a successful install, if it tells you the "version" number and "build" your good

### **Deliverable 6: Provide a screenshot similar to the one below showing your "Hello Message"**

<img width="664" alt="image" src="https://github.com/user-attachments/assets/196ddf41-70f4-403a-9ec2-f0fa62839439" />

* What this command does
   * This command starts a new container (docker run) 
   * Automatically removes the container after it runs to save spave (--rm)
   * Uses the latest Arch Linux Image (archlinux:latest)
   * Runs the echo command inside the container to print "HELLLO SYS265 SNOWY 
     DAYS" (/bin/echo "HELLO SYS265 SNOWY DAYS)

### **Deliverable 7: Provide a screenshot similar to the one below and an answer to the question:  Based upon the version of kernels you see displayed within and outside of the container, what do you think is going on?**

<img width="701" alt="image" src="https://github.com/user-attachments/assets/a51e7bb4-4cc8-4855-aef5-dc2cd789e62d" />

**Answer to Question**

* The container shares the host's kernel (5.15.0-131-generic #141-Ubuntu SMP), instead of using its own
* Even though the container runs Arch Linux it still uses the 

**What each command does**

* cat /etc/lsb-release
   * Displays system information, including the OS name (Ubuntu), version 
     (20.04), and codename (jammy)
* echo "Current Kernal is $(uname -a)"
   * Displays detailed kernal information ( $(uname -a) ) when pre-appended by 
     "Current Kernal is"
   * Prints the message along with the captured kernal info (echo)
* docker run -it archlinux /bin/uname -a 
   * Starts and interactive Arch Linux container (docker run it archlinux)
   * /bin/uname -a -> runs "uname -a" inside the container to show the kernal 
     version

### **Deliverable 8: Research the docker run command.  What does the -d and -P mean?**

<img width="602" alt="image" src="https://github.com/user-attachments/assets/fd888bef-bb17-4d04-94dd-9c88ca0d9097" />

**Answer to Question**

* -d (detached mode): Runs the container in the background so you can continue using the terminal
* -P (Publish all Ports): Maps all exposed ports in the container to random ports on the host
   * Makes services accessible without manually setting port

**What the command does**

* Starts a new container (docker run)
* Runs the container in the background (-d (detached mode) )
* Exposes necessary ports without manual configuration (-P (Publish all Ports) )
* Uses the "docker getting started image", which lets you access the tutorial via web interface on a random port (docker/getting-started)

### **Deliverable 9: Screenshot showing a browsing session between mgmt01 and docker01 on the port shown in docker ps (you may have another port)**

<img width="635" alt="image" src="https://github.com/user-attachments/assets/75de10a4-b86d-451d-ba09-a4561593d241" />


**How to do**

* Since in the above deliverable (deliverable 8) we used -P, Docker randomly maps the exposed port to a port on my host, to check which port was assigned type: "docker ps"

<img width="713" alt="image" src="https://github.com/user-attachments/assets/1bde3c01-c878-49e0-841f-1834ea5e3147" />

* Next we will need to allow our port (32768) through the firewall
   * You may have to install "firewalld"
   * Type "sudo firewall-cmd --add-port=32768/tcp --permanent"
   * Type "sudo firewall-cmd --reload
   * To check the port was added, type "sudo firewall-cmd --list-ports

* Finally open a web browser
* To access the tutorial from deliverable 8, type in the search bar "http://docker01-connor:32768 

**Stopping the testapp**

### **Deliverable 10: Provide a screenshot showing a completed Wordpress installation that contains reference to the course and your name.  You should be accessing it by hostname and not IP address**

<img width="704" alt="image" src="https://github.com/user-attachments/assets/f0d7f377-dc55-4b04-8287-390259546b40" />

**How to do**

* Make a directory for a docker-compose.yml file, "mkdir wordpress-docker", then change to that directory
* Within that directory make a "docker-compose.yml" file, which automates the setup of the Wordpress + MySQL environment:

<img width="391" alt="image" src="https://github.com/user-attachments/assets/ba13ac05-8d50-44d1-b62f-5a314c356ed9" />

* Start the containers, "docker-compose up -d"
* Verify they are running, "docker ps"
* Access Wordpress via browser, type in the search bar "http://docker01-connor:8080"
* This is my information:

<img width="657" alt="image" src="https://github.com/user-attachments/assets/9e5afc2d-5cdc-4876-bf93-6c0021b0dc4b" />

* Log in 



# Important Facts

### **What is an Ubuntu Cloud Server, specifically "20.04"**

* A cloud-optimized version of Ubuntu 20.04 LTS designed for hosting applications, websites, and services in cloud environments
* It includes cloud-init for automation, security automation, and long-term support (LTS)

### **What is Netplan**

* Netplan is the default network configuration tool in Ubuntu 20.04
   * It uses "YAML" files to define network settings and applies them via 
     "systemd- networkd" or "NetworkManager"

### **Why do you have to do so much to change the hostname**

* Linux uses multiple files (/etc/hostname, /etc/hosts, and cloud.cfg) to manage the hostname
* Network services rely on it, so changes must be consistent
* Cloud-init (on cloud-based systems) might reset the hostname on boot unless configured

### **What is Docker and what is it used for**

* Docker is a containerized platform that lets you run applications in isolated environments (containers)
   * Uses Containers -> Lightweight portable environments that include 
     everything needed to run an app
   * Shares the Host OS Kernel -> Unlike VMs, containers dont need a full OS, 
     making them faster and more efficient
   * Uses Images -> Prebuilt templates (docker/getting-started, nginx, ect.) 
     that define a containers setup

### **What do the prerequisites for Docker install do**

* apt-transport-https -> Allows downloading Docker securely over HTTPS
* ca-certificates -> Ensures valid SSL certificates for secure downloads
* curl -> Used to fetch Docker's GPG key and install scripts
* software-properties-common -> Helps manage repositories 

### **What does adding the GPG key to the Docker repository do**

* Ensures Docker packages come for a trusted source
* Without the key, the system won't trust Docker's repository and block installation
* Ensures future Docker updates come from the official source

### **What does adding the Docker repository to APT sources do**

* Allows APT to download Docker directly from Docker's servers
* Without this, APT would only install an older version from Ubuntu's default repositories
* Lets you install, update, and manage Docker just like any other any other package

### **Why do we Install from the Docker repo instead of the default Ubuntu repo**

* The Docker repo provides faster security patches and bug fixes
* The official version is tested and optimized for Docker deployments 

### **What is the Docker hello world application**

* A test container that verifies Docker is installed and working correctly

### **What is a Docker container**

* A lightweight, isolated environment that runs applications with all their dependencies 

### **What is an Image**

* A Docker image is a blueprint for creating containers, it contains:
   * The Application -> Example: Wordpress, Nginx, MySQL
   * Dependencies -> Libraries, configurations, and OS components
   * Instructions -> Defines how the container should run

### **What is the Docker hub**

### **What is Docker Compose**

### **What is a kernel**

### **Why does the container share the hosts kernel instead of its own**

### **Whats the purpose of Arch Linux containers**

### **What is the Docker getting started image**

### **Why do we need to allow**

### **What is Wordpress**

### **What is a "docker-compose.yml" file**

### **What is MySQL**
