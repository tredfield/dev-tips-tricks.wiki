# SSL

```bash
# View contents of PEM certificate file
openssl x509 -text -noout < CERTIFICATE.pem
```

```bash
# convert pem to crt
openssl x509 -outform der -in your-cert.pem -out your-cert.crt
```

```bash
# convert cer to pem
openssl x509 -inform der -in certificate.cer -out certificate.pem
```

```bash
# retrieve cert from server and show
openssl s_client -showcerts -servername pokemoncenter.com -connect dev.api.pokemoncenter.com:443 2>/dev/null | openssl x509 -text -noout
````

- Sync mac certs with openssl and other tools installed with brew. This resolves issue where CA cert is trusted in keychain but not honored by other tools
  <https://akrabat.com/syncing-macos-keychain-certificates-with-homebrews-openssl/>

openssl s_client -showcerts -servername gnupg.org -connect gnupg.org:443 2>/dev/null | openssl x509 -inform pem -noout -text
openssl s_client -showcerts -servername ggs-runtime.isp.kube.t-mobile.com -connect ggs-runtime.isp.kube.t-mobile.com:443 2>/dev/null | openssl x509 -inform pem -noout -text
