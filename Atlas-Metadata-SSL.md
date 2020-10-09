# Enable Atlas Ranger Plugin for SSL

Very similar steps like HDFS plugin by tailored for Atlas Metadata component

https://github.com/stanislawbartkowski/hdpwiredencryption/wiki/SSL-Ranger-UI-HDFS-Ranger-Plugin#hdfs-ranger-plugin

## Create keystores

On Atlas Metadata node, prepare Ranger plugin keystore

> cd /etc/atlas/conf<br>

Important: keep in mind CN name, do not use FQDN hostname, the CN name should be different than all other plugins CN names.

> keytool -genkey -keyalg RSA -alias rangerAtlasAgent -keystore ranger-plugin-keystore.jks -validity 360 -keysize 2048<br>
```
Enter keystore password:  
What is your first and last name?
  [Unknown]:  rangeratlasplugin
What is the name of your organizational unit?
  [Unknown]:  AA
What is the name of your organization?
  [Unknown]:  BB

```
Create Atlas Ranger Plugin truststore, import Ranger Admin certificate<br>
> keytool -import -file /root/ranger-admin-trust.cer -alias rangeradmintrust -keystore ranger-plugin-truststore.jks

Secure stores<br>
> chown atlas: *.jks<br>
> chmod 400 *jks<br>

Export Ranger Plugin certificate<br>
> keytool -export -keystore ranger-plugin-keystore.jks -alias rangerAtlasAgent -file ranger-atlasAgent-trust.cer<br>

On Ranger Admin node, import certificate into Ranger Admin trustore, use a different alias name.

> cd /etc/ranger/admin/conf<br>
> keytool -import -file /root/ranger-atlasAgent-trust.cer -alias rangerAtlasAgentTrust -keystore ranger-admin-truststore.jks<br>

## Configure Atlas Ranger Plugin

Atlas->Configs->Advanced->Advanced ranger-stlas-policymgr-ssl
| Property | Sample value |
| ----- | ------------ |
| xasecure.policymgr.clientssl.keystore | /etc/atlas/conf/ranger-plugin-keystore.jks  |
| xasecure.policymgr.clientssl.keystore.password | secret |
| xasecure.policymgr.clientssl.truststore | /etc/atlas/conf/ranger-plugin-truststore.jks |
| xasecure.policymgr.clientssl.truststore.password | secret |

Restart Atlas and Ranger

Ranger Admin UI-> Access Manager -> <cluster_name>_hbase <br>
Provide DN of Ranger HBase plugin certificate to *Common Name for Certificate* field.

![](https://github.com/stanislawbartkowski/hdpwiredencryption/blob/master/images/Zrzut%20ekranu%20z%202020-10-08%2023-50-52.png)

# Verify

Audit-> Plugins <br>

<cluster>_hbase should declare *HTTP Response Code* 200 with fresh date.

![](https://github.com/stanislawbartkowski/hdpwiredencryption/blob/master/images/Zrzut%20ekranu%20z%202020-10-08%2023-54-23.png)
