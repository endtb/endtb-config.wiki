(Note--playbooks)

# Upgrade endTB Bahmni from 2.0.1 to 2.1.0

Please follow the below steps to upgrade Bahmni endTB from Release 2.0.1 to 2.1.0

1. Download bahmni-installer and run it using the following commands:

```
sudo yum remove -y bahmni-installer
sudo yum install -y https://dl.bintray.com/bahmni/rpm/rpms/bahmni-installer-0.88-101.noarch.rpm
```

2. Take a backup of the current database and implementation_config directory before proceeding forward
Note: You can also use your own way of taking backup if you have one in place:

```
sudo bahmni -i inventory backup
cp -R /var/www/implementation_config ~/implementation_config_backup
```

3. Copy the latest endtb-config folder to the location /etc/bahmni-installer/deployment-artifacts:

```
cd /etc/bahmni-installer/deployment-artifacts
sudo rm -rf /etc/bahmni-installer/deployment-artifacts/endtb_config
sudo wget https://github.com/endtb/endtb-config/archive/2.1.0.zip
sudo unzip 2.1.0.zip
sudo mv endtb-config-2.1.0 endtb_config
```

4. Manually patching the Oracle Java playbook due to deprecation of old download links.

```
sudo wget https://raw.githubusercontent.com/Bahmni/bahmni-playbooks/release-0.89/roles/oracle-java/defaults/main.yml -O /opt/bahmni-installer/bahmni-playbooks/roles/oracle-java/defaults/main.yml
``` 
 
5. Download inventory file for endTB

```
sudo wget https://raw.githubusercontent.com/endtb/endtb-config/2.1.0/playbooks/examples/inventory -O /etc/bahmni-installer/inventory
```   

6. Change the timezone parameter in /etc/bahmni-installer/setup.yml after the below step

```
sudo wget https://raw.githubusercontent.com/endtb/endtb-config/2.1.0/playbooks/examples/setup.yml -O /etc/bahmni-installer/setup.yml
```

7. Run the installer:
 
```
sudo yum clean all
sudo bahmni -i inventory install
sudo bahmni --implementation_play=/var/www/bahmni_config/playbooks/all.yml -i inventory install-impl
```

8. Run the batch program for the first time:

```
sudo su -s /bin/bash bahmni
/usr/bin/bahmni-batch
```

# Install endTB Bahmni from 2.1.0 for the first time

Please follow the below steps to install Bahmni from Release 2.0.1 with the base database dump provided for endTB.

1. Install the bahmni-installer along with its pre-requisite software using the following commands:

```
sudo yum install -y unzip wget
sudo yum install -y https://dl.bintray.com/bahmni/rpm/rpms/bahmni-installer-0.88-101.noarch.rpm
```

2. Copy the latest endtb-config folder and base database dump (from endtb-config folder) to the location /etc/bahmni-installer/deployment-artifacts:

```
cd /etc/bahmni-installer/deployment-artifacts
sudo wget https://github.com/Bahmni/endtb-config/archive/2.1.0.zip
sudo unzip 2.1.0.zip
sudo mv endtb-config-2.1.0 endtb_config
sudo cp endtb_config/dbdump/mysql_dump.sql openmrs_backup.sql
```

3. Manually patching the Oracle Java playbook due to deprecation of old download links:

```
sudo wget https://raw.githubusercontent.com/Bahmni/bahmni-playbooks/release-0.89/roles/oracle-java/defaults/main.yml -O /opt/bahmni-installer/bahmni-playbooks/roles/oracle-java/defaults/main.yml
```

4. Download inventory file for endTB: 

```
sudo wget https://raw.githubusercontent.com/Bahmni/endtb-config/2.1.0/playbooks/examples/inventory -O /etc/bahmni-installer/inventory
```

5. Change the timezone parameter in /etc/bahmni-installer/setup.yml after the below step:

```
sudo wget https://raw.githubusercontent.com/endtb/endtb-config/2.1.0/playbooks/examples/setup.yml -O /etc/bahmni-installer/setup.yml

```

6. Run the installer:

```
sudo yum clean all
sudo bahmni -i inventory install
sudo bahmni --implementation_play=/var/www/bahmni_config/playbooks/all.yml -i inventory install-impl

```

7. Run the batch program for the first time:

```
sudo su -s /bin/bash bahmni
/usr/bin/bahmni-batch

```
