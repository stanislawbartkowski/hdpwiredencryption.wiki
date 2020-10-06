# Ranger UI
Ranger Admin UI configuration for secure HTTP is pretty easy.

https://docs.cloudera.com/HDPDocuments/HDP3/HDP-3.1.5/configuring-wire-encryption/content/configuring_ambari_ranger_ssl_using_public_ca_certificates_configuring_ranger_admin.html

Several practical steps

# Preparation

Create Ranger Admin CA keystore. One can also reuse existing keystore deployed on the same node. Collect the configuration data.

| Parameter   | Sample value |
| ------------- | ------------- |
| Location of keystore  | /etc/security/serverKeys/truststore.jks 
| Keystore password | secret
| Keystore alias corresponding to certificate | server

Verify<br>
> keytool -list -keystore  /etc/security/serverKeys/truststore.jks 
```
Enter keystore password:  
Keystore type: jks
Keystore provider: SUN

Your keystore contains 1 entry

server, 2020-10-05, trustedCertEntry, 
Certificate fingerprint (SHA1): A9:EE:70:29:30:4B:62:27:64:90:F2:1E:A5:C0:08:93:73:BC:AC:32
```
# Configure

Ranger->Configs->Advanced<br>

| Parameter   | Description | Sample value
| ------------- | ------------- | ----------- |
| HTTP enabled  | Disable HTTP, HTTPS only | Off
| External URL | HTTPS URL | https://hdm2.sb.com:6182
| ranger.https.attrib.keystore.file | Keystore location | /etc/security/serverKeys/truststore.jks 
| ranger.service.https.attrib.keystore.pass | Keystore password | secret
| ranger.service.https.attrib.keystore.keyalias | Keystore alias | server
| ranger.service.https.attrib.ssl.enabled | SSL enable | On
| ranger.service.https.port | SSL port, should correspond to External URL | 6182
| ranger.service.https.attrib.keystore.file | The same value as provided for  ranger.https.attrib.keystore.file<br>Add in "Custom ranger-admin-site" panel  | /etc/security/serverKeys/truststore.jks

Restart Ranger component




