# Lab

### **Git on docker01**

**Install**

* sudo apt install git -y

**Clone your Github repo from the docker project**

* git clone https://github.com/connor0329/Docker-Project
* Go into the newly made directory
   * cd Docker-Project

**Add, Commit, and Push your files**

* Write the text "docker01 configuration" into the README.md file just cloned from the "Docker-Project" repo
   * echo "docker01 configuration" > README.md
* Stage all changes (new, modified, and deleted files) in the current directory (Docker-Project) for the next commit
   * git add .
* Confirm that "README.md" has been modified and is staged for commit
   * git status

<img width="401" alt="image" src="https://github.com/user-attachments/assets/6506af06-f7d2-443b-8e1c-686ec1d1a0c0" />

* Set the Git user email to your user and email for commits made from your system
   * git config user.email connor0329@mymail.champlain.edu
* Add your user name
   * git conifg --global user.name "connor0329"
* Download GitHub CLI so you can interact with Github repositories directly from the command line
   * curl -fsSL https://cli.github.com/packages/rpm/gh-cli.repo | sudo tee /etc/yum.repos.d/github-cli.repo 
   * sudo apt install gh
* Authenticate with Github, so you can clone, push and pull from private repositories without always entering credentials
   * gh auth login
   * Select "Github.com", "HTTPS"
   * Type "y"
   * Select Paste an Authentication token
   * Go to github.com, open settings, select developer settings
   * Select personal access tokens, tokens classic, generate new token
   * Copy and paste your authentication token
* Save your changes to your repository with the message "modified the readme"
   * git commit -m "modified the readme"
* Upload your local repository changes to your Github repo
   * git push

### **Git on mgmt01**

**Install**

* Open up your web browser and install the 64-bit Git for Windows

**Clone your repo**

* Open Git Bash
* Clone your repository
   * git clone https://github.com/connor0329/Docker-Project

**Modify your repo**

* Go into the newly made directory from the clone
   * cd Docker-Project
* Make a new directory "mgmt01"
   * mkdir mgmt01
* Echo "hostname" into a README.md file 
   * echo hostname >> README.md
* Add the new README.md file to staging area
   * git add .
* Check the status 
   * git status
* Commit the changes
   * git commit -m "Added mgmt01 directory and README file"
* Push the changes to your repository
   * git push

### **Git on web01**

**Install**

* dnf install git -y

**Clone your Github repo from the docker project**

* git clone https://github.com/connor0329/Docker-Project
* Go into the newly made directory
   * cd Docker-Project

**Setup Github CLI**

* Add your Github username
   * git config --global user.name "connor0329"
* Download GitHub CLI so you can interact with Github repositories directly from the command line
   * curl -fsSL https://cli.github.com/packages/rpm/gh-cli.repo | sudo tee /etc/yum.repos.d/github-cli.repo 
   * dnf -y install gh
* Authenticate with Github, so you can clone, push and pull from private repositories without always entering credentials
   * gh auth login
   * Select "Github.com", "HTTPS"
   * Type "y"
   * Select Paste an Authentication token
   * Go to github.com, open settings, select developer settings
   * Select personal access tokens, tokens classic, generate new token
   * Copy and paste your authentication token

**Creating directories and a shell script**

* Create a linux/ directory and two directories (public-keys and centos7) inside linux/
   * mkdir -p linux/{public-keys,centos7}
* Create the "secure-ssh.sh" file in the "centos7" directory
   * vi centos7/secure-ssh.sh
* Make the "secure-ssh.sh" script executable so it can be run directly
   * chmod +x centos7/secure-ssh.sh

**Add, Commit, and Push your files**

* Add the new directories and files to staging area
   * git add .
* Check the status 
   * git status
* Commit the changes
   * git commit -m "secure ssh"
* Push the changes to your repository
   * git push


# Deliverables

### **Deliverable 1. A screenshot similar to the following that shows the configuration files (not your wiki) added to your github site.  Note how the README.md is displayed**

<img width="696" alt="image" src="https://github.com/user-attachments/assets/db7dfc7b-22a8-42d7-bc89-9a8aeb9b8959" />

Confirming that the README file was properly modified on the Github website as well as showing the message associated with the git commit

### **Deliverable 2.  Provide a screenshot similar to the one above**

<img width="713" alt="image" src="https://github.com/user-attachments/assets/ccbafff2-04e6-49ec-aeda-659a7bc1a403" />

A before/after view where "README.md" is first deleted and then restored

### **Deliverable 3.  Screenshot similar to the one below**

<img width="728" alt="image" src="https://github.com/user-attachments/assets/8a925378-4272-49e0-94c4-fcfa3fb40e38" />

Github repository after successfully adding, committing, and pushing my "mgmt01/README.md" file

* Made a directory named "mgmt01" inside my repository
* That directory contains a README.md file saying "hostname"

### **Deliverable 4.  Re-commit with the comment, “oops”, and push.  Provide a screenshot similar to the one below**

<img width="522" alt="image" src="https://github.com/user-attachments/assets/0b3ffcdd-17a2-406b-9360-3340a02a3ded" />

Corrected the README.md file to display the actual hostname of mgmt01 as well as committing the change with the message "oops:

Steps:

* Add the actual hostname into the README 
   * echo $(hostname) > README.md
* Check the file was updated correctly
   * cat README.md
* Stage the changes 
   * git add .
* Commit with the message "oops"
   * git commit -m "oops"
* Push the changes to your repository
   * git push

### **Deliverable 5.  Provide a screenshot similar to the one below, that shows README.md being pulled.**

<img width="520" alt="image" src="https://github.com/user-attachments/assets/2069d85d-ddd5-4631-96eb-d50c4479df8f" />

Shows that the README.md file was pulled on docker01 after making changes on mgmt01 and pushing them to github

### **Deliverable 6.  Provide a screenshot that shows your submitted secure-ssh.sh file**

<img width="711" alt="image" src="https://github.com/user-attachments/assets/d2e088d8-7aff-48bb-8564-3e67a4b88067" />

Shows the secure-ssh.sh file in your github repository after creating it and add-commit-pushing it

### ****

# Important Facts

### **What is Git and what are we using it for**

### **What is Git Clone**

### **What is Add**

### **What is Commit**

### **What is Push**

### **What is staging**

### **What is Github CLI**

### **What is an Authentication Token**

### **What is Git Checkout**

### **What is Git Pull**

### **What are the directories and shell script for created on web01**

# How the script works

# Code