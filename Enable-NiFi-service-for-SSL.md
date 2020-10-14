# Enable Nifi Ranger Plugin for SSL

Very similar steps like HDFS plugin by tailored for NiFi service

https://github.com/stanislawbartkowski/hdpwiredencryption/wiki/SSL-Ranger-UI-HDFS-Ranger-Plugin#hdfs-ranger-plugin

## Create keystores

On Nifi node, prepare Ranger plugin keystore. If more than NiFi nodes are used, share the keystors between the nodes.

> cd /etc/nifi/conf/<br>

Important: keep in mind CN name, do not use FQDN hostname, the CN name should be different than all other plugins CN names.

> keytool -genkey -keyalg RSA -alias rangerNifiAgent -keystore ranger-plugin-keystore.jks -validity 360 -keysize 2048<br>
```
Enter keystore password:  
What is your first and last name?
  [Unknown]:  rangernifiplugin
What is the name of your organizational unit?
  [Unknown]:  AA
What is the name of your organization?
  [Unknown]:  BB

```
Create Knox Nifi Plugin truststore, import Ranger Admin certificate<br>
> keytool -import -file /root/ranger-admin-trust.cer -alias rangeradmintrust -keystore ranger-plugin-truststore.jks

Secure stores<br>
> chown nifi:nifi *.jks<br>
> chmod 400 *jks<br>

Export Ranger Plugin certificate<br>
> keytool -export -keystore ranger-plugin-keystore.jks -alias rangerNifiAgent -file ranger-nifiAgent-trust.cer<br>

On Ranger Admin node, import certificate into Ranger Admin trustore, use a different alias name.

> cd /etc/ranger/admin/conf<br>
> keytool -import -file /root/ranger-nifiAgent-trust.cer -alias rangerNifiAgentTrust -keystore ranger-admin-truststore.jks<br>

## Configure Nifi Ranger Plugin

Nifi->Configs->Advanced->Advanced ranger-nifi-policymgr-ssl
| Property | Sample value |
| ----- | ------------ |
| owner.for.certificate | rangernifiplugin  (DN of the certificate)
| xasecure.policymgr.clientssl.keystore | /etc/nifi/conf/ranger-plugin-keystore.jks  |
| xasecure.policymgr.clientssl.keystore.password | secret |
| xasecure.policymgr.clientssl.truststore | /etc/nifi/conf/ranger-plugin-truststore.jks |
| xasecure.policymgr.clientssl.truststore.password | secret |

Restart Nifi and Ranger

Ranger Admin UI-> Access Manager -> <cluster_name>_nifi <br>
Provide DN of Ranger Knox Plugin certificate to *Common Name for Certificate* field (rangernifiplugin).

# Verify

Audit-> Plugins <br>

\<cluster>_nifi should declare *HTTP Response Code* 200 with fresh date.