The Broker manages key rotation within the database. That places the master key with the contents that key is encrypting, everything a bad actor needs to decrypt the sensitive content. Data Protection Keys allows for certificates to encrypt the master key in the database, which means the certificate must be present on every server in order to decrypt the master key.

In Linux, generate a x509 cert in pix format for .Net Data Protection Keys:

`openssl req -nodes -new -x509 -newkey rsa:2048 -keyout broker.key -out broker.cer -days 365 -subj /CN=broker`

`openssl pkcs12 -export -out broker.pfx -inkey broker.key -in broker.cer`

Then in the configuration for the web and worker services, set the following:
```json
"DataProtection": {
  "PfxCertPath": "/path/to/cert.pfx",
  "PfxCertPassword": ""
}
```