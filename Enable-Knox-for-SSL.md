# Enable Knox Ranger Plugin for SSL

Very similar steps like HDFS plugin only tailored for Knox Gateway

https://github.com/stanislawbartkowski/hdpwiredencryption/wiki/SSL-Ranger-UI-HDFS-Ranger-Plugin#hdfs-ranger-plugin

## Create keystores

On Knox Gateway node, prepare Ranger plugin keystore.

> cd /etc/knox/conf/<br>

Important: keep in mind CN name, do not use FQDN hostname, the CN name should be different than all other plugins CN names.

> keytool -genkey -keyalg RSA -alias rangerKnoxAgent -keystore ranger-plugin-keystore.jks -validity 360 -keysize 2048<br>
```
Enter keystore password:  
What is your first and last name?
  [Unknown]:  rangerknoxplugin
What is the name of your organizational unit?
  [Unknown]:  AA
What is the name of your organization?
  [Unknown]:  BB

```
Create Knox Ranger Plugin truststore, import Ranger Admin certificate<br>
> keytool -import -file /root/ranger-admin-trust.cer -alias rangeradmintrust -keystore ranger-plugin-truststore.jks

Secure stores<br>
> chown knox: *.jks<br>
> chmod 400 *jks<br>

Export Ranger Plugin certificate<br>
> keytool -export -keystore ranger-plugin-keystore.jks -alias rangerKnoxAgent -file ranger-knoxAgent-trust.cer<br>

On Ranger Admin node, import certificate into Ranger Admin trustore, use a different alias name.

> cd /etc/ranger/admin/conf<br>
> keytool -import -file /root/ranger-knoxAgent-trust.cer -alias rangerKnoxAgentTrust -keystore ranger-admin-truststore.jks<br>

## Configure Knox Ranger Plugin

Knox->Configs->Advanced->Advanced ranger-stlas-policymgr-ssl
| Property | Sample value |
| ----- | ------------ |
| xasecure.policymgr.clientssl.keystore | /etc/knox/conf/ranger-plugin-keystore.jks  |
| xasecure.policymgr.clientssl.keystore.password | secret |
| xasecure.policymgr.clientssl.truststore | /etc/knox/conf/ranger-plugin-truststore.jks |
| xasecure.policymgr.clientssl.truststore.password | secret |

Restart Knox and Ranger

Ranger Admin UI-> Access Manager -> <cluster_name>_knox <br>
Provide DN of Ranger Knox Plugin certificate to *Common Name for Certificate* field.

# Verify

Audit-> Plugins <br>

\<cluster>_knox should declare *HTTP Response Code* 200 with fresh date.