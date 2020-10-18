# Ranger UI
Ranger Admin UI configuration for secure HTTP is pretty easy. 

https://docs.cloudera.com/HDPDocuments/HDP3/HDP-3.1.5/configuring-wire-encryption/content/configuring_ambari_ranger_ssl_using_public_ca_certificates_configuring_ranger_admin.html

Self-signed certificates.

https://docs.cloudera.com/HDPDocuments/HDP3/HDP-3.1.5/configuring-wire-encryption/content/configuring_ambari_ranger_ssl_using_a_self_signed_certificate_configuring_ranger_admin.html

Very informative YouTube video.<br>

https://www.youtube.com/watch?v=g6m-LII4zjE&feature=emb_title

More details about particular components<br>

https://github.com/stanislawbartkowski/hdpwiredencryption/wiki

Several practical steps

# Preparation

Discover how Ranger components are deployed. Usually, they are not packed on a single node.

| Service | Node |
| ----- | ----- |
| Ranger Admin | hdm2.sb.com
| UserSync | hdm2.sb.com
| TagSync | hdw2.sb.com

On Ranger Admin node, create Ranger Admin keystore using CA certificates or self-signed certificates. Collect the configuration data.

Self-signed certificates<br>
> cd /etc/ranger/admin/conf<br>
> keytool -genkey -keyalg RSA -alias rangeradmin -keystore ranger-admin-keystore.jks -validity 360 -keysize 2048<br>
> chown ranger:ranger ranger-admin-keystore.jks<br>
> chmod 400 ranger-admin-keystore.jks<br>

| Parameter   | Sample value |
| ------------- | ------------- |
| Location of keystore  | /etc/ranger/admin/conf/ranger-admin-keystore.jks 
| Keystore password | secret
| Keystore alias corresponding to certificate | server

Verify keystore and password<br>
> keytool -list -keystore  /etc/ranger/admin/conf/ranger-admin-keystore.jks 
```
Enter keystore password:  
Keystore type: jks
Keystore provider: SUN

Your keystore contains 1 entry

server, 2020-10-05, trustedCertEntry, 
Certificate fingerprint (SHA1): A9:EE:70:29:30:4B:62:27:64:90:F2:1E:A5:C0:08:93:73:BC:AC:32
```

Also, prepare truststore (not necessary keystore) for Ranger UserSync component. UserSync truststore should be created on the node where UserSync is running, it is usually a different node then Ranger Admin UI. The certificate in trustore should match certificate key in Ranger Admin keystore.

https://docs.cloudera.com/HDPDocuments/HDP3/HDP-3.1.5/configuring-wire-encryption/content/configuring_ambari_ranger_ssl_using_public_ca_certificates_configuring_ranger_usersync.html

On the machine where Ranger Admin is running, export Ranger Admin certificate
> keytool -export -keystore /etc/ranger/admin/conf/ranger-admin-keystore.jks -alias server -file ranger-admin-trust.cer<br>

Move the certificate to the machine where UserSync component is running. On the UserSync machine:
> cd /etc/ranger/usersync/conf/<br>
> keytool -import -file ranger-admin-trust.cer -alias rangeradmintrust -keystore truststore-usersync.jks<br>
> chown ranger:ranger truststore-usersync.jks <br>
> chmod 400 truststore-usersync.jks<br>

| Parameter | Sample value |
| ------------- | ------------- |
| Ranger UserSync truststore | /etc/ranger/usersync/conf/truststore-usersync.jks
| Ranger UserSync password | secret

The same for Ranger TagSync component. Move the ranger certificate to TagSync machine.<br> On the TagSync node create a truststore file.

> cd /etc/ranger/tagsync/conf<br>
> keytool -import -file ranger-admin-trust.cer -alias rangeradmintrust -keystore truststore-tagsync.jks<br>
> chown ranger:ranger truststore-tagsync.jks <br>
> chmod 400 truststore-tagsync.jks<br>

| Parameter | Sample value |
| ------------- | ------------- |
| Ranger TagSync truststore | /etc/ranger/tagsync/conf/truststore-tagsync.jks
| Ranger TagSync password | secret

# Configure

Ranger->Configs->Advanced<br>

| Parameter   | Description | Sample value
| ------------- | ------------- | ----------- |
| HTTP enabled  | Disable HTTP, HTTPS only | Off
| External URL | HTTPS URL | https://hdm2.sb.com:6182
| ranger.https.attrib.keystore.file | Keystore location | /etc/ranger/admin/conf/ranger-admin-keystore.jks
| ranger.service.https.attrib.keystore.pass | Keystore password | secret
| ranger.service.https.attrib.keystore.keyalias | Keystore alias | server
| ranger.service.https.attrib.ssl.enabled | SSL enable | On
| ranger.service.https.port | SSL port, should correspond to External URL | 6182
| ranger.service.https.attrib.keystore.file | The same value as provided for  ranger.https.attrib.keystore.file<br>Add in "Custom ranger-admin-site" panel  | /etc/ranger/admin/conf/ranger-admin-keystore.jks
| ranger.truststore.file | Truststore location (not documented in the HDP doc, but needed) | /etc/ranger/admin/conf/ranger-admin-truststore.jks
| ranger.truststore.alias | alias | rangertrust |
| ranger.truststore.password | password to read truststore | secret

Ranger->Configs->Advanced ranger-ugsync-site

| Parameter   | Description | Sample value
| ------------- | ------------- | ----------- |
| ranger.usersync.truststore.file | Ranger UserSync truststore | /etc/ranger/usersync/conf/truststore-usersync.jks
| ranger.usersync.truststore.password | UserSync truststore password| secret

