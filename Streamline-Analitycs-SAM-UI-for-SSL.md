# Prepare keystore and truststore

Although it is not documented clearly, moving SAM UI to secure HTTP is easy and straightforward.

Use CA-signed certificates or self-signed certificates to create keystore and trustore.

Identify the node(s) where SAM component is running. If there is more than one, share the same copy of stores across them in the same location.

> cd /etc/streamline/conf/<br>
> keytool -genkey -alias cert -keyalg RSA -keysize 1024 -keystore keystore-ui.jks<br>

Create truststore

> keytool -export -keystore keystore-ui.jks -alias cert -file cert.cer<br>
> keytool -import -file cert.cer -alias cert -keystore truststore-ui.jks

Secure key and trust stores.

> chown streamline: *.jks<br>
> chmod 440 *.jks<br>

# Configure Streamline Analytics Manager

Ambari->Streaming Analytics Manager->Configs->Advanced
<br>
Advanced streamline-ssl-config

| Property | Value
| -------- | --------- |
| KeyStore Password | secret |
| KeyStore path | /etc/streamline/conf/keystore-ui.jks |
| Keystore Type | jks
| Enable SSL | on
| TrustStore Password | secret
| TrustStore path | /etc/streamline/conf/truststore-ui.jks
| TrustStore Type | jks

Restart Streaming Analytics Service 

# Verify

Launch *SAM UI*. Pay attention that it is opening using secure HTTP.

