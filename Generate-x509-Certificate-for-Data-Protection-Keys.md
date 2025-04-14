The Broker manages keyring rotation within the database. That places the master key with the encrypted contents, everything a bad actor needs to decrypt the sensitive content. Data Protection Keys allows for certificates to encrypt the master key, which the master key must be present on every server in order to decrypt the master key in the database.

In Linux, generate a x509 cert in pix format for .Net Data Protection Keys:

`openssl req -nodes -new -x509 -newkey rsa:2048 -keyout localhost.key -out localhost.cer -days 365 -subj /CN=localhost`

`openssl pkcs12 -export -out localhost.pfx -inkey localhost.key -in localhost.cer`

Then in the configuration for the web and worker services, set the following:
```json
"DataProtection": {
  "PfxCertPath": "/path/to/cert.pfx",
  "PfxCertPassword": ""
}
```