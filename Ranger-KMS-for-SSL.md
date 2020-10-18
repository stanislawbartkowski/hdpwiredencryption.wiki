https://docs.cloudera.com/HDPDocuments/HDP3/HDP-3.1.5/configuring-hdfs-encryption/content/enabling_ssl_for_ranger_kms.html

# Enable Ranger Plugin KMS for SSL

## Create Ranger KMS Plugin keystore and truststore

On Ranger KMS host, create self-signed keystore. While creating the keystore, remember the CN name. It should be different than any other plugin CN names.<br>

> cd /etc/ranger/kms/conf/<br>
> keytool -genkey -keyalg RSA -alias rangerKMSAgent -keystore ranger-plugin-keystore.jks   -validity 360 -keysize 2048<br>
```
Enter keystore password:  
Re-enter new password: 
What is your first and last name?
  [Unknown]:  rangerkmsplugin
What is the name of your organizational unit?
  [Unknown]:  AA
What is the name of your organization?
  [Unknown]:  BB

```
