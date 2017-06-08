(Note--playbooks)

# Upgrade endTB Bahmni from 2.0.1 to 2.1.0

Please follow the below steps to upgrade Bahmni endTB from Release 2.0.1 to 2.1.0

1. Download bahmni-installer and run it using the following commands:

> sudo yum remove -y bahmni-installer <br/>
> sudo yum install -y https://dl.bintray.com/bahmni/rpm/rpms/bahmni-installer-0.88-101.noarch.rpm

2. Take a backup of the current database and implementation_config directory before proceeding forward
Note: You can also use your own way of taking backup if you have one in place:

> sudo bahmni -i inventory backup <br/>
> cp -R /var/www/implementation_config ~/implementation_config_backup

3. Copy the latest endtb-config folder to the location /etc/bahmni-installer/deployment-artifacts:

> cd /etc/bahmni-installer/deployment-artifacts <br/>
> sudo rm -rf /etc/bahmni-installer/deployment-artifacts/endtb_config <br/>
> sudo wget https://github.com/endtb/endtb-config/archive/2.1.0.zip <br/>
> sudo unzip 2.1.0.zip <br/>
> sudo mv endtb-config-2.1.0 endtb_config

4. Run the installer:
 
> sudo yum clean all <br/>
> sudo bahmni -i inventory install <br/>
> sudo bahmni --implementation_play=/var/www/bahmni_config/playbooks/all.yml -i inventory install-impl
 
5. Run the batch program for the first time:

> sudo su -s /bin/bash bahmni <br/>
> /usr/bin/bahmni-batch
