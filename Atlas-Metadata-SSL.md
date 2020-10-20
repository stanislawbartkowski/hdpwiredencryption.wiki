# Enable Atlas UI for SSL

https://docs.cloudera.com/HDPDocuments/HDP3/HDP-3.1.5/configuring-wire-encryption/content/configuring_apache_atlas_ssl.html

## Create keystore and truststore

On Atlase Metadata node, create keystore using CA-signed certificates or prepare self-signed certificates.

> cd /etc/atlas/conf<br>
> keytool -genkey -alias cert -keystore atlas-keystore-ui.jks -validity 360 <br>

Create trustore. If client authentication is set to false then keystore can be used as truststore also.

> keytool -export -keystore  atlas-keystore-ui.jks  -alias cert  -file atlas.cer<br>
> keytool -import -file atlas.cer -alias cert -keystore atlas-truststore-ui.jks<br>

> chown atlas: *jks<br>
> chmod 400 *jks<br>

## Create *jceks*

Next step is to create *jceks* file containing encrypted password protecting access to keystore and trustore.<br>

As "credential provider" use *jceks://file/etc/atlas/conf/atlas-ssl.jceks*<br>


> /usr/hdp/current/atlas-server/bin/cputil.py<br> 

or

> python2 /usr/hdp/current/atlas-server/bin/cputil.py<br> 

```
Please enter the full path to the credential provider: jceks://file/etc/atlas/conf/atlas-ssl.jceks
0    [main] WARN  org.apache.hadoop.util.NativeCodeLoader  - Unable to load native-hadoop library for your platform... using builtin-java classes where applicable
Please enter the password value for keystore.password:<keypass>
Please enter the password value for keystore.password again:<keypass>
```
> chown atlas: /etc/atlas/conf/atlas-ssl.jceks<br>
> chmod 400 /etc/atlas/conf/atlas-ssl.jceks<br>

## Configure Atlas for SSL

Ambari->Atlas->Configs->Advanced

*Advanced application-properties*
| Property | Value |
| ------- | ------ |
| atlas.enableTLS | true |

*Custom application-properties > Add Property*

| Property | Value |
| ----- | ----- |
| keystore.file | /etc/atlas/conf/atlas-keystore-ui.jks |
| truststore.file | /etc/atlas/conf/atlas-truststore-ui.jks|
| client.auth.enabled | true
| cert.stores.credential.provider.path | jceks://file/etc/atlas/conf/atlas-ssl.jceks
| atlas.ssl.exclude.cipher.suites | .*NULL.*, .*RC4.*, .*MD5.*, .*DES.*, .*DSS.*

Verify also that *atlas.rest.address* property is defined as secure HTTP. https://\<host name\>:21443

Restart Atlas Metadata service.

# Enable Atlas Ranger Plugin for SSL

Very similar steps like HDFS plugin only tailored for Atlas Metadata component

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

Ranger Admin UI-> Access Manager -> <cluster_name>_atlas <br>
Provide DN of Ranger Atlas Plugin certificate to *Common Name for Certificate* field.<br>
Make sure that *atlas.rest.address* contains secure URL, here https://hdm2.sb.com:21443. The secure port is *atlas.server.https.port* property in Atlas configuration.<br>
![](https://github.com/stanislawbartkowski/hdpwiredencryption/blob/master/images/Zrzut%20ekranu%20z%202020-10-20%2013-23-49.png)

# Verify

Audit-> Plugins <br>

\<cluster>_atlas should declare *HTTP Response Code* 200 with fresh date.

