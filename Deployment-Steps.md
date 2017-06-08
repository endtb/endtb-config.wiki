(Note--playbooks)

# Upgrade endTB Bahmni from 2.0.1 to 2.1.0

Please follow the below steps to upgrade Bahmni from Release 2.0.1 to 2.1.0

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

4. Copy the inventory file from here to /etc/bahmni-installer.  Ensure that the previously existing inventory file is updated with the latest one.  The setup.yml file is downloaded using the below commands. Once it is downloaded ensure that the timezone field is updated with the actual server timezone:

> #Manually patching the Oracle Java playbook due to deprecation of old download links <br/>
> sudo wget https://raw.githubusercontent.com/Bahmni/bahmni-playbooks/release-0.89/roles/oracle-java/defaults/main.yml -O /opt/bahmni-installer/bahmni-playbooks/roles/oracle-java/defaults/main.yml
 
> #Download inventory file for endTB <br/>
> sudo wget https://raw.githubusercontent.com/Bahmni/endtb-config/2.0.1/playbooks/examples/inventory -O /etc/bahmni-installer/inventory
    
> #Change the timezone parameter in /etc/bahmni-installer/setup.yml after the below step <br/>
> sudo wget https://raw.githubusercontent.com/Bahmni/endtb-config/2.0.1/playbooks/examples/setup.yml -O /etc/bahmni-installer/setup.yml
 
> sudo yum clean all <br/>
> sudo bahmni -i inventory install <br/>
> sudo bahmni --implementation_play=/var/www/bahmni_config/playbooks/all.yml -i inventory install-impl
  
> #Run the batch program for the first time <br/>
> sudo su -s /bin/bash bahmni <br/>
> /usr/bin/bahmni-batch
