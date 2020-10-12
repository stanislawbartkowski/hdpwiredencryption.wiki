# Enable Storm UI for SSL

https://community.cloudera.com/t5/Community-Articles/How-to-enable-SSL-for-Storm-UI/ta-p/249009

## Prepare keystore

You can create CA-signed certificate and self-signed certificate.

>cd /etc/storm/conf<br>
> keytool -genkey -alias hbase -keyalg RSA -keysize 1024 -keystore keystore-ui.jks

Make keystore secure:

> chown storm: keystore-ui.jks<br>
> chmod 400 keystore-ui.jks

# Configure Storm

Ambari->Storm->Configs->Advanced<br>

Custom storm-site

| Parameter | Sample value |
| ---------- | ----------- |
| ui.https.key.password | secret
| ui.https.keystore.password | secret
| ui.https.keystore.path | /etc/storm/conf/keystore-ui.jks
| ui.https.keystore.type | jks
| ui.https.port | 8740

Restart Storm Service

# Verify

Open Storm UI, pay attention that it is using secure HTTP.

https://\<Storm monitor host\>:8740/index.html