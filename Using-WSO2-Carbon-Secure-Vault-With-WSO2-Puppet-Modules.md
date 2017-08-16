## Setting Up Secure Vault Configuration
With the new release of WSO2 Puppet Base and the corresponding product Puppet Modules, how WSO2 Carbon Secure Vault is applied on the products has been changed. In brief, following steps need to be done in order to use WSO2 Carbon Secure Vault.

1. [Run Cipher Tool manually with the pack](run-cipher-tool-manually)
2. [Copy Secure Vault files to Puppet folder](copy-secure-vault-files-to-puppet-folder)
4. [Run Puppet agent](run-puppet-agent)

The aim of this approach is to enable a simpler work flow for Secure Vault in Puppet Modules, without generating too many side effects that might interfere with continuous Puppet runs. Simply, what Puppet does here is to copy a bunch of files related to Secure Vault, and add a Secure Vault required Namespace to XML configuration file elements. This way, Cipher Tool execution is off-loaded from Puppet execution.

### Run Cipher Tool manually
The aim of the first step is to generate and update the `cipher-tool.properties` file and the `cipher-text.properties` file which are needed for the Secure Vault to decipher the passwords.

A typical `cipher-tool.properties` file would look like the following.
It contains the information on how Cipher Tool should behave.

```Ini
Carbon.Security.KeyStore.Password=repository/conf/carbon.xml//Server/Security/KeyStore/Password,false
Carbon.Security.KeyStore.KeyPassword=repository/conf/carbon.xml//Server/Security/KeyStore/KeyPassword,false
Carbon.Security.TrustStore.Password=repository/conf/carbon.xml//Server/Security/TrustStore/Password,false
UserManager.AdminUser.Password=repository/conf/user-mgt.xml//UserManager/Realm/Configuration/AdminUser/Password,false
Datasources.WSO2_CARBON_DB.Configuration.Password=repository/conf/datasources/master-datasources.xml//datasources-configuration/datasources/datasource[name='WSO2_CARBON_DB']/definition[@type='RDBMS']/configuration/password,false
Server.Service.Connector.keystorePass=repository/conf/tomcat/catalina-server.xml//Server/Service/Connector[@keystorePass],true
```

Each line is in the following format
```
{Alias}={File/Path/Relative/To/CARBON_HOME}/{XPath/To/Element}
```

Before running the Cipher Tool, the above values have to be set. After running the tool, it will generate `cipher-text.properties` file, which contains the actual encrypted password for each Alias.

