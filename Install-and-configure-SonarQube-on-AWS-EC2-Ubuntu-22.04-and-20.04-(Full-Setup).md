# How to install and configure SonarQube on AWS EC2 Ubuntu 22.04 and 20.04 (Full Setup) ?

[Our youtube video](https://youtu.be/vPJjFpAD9aI)

### Server Specification (Please choose as per your requirement):

OS = Ubuntu 22.04 LTS
CPU: 2 vCPU
RAM: 4 GB
Storage: 20 GB


### Security Ports to open for the AWS EC2 server:

i) HTTP = 80
ii) HTTPS = 443
iii) SSH = 22 (open to only required IP)
iv) Custom port = 9000



1) SSH into the Ubuntu Server


2) Let's rejuvenate our Ubuntu server

`sudo apt update`


3) Install OpenJDK 17

`sudo apt install -y openjdk-17-jdk`
`java -version`


4) Install and Configure PostgreSQL

`sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt/ `lsb_release -cs`-pgdg main" /etc/apt/sources.list.d/pgdg.list'`

`wget -q https://www.postgresql.org/media/keys/ACCC4CF8.asc -O - | sudo apt-key add -`

`sudo apt install postgresql postgresql-contrib -y`

`sudo systemctl enable postgresql`

`sudo systemctl start postgresql`

`sudo systemctl status postgresql`

`psql --version`


`sudo -i -u postgres`

`createuser ddsonar`

`psql`

`ALTER USER ddsonar WITH ENCRYPTED password 'mwd#2%#!!#%rgs';`

`CREATE DATABASE ddsonarqube OWNER ddsonar;`

`GRANT ALL PRIVILEGES ON DATABASE ddsonarqube to ddsonar;`

`\l  #To check the created database`

`\du # To check the created database user`

`\q  # Exit PostgreSQL.`

`exit`


5) Download and Install SonarQube

`sudo apt install zip -y`

`sudo wget https://binaries.sonarsource.com/Distribution/sonarqube/sonarqube-10.0.0.68432.zip`

`sudo unzip sonarqube-10.0.0.68432.zip`

`sudo mv sonarqube-10.0.0.68432 sonarqube`

`sudo mv sonarqube /opt/`


6) Add SonarQube Group and User

`sudo groupadd ddsonar`

`sudo useradd -d /opt/sonarqube -g ddsonar ddsonar`

`sudo chown ddsonar:ddsonar /opt/sonarqube -R`


#community branch plugin

`cd /opt/sonarqube/extensions/plugins`

`sudo wget https://github.com/mc1arke/sonarqube-community-branch-plugin/releases/download/1.15.0/sonarqube-community-branch-plugin-1.15.0.jar`

`sonar.web.javaAdditionalOpts=-javaagent:/opt/sonarqube/extensions/plugins/sonarqube-community-branch-plugin-1.15.0.jar=web`

`sonar.ce.javaAdditionalOpts=-javaagent:/opt/sonarqube/extensions/plugins/sonarqube-community-branch-plugin-1.15.0.jar=ce`

7) Configure SonarQube
`sudo vi /opt/sonarqube/conf/sonar.properties`

#add the database user and Database password
`sonar.jdbc.username=ddsonar`

`sonar.jdbc.password=mwd#2%#!!#%rgs`

Also add the url of postgres db

`sonar.jdbc.url=jdbc:postgresql://localhost:5432/ddsonarqube`

`sudo vi /opt/sonarqube/bin/linux-x86-64/sonar.sh`

`RUN_AS_USER=ddsonar` # Add the line in file


8) Setup Systemd service

`sudo vi /etc/systemd/system/sonar.service`


[Unit]

Description=SonarQube service

After=syslog.target network.target

[Service]

Type=forking

ExecStart=/opt/sonarqube/bin/linux-x86-64/sonar.sh start

ExecStop=/opt/sonarqube/bin/linux-x86-64/sonar.sh stop

User=ddsonar

Group=ddsonar

Restart=always

LimitNOFILE=65536

LimitNPROC=4096

[Install]

WantedBy=multi-user.target



`sudo systemctl enable sonar`

`sudo systemctl start sonar`

`sudo systemctl status sonar`


9) Modify Kernel System Limits - SonarQube uses Elasticsearch to store its indices in an MMap FS directory. It requires some changes to the system defaults.

`sudo vi /etc/sysctl.conf`


`vm.max_map_count=262144`

`fs.file-max=65536`

`ulimit -n 65536`

`ulimit -u 4096`

`sudo reboot`


10) Access SonarQube Web Interface

http://IP:9000

default username and password are admin and admin and Change the Old password with a New one.


Extra configurations

Configuring the Reverse Proxy using Nginx


1) Install Nginx

`sudo apt install nginx -y`


2) Adding the DNS records.

` sonarqube.techontarget.com`

3) Create a new Nginx configuration file for the site.

`sudo vi /etc/nginx/sites-enabled/ddsonarqube`

`server {`
`listen 80;`
`server_name sonarqube.onecloudhelper.com;`
`location / {`
`proxy_pass http://127.0.0.1:9000;`
`}`
`}`

`sudo nginx -t`

`sudo systemctl enable nginx`
`sudo systemctl restart nginx`
`sudo systemctl status nginx`

#Use the configured domain.



Installing SSL certificate for maximum security

`sudo snap install --classic certbot # Installing certbot`
`sudo certbot --nginx`

It will ask for some inputs 

then certificates will install automaically and we can access over https.

### ****Reference links -****

branch plugin - https://github.com/mc1arke/sonarqube-community-branch-plugin
***
