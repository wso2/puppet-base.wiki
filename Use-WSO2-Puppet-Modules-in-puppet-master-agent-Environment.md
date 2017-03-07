##Table of Contents

- [Overview](#overview)
- [Instructions](#instructions)
    * [Task 1 - Setup two instances](#task-1---setup-two-instances)
    * [Task 2 - Setup Puppet Master and puppet agent](#task-2---setup-puppet-master-and-puppet-agent)
       - [2.1. Installing puppet](#21-installing-puppet)
          * [2.1.1. Puppet Master](#211-puppet-master)
          * [2.1.2. Puppet agent](#212-puppet-agent)
       - [2.2. Configuring puppet](#22-configuring-puppet)
          * [2.2.1. Puppet Master](#221-puppet-master)
          * [2.2.2. Puppet agent](#222-puppet-agent)
    * [Task 3 - Perform a catalog run to setup product instance](#task-3---set-facter-variables-and-perform-a-puppet-agent-run)

##Overview
This will provide a sequence for you to follow in testing your WSO2 product of interest for a standalone deployment setup in a given puppet agent instance.  
This can be considered as a guide to setting up your own Puppet Master/Agent environment given that you manually set up the instances.  

**Note**: Tested Operating systems.
- Ubuntu 14.04
- RedHat Enterprise Linux 6.7 

This document contains installation instructions specific to Ubuntu 14.04 LTS.

##Instructions
For the ease of understanding, we have divided the instructions into 3 Tasks.  
- Task 1. Setup two instances  
- Task 2. Setup Puppet Master and puppet agent  
- Task 3. Perform a catalog run to configure product instance  

### Task 1 - Setup two instances  
This can be either two cloud instances, two physical computer instances or two local VM instances.  
You must be able to ssh to both the instances. One will be prepared as Puppet Master and the other as Puppet Agent.  

### Task 2 - Setup Puppet Master and Puppet Agent  
First, we will install Puppet Master and Puppet Agent. Then we will configure both Master and Agent respectively.  
#### 2.1. Installing puppet  
##### 2.1.1. Puppet Master  
1. Login to Puppet Master as the super user.  
2. Issue the following commands.  

   ```bash  
   > # Sync time between the Master and the Agent
   > ntpdate pool.ntp.org ; apt-get update && sudo apt-get -y install ntp ; service ntp restart  
   > cd /tmp  
   > # Download and install Puppet distribution
   > wget https://apt.puppetlabs.com/puppetlabs-release-trusty.deb  
   > dpkg -i puppetlabs-release-trusty.deb  
   > apt-get update  
   > apt-get install puppetmaster  
   ```  
3. Check the puppet version as: ```puppet -V```.  
   Puppet version Should be 3.8.3 or higher.  
4. Edit ```etc/hostname``` file and set property hostname.  

   ```
   puppetmaster
   ```  
5. Edit your Puppet Master hosts file ```/etc/hosts``` as follows and set Puppet Master hostname.  

   ```
   127.0.0.1 localhost  
   127.0.0.1 puppetmaster  
   ```  
6. For production deployments configure Puppet Master with Passenger and Apache
https://docs.puppet.com/puppet/4.5/reference/passenger.html

##### 2.1.2. Puppet Agent  
1. Login to Puppet Agent as the super user.  
2. Issue the following commands.  

   ```bash
   > wget https://apt.puppetlabs.com/puppetlabs-release-trusty.deb  
   > dpkg -i puppetlabs-release-trusty.deb  
   > apt-get update  
   > apt-get install puppet  
   ```  
3. Edit ```etc/hostname``` file and set property hostname.  

   ```
   default
   ```  
You can use different hostnames for agent nodes. Hostname entries should be updated in site.pp and you can find the detail information in the coming steps.

4. Edit ```/etc/hosts``` file of your Puppet  Agent.  
  
   ```
   127.0.0.1 localhost  
   192.168.19.XXX puppet # Puppet Master's IP address  
   ```  

#### 2.2. Configuring puppet  
##### 2.2.1. Puppet Master  
1. Login to Puppet Master as the super user.  
2. Create a directory ```/etc/puppet/environments/production/```.  
3. Modify ```/etc/puppet/puppet.conf``` file of Puppet Master appending the following to ```[main]``` and ```[master]``` sections accordingly.  

   ```
   [main]
   dns_alt_names=puppetmaster,puppet
   environmentpath = $confdir/environments
   hiera_config = /etc/puppet/hiera.yaml

   [master]
   autosign=true
   ```  
4. Before restarting the Puppet Master, clean all certificates, including Puppet Master’s certificate which is having its old DNS alt names.  

   ```bash
   > puppet cert clean --all
   ```  
5. Restart the Puppet Master for new configuration changes to take effect and to regenerate the certificate with the new dns_alt_names.  

   ``` bash
   > service puppetmaster restart
   ```  

6. *Download following packages from the github pages.* 
 
   i. wso2-puppet-common-1.0.0.zip [\[https://github.com/wso2/puppet-common/releases/tag/v1.0.0\]](https://github.com/wso2/puppet-common/releases/tag/v1.0.0)

   ii. wso2-wso2base-1.0.0.tar.gz [\[https://github.com/wso2/puppet-base/releases/tag/v1.0.0\]](https://github.com/wso2/puppet-base/releases/tag/v1.0.0)  
                                                                                 
   iii. wso2base-puppet-module-hieradata-1.0.0.zip [\[https://github.com/wso2/puppet-base/releases/tag/v1.0.0\]](https://github.com/wso2/puppet-base/releases/tag/v1.0.0)
   
   iv. wso2-wso2am_runtime-2.1.0.tar.gz [\[https://github.com/wso2/puppet-apim/releases/tag/v2.1.0\]](https://github.com/wso2/puppet-apim/releases/tag/v2.1.0)
   
   v. wso2am-runtime-puppet-module-hieradata-2.1.0.zip [\[https://github.com/wso2/puppet-apim/releases/tag/v2.1.0\]](https://github.com/wso2/puppet-apim/releases/tag/v2.1.0)
   
7. *Prepare puppet modules*  

   i. Extract wso2-wso2base-1.0.0.tar.gz and rename the folder name as wso2base. Copy that folder to ```/etc/puppet/environments/production/modules/```.  
   
   ii. Extract wso2-wso2am_runtime-2.1.0.tar.gz and rename the folder name as wso2am_runtime. Copy that folder to ```/etc/puppet/environments/production/modules/```.  
      
   iii. Install java module from puppet forge [\[2\]](https://forge.puppetlabs.com/7terminals/java).

       ```bash
       > puppet module install 7terminals-java  
       ```  
   
   iv. Install stdlib module from puppet forge [\[3\]](https://forge.puppetlabs.com/puppetlabs/stdlib).  

       ```bash
       > puppet module install puppetlabs-stdlib  
       ```  

8. *Prepare hieradata*  
   
   i. Unzip wso2-puppet-common-1.0.0.zip and copy ```hiera.yaml``` to ```/etc/puppet```  
   
   ii. Edit ```hiera.yaml``` file yaml data directory location as follows.

       ```yaml
       :yaml:
           :datadir: "/etc/puppet/hieradata/%{::environment}"
       ```
   
   iii. Unzip wso2base-puppet-module-hieradata-1.0.0.zip and copy```hieradata``` folder to ```/etc/puppet/```. This is common hieradata.
   
   iv. Unzip wso2am-runtime-puppet-module-hieradata-2.1.0.zip and copy```hieradata``` folder to ```/etc/puppet/```. This is API Manager hieradata.
   You need to merge common hieradata and API Manager hieradata.
   
   v. Rename ```/etc/puppet/hieradata/dev -> /etc/puppet/hieradata/production```  

9. *Prepare ```site.pp``` manifest*  

   i. Copy ```site.pp``` to ```/etc/puppet/environments/production/manifests/``` location. 
   You can find the ```site.pp``` file in wso2-puppet-common-1.0.0/manifests location.

10. *Prepare files/packs*  

    i. Copy the pack file (e.g.: ```wso2am-2.1.0.zip```) to ```/etc/puppet/environments/production/modules/wso2am_runtime/files```  
    
    ii. Create folder ```../modules/wso2base/files```  
    
    iii. Copy jdk installation file (e.g.: ```jdk-8u112-linux-x64.tar.gz```) to ```../modules/wso2base/files```  
    
    iv. Add jdk version (home) and filename information to ```/etc/puppet/hieradata/production/wso2/common.yaml```  
    
    v. Add host entry to /etc/puppet/hieradata/production/wso2/common.yaml as follows
    ```   
    puppetmaster:
      ip_address: [your_puppet_master_ip_here]
      hostname: puppet
    ```
    (This is an Optional Task. You can add any host entries in this way.)

##### 2.2.2. Puppet Agent  

1. Login to Puppet Agent as the super user  

2. Modify ```/etc/puppet/puppet.conf``` file of Puppet Agent appending the following to the ```[main]``` section.  

   ```
   [main]  
   server = puppet  
   ```

### Task 3 - Set Facter variables and perform a Puppet Agent run.  

Following sample files attached are for ```APIM 2.1.0``` [1], [2].   

1. Modify the ```deployment.conf``` file according to your product.  
2. Login to Puppet Agent as super user.  
3. Copy the modified file ```deployment.conf``` [1] -> ```/opt/deployment.conf```.  
4. Copy the file ```setup.sh``` [2] -> ```/opt/setup.sh``` and execute the following command.  

   ```
   > chmod 755 setup.sh  
   ```  
5. Run following command to setup WSO2 product instance.  

   ```
   > ./setup.sh  
   ```  

An instance of a standard WSO2 product given version of your choice will be installed.  
e.g.:   
CARBON_HOME ->  ```/mnt/wso2am-2.1.0```  
For ```APIM 2.1.0``` the complete deployment time (deployment + server startup) will be approximately 1 minute.  

[1] deployment.conf  
```
product_name=wso2am_runtime
product_version=2.1.0
product_profile=default
environment=production
vm_type=openstack
use_hieradata=true
platform=default
pattern=pattern-0
```  
[2] setup.sh  
```bash
#!/bin/bash
echo "#####################################################"
echo "                   Starting cleanup "
echo "#####################################################"

ps aux | grep -i wso2 | awk '{print $2}' | xargs kill -9

echo "#####################################################"
echo "               Setting up environment "
echo "#####################################################"

mkdir -p /etc/facter/facts.d
cp deployment.conf /etc/facter/facts.d/deployment_pattern.txt 

echo  "#####################################################"  
echo  " Installing "  
echo  "#####################################################"  

puppet agent --enable  
puppet agent -vt  
puppet agent --disable
```  