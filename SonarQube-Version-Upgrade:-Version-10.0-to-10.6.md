# Steps for Upgrading SonarQube

This guide provides step-by-step instructions for upgrading SonarQube from version 10.0 to 10.6. Follow the steps carefully, and ensure you take backups before making any changes. For any issues during the upgrade, refer to the logs and ensure all configurations are properly migrated.


## 1. Download the New Version

Use the following command to download SonarQube 10.6.0:

`sudo wget https://binaries.sonarsource.com/Distribution/sonarqube/sonarqube-10.6.0.92116.zip`


## 2. Stop the SonarQube Service

Ensure SonarQube is not running before the upgrade:

`sudo systemctl stop sonar.service`


## 3. Backup Existing SonarQube Installation
 Create a backup of the current SonarQube installation:

`sudo mv /opt/sonarqube /opt/sonarqube_10.0_backup`


## 4. Unzip and Configure the New Version

Unzip the downloaded file and move it to the appropriate directory:

`unzip 10.6.0.92116.zip`

`sudo mv sonarqube-10.6.0.92116 /opt/sonarqube`

## 5. Install Community Branch Plugin

Install the SonarQube Community Branch Plugin:

`cd /opt/sonarqube/extensions/plugins`

`sudo wget https://github.com/mc1arke/sonarqube-community-branch-plugin/releases/download/1.22.0/sonarqube-community-branch-plugin-1.22.0.jar`

## 6. Compare Configuration Files 

Check for differences in the configuration files:

`diff -r /opt/sonarqube_10.0_backup/conf /opt/sonarqube/conf`


## 7. Update sonar.properties

Update the necessary properties in the new SonarQube configuration file:

`sonar.jdbc.username=ddsonar`

`sonar.jdbc.password=mwd#2%#!!#%rgs`

`sonar.jdbc.url=jdbc:postgresql://localhost:5432/ddsonarqube`

`sonar.web.javaAdditionalOpts=-javaagent:/opt/sonarqube/extensions/plugins/sonarqube-community-branch-plugin-1.22.0.jar=web`

`sonar.ce.javaAdditionalOpts=-javaagent:/opt/sonarqube/extensions/plugins/sonarqube-community-branch-plugin-1.22.0.jar=ce`

## 8. Set Permissions

Ensure the correct ownership and permissions are set for the new installation:


`sudo chown -R ddsonar:ddsonar /opt/sonarqube`

`sudo chmod -R 755 /opt/sonarqube`

`sudo chown -R ddsonar:ddsonar /opt/sonarqube
 sudo chmod -R 755 /opt/sonarqube`

## 9. Start SonarQube

Restart SonarQube and check its status:

`sudo systemctl start sonarqube`

`sudo systemctl status sonarqube`

## 10. Backup the Database
Create a backup of the SonarQube database:

`sudo mkdir -p /opt/backup/`

`sudo pg_dump -U ddsonar -h localhost -F c -b -v -f /opt/backup/sonarqube_backup.dump ddsonarqube`

## 11. Apply Database Migrations
Navigate to the following URL to apply necessary database migrations:

http://<SonarQube-URL>/setup
This will ensure the database schema is updated to match the new version.

## 12. View Logs
Monitor logs to verify that everything is working correctly:

`tail -f /opt/sonarqube/logs/*.log`

After completing the upgrade, make sure to test your SonarQube instance thoroughly to ensure all services are functioning as expected. For any additional help, consult the official SonarQube documentation. Happy coding!