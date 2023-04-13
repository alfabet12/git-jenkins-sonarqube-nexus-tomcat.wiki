
# Preparation
 
* Make 4 VM that is connected to the internet and can communicate with each other. I used a virtual box with each VM using OS Ubuntu 20.04 server.  
* Take the source from this link as a sample for deployment : https://github.com/bcreddydevops/chinna-app.git 


## 1. Install Jenkins (Server 1) 

### a. Basic configuration for the Jenkins server
```bash
 sudo apt-get update -y  
 sudo apt-get upgrade -y  
 hostnamectl set-hostname Jenkins
```
### b. Jenkins Installation 
```bash
 curl -fsSL https://pkg.jenkins.io/debian/jenkins.io-2023.key | sudo tee \
  /usr/share/keyrings/jenkins-keyring.asc > /dev/null
 echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] \
  https://pkg.jenkins.io/debian binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null
 sudo apt-get update
 sudo apt-get install jenkins
```
### c. Java Installation
```bash
sudo wget -O /etc/yum.repos.d/jenkins.repo \
    https://pkg.jenkins.io/redhat/jenkins.repo
sudo rpm --import https://pkg.jenkins.io/redhat/jenkins.io-2023.key
sudo dnf upgrade
# Add required dependencies for the jenkins package
sudo dnf install java-11-openjdk
sudo dnf install jenkins
```
### d. Run Jenkins
```bash
sudo systemctl enable jenkins 
sudo systemctl start jenkins
sudo systemctl status jenkins
```









