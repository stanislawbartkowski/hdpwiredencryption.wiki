# Enable NiFi UI for SSL, Ranger Plugin not active

Activating NiFi UI for SSL requires creating keystore and trustore, configuring NiFi using Ambari Console and defining the admin user. Before configuring, the NiFi service should be stopped.
<br>

CA-signed keystore and truststore.<br> 
To encrypt the communication, the NiFi instance is using certificates issued by "NIFI CERTIFICATE AUTHORITY" component. The keystore for this service can be found on a designed node as */etc/nifi/conf/nifi-certificate-authority-keystore.jks". But the "NIFI CERTIFICATE AUTHORITY" accepts only root certificate, particularly self-signed certificate, and I found it impossible to overcome. There is a procedure to inject Intermediate Certificate Authority but it is very hard to implement it.

https://docs.cloudera.com/HDPDocuments/HDF3/HDF-3.3.1/nifi-toolkit/content/using-an-existing-intermediate-certificate-authority-ca.html

So the description below is related only to self-signed certificate NiFi UI SSL communication.

## Keystore and trustore

The default location for keystore and trustore is */etc/nifi/conf/keystore.jks* and */etc/nifi/conf/truststore.jks*. Before enabling for SSL, the keystore and trustore can be removed and during the NiFi start, both keystores will be automatically recreated. *Keystore* as self-signed certificate and *truststore* will contain the certificate of "NIFI CERTIFICATE AUTHORITY" service.

After *keystore* is created, identify the DN of the certificate.

> keytool -list -keystore /etc/nifi/conf/keystore.jks -v
```
.......
Alias name: nifi-key
Creation date: 2020-10-15
Entry type: PrivateKeyEntry
Certificate chain length: 2
Certificate[1]:
Owner: CN=hdm2.sb.com, OU=NIFI
Issuer: CN=hdw2.sb.com, OU=NIFI
Serial number: 1752cdd7ffc00000000
Valid from: Thu Oct 15 17:25:15 CEST 2020 until: Sun Oct 15 17:25:15 CEST 2023
.......
```
DN from this example: **CN=hdm2.sb.com, OU=NIFI**. This DN is later used in the configuration, it is case sensitive and be sure to preserve all spaces inside the DN, here the space after the comma (,).

## Prepare client certificate

NiFi UI requires client certificate authentication. Use the CA-signed certificate or self-signed certificate.<br>
Self-signed certificate<br>
> openssl req -x509 -newkey rsa:4096 -keyout key.pem -out cert.pem -days 365<br>
> openssl pkcs12 -export -in cert.pem -inkey key.pem -out keystore.p12 -name adminclient<br>

Identify the DN of the certificate.
> keytool -list -keystore keystore.p12 -alias adminclient -v<br>
```
Entry type: PrivateKeyEntry
Certificate chain length: 1
Certificate[1]:
Owner: CN=SB, OU=EE, O=DD, L=CC, ST=BB, C=AA
Issuer: CN=SB, OU=EE, O=DD, L=CC, ST=BB, C=AA
```
DN in this example: **CN=SB, OU=EE, O=DD, L=CC, ST=BB, C=AA**. This DN is later used for configuration, it is case sensitive and be sure to preserve all spaces after commas (,).

## Import client certificate into NiFi truststore.

Move client certificate to NiFi node and import into NiFi truststore.

>cd /etc/nifi/conf<br>
>keytool -import -file /root/cert.pem -alias adminclient -keystore truststore.jks<br>

Any time the truststore is updated, the NiFi service should be restarted.

## Import client certificate into the browser

The client private certificate should be imported into Web browser. The method depends on the browser used. While launching the NiFi UI as secure HTTP, select this certificate for connection.

## Configure SSL

https://docs.cloudera.com/HDPDocuments/HDF3/HDF-3.5.1/nifi-authentication/content/enabling_ssl_with_a_nifi_certificate_authority.html

Ambari->NiFi->Configs->Advanced<br>
Advanced nifi-ambari-ssl-config
| Property | Description | Sample value
| ------- | ---------- | ---------- |
| Initial Admin Identity | The admin user, DN of the client certificate, make sure to preserve case and all spaces | CN=SB, OU=EE, O=DD, L=CC, ST=BB, C=AA
| Enable SSL? | | On
| Key password | Password of the private key, usually the same as keystore password | 
| Keystore path | Location of keystore | Default: {{nifi_config_dir}}/keystore.jks
| Keystore password | Keystore password, if keystore does not exist used for keystore creation | secret
| Truststore path | Location of truststore | Default: {{nifi_config_dir}}/truststore.jks
| Truststore password | | secret
| Node Identities | DN of NiFi node certificate, make sure to preserve case and all spaces | <property name="Node Identity 1">CN=hdm2.sb.com, OU=NIFI</property>

Important: any time *Initial Admin Identity* or *Node Identities* is modified, the following procedure should be applied.
* Stop NiFi service
* Remove the following files:
> rm  /var/lib/nifi/conf/users.xml<br>
> rm /var/lib/nifi/conf/authorizations.xml<br
* Restart NiFi service *users.xml* and *authorizations.xml" files will be recreated reflecting the changes. 

## Verify

Launch NiFi UI on a secure port. The *Initial Admin Identity* will be the initial administrator, further user management can be maintained through NiFi UI panels.


# Enable Nifi Ranger Plugin for SSL

**Important:** Although I was able to integrate Ambari and Nifi that way, it didn't seem to make much sense. The user in SSL client authentication is identified through certificate, for example: "CN=SB, OU=EE, O=DD, L=CC, ST=BB, C=AA". In Ambari, the user is identified through user name, for instance, Linux account or AD account and both cannot match each other. Requires further investigation.

Very similar steps like HDFS plugin by tailored for NiFi service

https://github.com/stanislawbartkowski/hdpwiredencryption/wiki/SSL-Ranger-UI-HDFS-Ranger-Plugin#hdfs-ranger-plugin

## Create keystores

On Nifi node, prepare Ranger plugin keystore. If more than NiFi nodes are used, share the keystore between the nodes.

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

On Ranger Admin node, import certificate into Ranger Admin truststore, use a different alias name.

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