1. Unzip the pack that is being used in Puppet to a temporary location.
2. Edit `PRODUCT_HOME/repository/conf/security/cipher-tool.properties` file to match requirements. To get more information on how to run the Cipher Tool, please refer to [WSO2 Carbon Secure Vault Documentation](https://docs.wso2.com/display/ADMIN44x/Encrypting+Passwords+with+Cipher+Tool).
3. Run Cipher Tool.

The above two files can be found at `PRODUCT_HOME/repository/conf/security/` folder, after the Cipher Tool execution.

### Copy Secure Vault files to Puppet folder
For Puppet to copy the above two files in to the target location, they have to be first copied in to the Puppet Master location (or wherever `PUPPET_HOME` is), and the `file_list` in Hieradata has to be updated for Puppet to be aware about them.

1. Copy `cipher-tool.properties`, `cipher-text.properties` and `secret-conf.properties` from the temporary product location to Puppet Master files folder. For example, for WSO2 IS, the copy command would look like the following.
```bash
mkdir -p /etc/puppet/environments/production/modules/wso2is/files/configs/repository/conf/security
cp PRODUCT_HOME/repository/conf/security/cipher-* /etc/puppet/environments/production/modules/wso2is/files/configs/repository/conf/security/
cp PRODUCT_HOME/repository/conf/security/secret-conf.properties /etc/puppet/environments/production/modules/wso2is/files/configs/repository/conf/security/
```
2. Create the `password-tmp` file at the following place, and include the Key Store password in it. This file is required by the Secure Vault to decrypt the passwords at runtime. WSO2 Carbon will delete this file after initially reading the content.
```bash
echo "wso2carbon" >> /etc/puppet/environments/production/modules/wso2is/files/configs/password-tmp
```
3. Uncomment the following lines in the product profile YAML file (ex: `default.yaml`) or WSO2 Common YAML file (`common.yaml`).
```yaml
# File list to be copied to the product folder, if there are changes found in the files, the system
# service will be restarted
wso2::file_list:
 - repository/conf/security/cipher-tool.properties
 - repository/conf/security/cipher-text.properties
 - repository/conf/security/secret-conf.properties

# Files to be copied to the product folder when restarting the system service
wso2::service_refresh_file_list:
  - password-tmp
```
4. Enable Secure Vault mode in Hiera by setting the following configuration to `true` in product profile YAML file (ex: `/etc/puppet/hieradata/production/wso2/wso2is/pattern-1/default.yaml`)
```yaml
wso2::enable_secure_vault: true
```

### Run Puppet agent
After initially setting up the above configuration, running Puppet agent (or `puppet apply`) consecutively would not need those steps to be repeated. In other words, the above effort is only for the initial setup phase, and manually running Cipher Tool is ideally required only once. It would be needed again, if the Key Store changes.

This enables the Puppet agent to be run over an over again without having to update the templates, and having to restart the WSO2 Service.

In the puppet agent, open the `/etc/default/puppet` configuration file and set "**START=yes**". `/etc/default/puppet` should be similar to what is shown below:

```bash
# Defaults for puppet - sourced by /etc/init.d/puppet

# Enable puppet agent service?
# Setting this to "yes" allows the puppet agent service to run.
# Setting this to "no" keeps the puppet agent service from running.
START=yes

# Startup options
DAEMON_OPTS=""
```
Run the following commands in the puppet agent

```
puppet agent --enable
puppet agent -vt
```

## Enabling Secure Vault specific Configuration Options in Puppet Templates
For WSO2 Carbon Password Resolver to identify whether a particular field is encrypted and should be retrieved via Secure Vault, it checks for the existence of attribute `svns:secretAlias`. The value of this attribute is used as the alias that is used as a key to query Secure Vault. For an example the difference between an unencrypted and encrypted `UserManager/Realm/Configuration/AdminUser/Password` filed is as follows.

```xml
<UserManager>
    <Realm>
        <Configuration>
                <AddAdmin>true</AddAdmin>
            <AdminRole>admin</AdminRole>
            <AdminUser>
                <UserName>admin</UserName>
                <Password>admin</Password>
            </AdminUser>
...
</UserManager>
```
```xml
<UserManager xmlns:svns="http://org.wso2.securevault/configuration">
    <Realm>
        <Configuration>
                <AddAdmin>true</AddAdmin>
            <AdminRole>admin</AdminRole>
            <AdminUser>
                <UserName>admin</UserName>
                <Password svns:secretAlias="UserManager.AdminUser.Password">password</Password>
            </AdminUser>
...
</UserManager>
```

To identify the differences in brief,

1. A new XML Namespace is defined : `xmlns:svns="http://org.wso2.securevault/configuration"`
2. The `Password` field has a new attribute : `svns:secretAlias="UserManager.AdminUser.Password"`
3. The value of the `Password` field is changed to a non-meaningful value: `password`

Puppet Modules currently contain template level logic to do the above modifications in the case of Secure Vault enabled mode, for the basic list of files that are handled by Secure Vault. These files are,

1. carbon.xml
2. user-mgt.xml
3. master-datasources.xml
4. catalina-server.xml

If any new file template needs the same changes to be done, the following Puppet template modifications should be done.

1. Addition of the new XML Namespace
```ruby
<% if @enable_secure_vault %>
    <axisconfig xmlns:svns="http://org.wso2.securevault/configuration">
<%- else -%>
    <axisconfig>
<% end %>
```
2. Addition of the attribute to the particular fields and put a non-meaningful password
```ruby
<% if @enable_secure_vault %>
    <Password svns:secretAlias="AxisConfig.Clustering.Password">password</Password>
<%- else -%>
    <Password><%= @clustering['password'] %></Password>
<% end %>
```