# Grafana Dashboard on SSL

Enabling Grafana Dashboard for HTTPS is very easy and straightforward.

https://docs.cloudera.com/HDPDocuments/Ambari-2.6.1.5/bk_ambari-operations/content/setup_https_for_grafana.html

# Key and certificate

The key and certificate can be self-signed or CA-signed. The second option is applicable for the production environment.<br>

It is also possible to use existing HDFS/Yarn/MR/TEX certificates.<br>

On the node where Grafana Dashboard is deployed.

Transform jks to p12 format.

> cd /etc/ambari-metrics-grafana/conf<br>
> keytool -importkeystore -srckeystore /etc/security/serverKeys/keystore.jks -destkeystore ssl_keystore.p12 -deststoretype PKCS12 -srcalias cert<br>

Export key<br>
> openssl pkcs12 -info -in ssl_keystore.p12 -nodes -nocerts -out ams-grafana.key

Export certificate<br>
> openssl pkcs12 -info -in ssl_keystore.p12 -nodes -nokeys -out ams-grafana.crt

Secure key and certificate<br>
> chown ams: ams-grafana.crt<br>
> chown ams:hadoop ams-grafana.key<br>
> chmod 400 ams-grafana.crt<br>
> chmod 400 ams-grafana.key<br>

# Configure Grafana Dashboard

Ambari Metrics->Advanced->Configs<br>

*Advanced ams-grafana-ini*

| Property | Value |
| ---- | ---- |
| ca_cert | empty, default
| cert_file | (default) /etc/ambari-metrics-grafana/conf/ams-grafana.crt   
| cert_key | (default) /etc/ambari-metrics-grafana/conf/ams-grafana.key
| protocol | https |

Restart Ambari Metrics

# Verify

Launch Grafana Dashboard, make sure it is listening on secure port.












