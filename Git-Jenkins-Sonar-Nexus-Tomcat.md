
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
```
### d. Run Jenkins
```bash
sudo systemctl enable jenkins 
sudo systemctl start jenkins
sudo systemctl status jenkins
```

## 2. Install Sonarqube (Server 2) 

### a. Java Installation
```bash
sudo wget -O /etc/yum.repos.d/jenkins.repo \
    https://pkg.jenkins.io/redhat/jenkins.repo
sudo rpm --import https://pkg.jenkins.io/redhat/jenkins.io-2023.key
sudo dnf upgrade
# Add required dependencies for the jenkins package
sudo dnf install java-11-openjdk
```
### b. Sonarqube Installation
I install Sonarqube in the directory 'opt' with the username 'admin1'. You can change the directory and username as you want
```bash
sudo apt-get update -y 
cd /opt/ 
wget https://binaries.sonarsource.com/Distribution/sonarqube/sonarqube-8.9.10.61524.zip
unzip https://binaries.sonarsource.com/Distribution/sonarqube/sonarqube-8.9.10.61524.zip
mv sonarqube-8.9.10.61524/ sonarqube-8/ 
useradd admin1
passwd admin1
chwon -R admin1:admin1 sonarqube-8/ 
vi sonarqube-8/bin/linux-x86-64/sonar.sh
```

change 
``` 
#RUN_AS_USER= 
```
into 
``` 
RUN_AS_USER=admin1 
```

### b. Sonarqube activation 
``` 
./sonar.sh start 
./sonar.sh status
``` 