Ranger->Configs->Advanced ranger-tagsync-policymgr-ssl

| Parameter   | Description | Sample value
| ------------- | ------------- | ----------- |
| xasecure.policymgr.clientssl.truststore | Ranger TagSync truststore | /etc/ranger/tagsync/conf/truststore-tagsync.jks
| xasecure.policymgr.clientssl.truststore.password | TagSync truststore password| secret

Restart Ranger component

# Verify

Launch Ranger UI console. Pat attention that it is accessed using a secure connection.

# HDFS Ranger Plugin

## Prepare Ranger HDF plugin keystore and truststore

On Ranger Admin node, export certificate:<br>

> cd /etc/ranger/admin/conf<br>
> keytool -export -keystore ranger-admin-keystore.jks -alias rangeradmin -file ranger-admin-trust.cer<br>

Move certificate to Namenode machine where Ranger HDFS plugin is installed

On Namenode/Ranger HDFS plugin machine.<br>

Create CA certified keystore or self-signed certificate. Very important: do not use FQDN machine name as CN in the certificate.

> keytool -genkey -keyalg RSA -alias rangerHdfsAgent -keystore ranger-plugin-keystore.jks -validity 360 -keysize 2048<br>

Mind *CN/What is your first and last name?* property, the name should be unique across all Ranger plugins.
```
Enter keystore password:  
Re-enter new password: 
What is your first and last name?
  [Unknown]:  hdfsrangerplugin
What is the name of your organizational unit?
...
```
> chown hdfs:hdfs ranger-plugin-keystore.jks<br>
> chmod 400 ranger-plugin-keystore.jks <br>

Create Ranger HDFS truststore, import Ranger Admin certificate.

> keytool -import -file /root/ranger-admin-trust.cer -alias rangeradmintrust -keystore ranger-plugin-truststore.jks <br>
> chmod 400 ranger-plugin-truststore.jks <br>
> chown hdfs:hdfs ranger-plugin-truststore.jks <br>
<br>
Export Ranger HDFS plugin certificate.<br>

> keytool -export -keystore ranger-plugin-keystore.jks -alias rangerHdfsAgent -file ranger-hdfsAgent-trust.cer<br>

Move certificate to Ranger Admin node.

## Create Ranger Admin truststore

On Ranger Admin node.

> cd /etc/ranger/admin/conf<br>
> keytool -import -file /root/ranger-hdfsAgent-trust.cer -alias rangerHdfsAgentTrust -keystore ranger-admin-truststore.jks<br>
> chmod 400 ranger-admin-truststore.jks<br>
> chown ranger:ranger ranger-admin-truststore.jks<br>

## Make Ranger Admin aware of truststore

> vi /usr/hdp/3.1.5.0-152/ranger-admin/ews/ranger-admin-services.sh<br>

```
JAVA_OPTS=" ${JAVA_OPTS} -Djavax.net.ssl.trustStore=/etc/ranger/admin/conf/ranger-admin-truststore.jks -Djavax.net.ssl.trustStorePassword=secret"
```

Restart Ranger service<br>

## Configure HDFS Ranger Plugin 

HDFS->Configs->Advanced->Advanced ranger-hdfs-policymgr-ssl 

| Property | Sample value |
| ------ | ----- |
| xasecure.policymgr.clientssl.keystore | /etc/hadoop/conf/ranger-plugin-keystore.jks
| xasecure.policymgr.clientssl.keystore.password | secret
| xasecure.policymgr.clientssl.truststore | /etc/hadoop/conf/ranger-plugin-truststore.jks
| xasecure.policymgr.clientssl.truststore.password | secret

Restart HDFS

## Finalize

The last stage is to apply Ranger HDFS plugin certificate in Ranger Policy Manager UI. Log on as ranger admin user and go to Access Manager->Resource Based Policies -> HDFS. Provide CN of the Ranger Plugin certificate as the value for *Common Name for Certificate*, here *rangerplugin*.

![](https://github.com/stanislawbartkowski/hdpwiredencryption/blob/master/images/Zrzut%20ekranu%20z%202020-10-08%2019-32-29.png)

## Verify

Audit->Plugin Status<br>
There should be a fresh entry with HTTP Response Code 200

![](https://github.com/stanislawbartkowski/hdpwiredencryption/blob/master/images/Zrzut%20ekranu%20z%202020-10-08%2019-42-00.png)

## Test

Run a simple test to be sure that Ranger HDFS policy is synchronizing with HDFS

# Step 1, create test directory

As *hdfs* user, create HDFS /datalake directory

> hdfs dfs -mkdir /datalake<br>

> hdfs dfs -ls /<br>
```
.........
drwxr-xr-x   - hdfs   hdfs            0 2020-10-17 19:24 /datalake
.........
```

# Step 2, try to copy

As not authorized user, try to copy a file into /datalake directory.

> su - sb<br>
> echo "Hello world" >t.txt<br>
>  hdfs dfs -copyFromLocal t.txt /datalake<br>
```
copyFromLocal: Permission denied: user=sb, access=WRITE, inode="/datalake":hdfs:hdfs:drwxr-xr-x
``` 

As expected, the *sb* user is denied

# Step 3, create Ranger policy

![](https://github.com/stanislawbartkowski/hdpwiredencryption/blob/master/images/Zrzut%20ekranu%20z%202020-10-17%2019-36-34.png)

# Step 4, try again

Wait a minute for Ranger and HDFS to synchronize.

> hdfs dfs -copyFromLocal t.txt /datalake<br>
>  hdfs dfs -cat /datalake/t.txt

```
Hello world

```

















