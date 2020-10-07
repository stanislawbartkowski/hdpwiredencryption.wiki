# Enable SSL for HBase UI

Enabling secure HTTP for HBase UI is simple and straightforward. Details:<br>

https://docs.cloudera.com/HDPDocuments/HDP3/HDP-3.1.5/configuring-wire-encryption/content/enable_ssl_on_the_hbase_web_ui.html

# Prepare HBase UI keystore

The secure keystore can be created as self-signed or CA Certificate. The keystore should be created on HBase node. in case of HA enabled, the same copy of trustore should be located on both nodes at the same directory. <br>
Create  self-signed:
> cd /etc/hbase/conf<br>
> keytool -genkey -alias hbase -keyalg RSA -keysize 1024 -keystore truststore-ui.jks<br>
> chown hbase:hadoop truststore-ui.jks<br>
> chmod 440 truststore-ui.jks<br>

Make sure that password is correct.<br>
> keytool -list -keystore  truststore-ui.jks<br>
```
Enter keystore password:  
Keystore type: jks
Keystore provider: SUN

Your keystore contains 1 entry

cert, 2020-10-05, trustedCertEntry, 
Certificate fingerprint (SHA1): 9E:01:C8:73:41:17:6E:7E:50:E9:CE:CB:F8:CA:23:03:FC:4C:25:FC
```
# Configure 

HBase->Configs->Advanced<br>
Custom hbase-site<br>

| Parameter | Value |
| ---------| -------- |
| hbase.ssl.enabled | true
| hadoop.ssl.enabled | true
| ssl.server.keystore.keypassword | No necessary is entry is not protected by password
| ssl.server.keystore.password | secret
| ssl.server.keystore.location | /etc/hbase/conf/truststore-ui.jks

Restart HBase

# Test
Launch UI related to HBase and make sure that it opens as secure HTTP.

