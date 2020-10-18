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

Create Ranger KMS truststore by importing Ranger Admin public certificate.<br>

> keytool -import -file /root/ranger-admin-trust.cer -alias rangeradmintrust -keystore ranger-plugin-truststore.jks<br>

## Configure Ranger KMS Plugin

Ambari->Ranger KMS->Config->Advanced<br>
Advanced ranger-kms-policymgr-ssl<br>

| Property | Value
| --------- | --------- |
| xasecure.policymgr.clientssl.keystore | /etc/ranger/kms/conf/ranger-plugin-keystore.jks
| xasecure.policymgr.clientssl.keystore.password | secret
| xasecure.policymgr.clientssl.truststore | /etc/ranger/kms/conf/ranger-plugin-truststore.jks
| xasecure.policymgr.clientssl.truststore.password | secure

## Add Ranger KMS plugin certificate into Ranger Admin truststore

Export Ranger KMS Plugin certificate<br>
> cd /etc/ranger/admin/conf<br>
> keytool -export -keystore ranger-plugin-keystore.jks  -alias rangerKMSAgent -file ranger-kmsAgent-trust.cer<br>

On Ranger Admin host<br>
> cd /etc/ranger/admin/conf<br>
> keytool -import -file /root/ranger-kmsAgent-trust.cer   -alias rangerkmsAgentTrust -keystore ranger-admin-truststore.jks<br>

# Enable Ranger KMS Server for SSL

## Create Ranger KMS Server keystore

Use CA-signed keystore or create self-signed certificates

>cd /etc/ranger/kms/conf<br>
>keytool -genkey -keyalg RSA -alias cert -keystore ranger-kms-keystore.jks -validity 360 -keysize 2048<br>

Secure all keystores

> chown kms:kms *.jks<br>
> chmod 400 *.jks<br>

## Add Ranger KMS Server certificate to Ranger Admin truststore

Export KMS Server public certificate<br>

> keytool -export -keystore ranger-kms-keystore.jks -alias cert -file ranger-kms-trust.cer<br>

On Ranger Admin node, import Ranger KMS certificate
> cd /etc/ranger/admin/conf<br>
> keytool -import -file /root/ranger-kms-trust.cer   -alias  rangerkms  -keystore ranger-admin-truststore.jks<br>

## Add Ranger KMS Server into HDFS "all client" truststore

> /etc/security/clientKeys<br>
> keytool -import -file /root/ranger-kms-trust.cer  -alias rangerkms -keystore allkeys.jks<br>

Important: the same copy of upgraded *allkeys.jks* truststore should be distributed across all cluster.

## Configure Ranger KMS Server

Ambari->Ranger KMS->Configs->Advanced<br>
Advanced ranger-kms-site<br>

| Property | Value |
| --------- | ----------- |
| ranger.service.https.attrib.keystore.file |  /etc/ranger/kms/conf/ranger-kms-keystore.jks
| ranger.service.https.attrib.client.auth | auth
| ranger.service.https.attrib.keystore.keyalias | cert
| ranger.service.https.attrib.keystore.pass | secret
| ranger.service.https.attrib.ssl.enabled | on
| ranger.service.https.port | 9393 (default)

## Verify correct Ranger KMS URL in HDFS

Ambari->HDFS->Configs->Advanced 

Verify secure HTTP and valid port number (9393)

| Property | Value
| ---- | ----- |
| dfs.encryption.key.provider.uri | kms://https@hdm2.sb.com:9393/kms
| hadoop.security.key.provider.path | kms://https@hdm2.sb.com:9393/kms

## Restart them all

Restart Ranger, Ranger KMS and HDFS

# Configure Policy Manager UI

Log into Ranger KMS UI. It is the same URL as Ranger Admin UI but use *keyadmin* login user.<br>

Acccess Manager->Service Manager->\<cluster name\>_kms

Add *commonNameForCertificate* property, it is not defined as default.

| Property | Value 
| ----- | ----- |
| KMS URL | kms://https@hdm2.sb.com:9393/kms |
| commonNameForCertificate | rangerkmsplugin




