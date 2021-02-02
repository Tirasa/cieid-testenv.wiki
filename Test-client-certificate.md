# CSR
```
openssl genrsa -out /tmp/first.key 2048
openssl req -new -key /tmp/first.key -out /tmp/first.csr -config demoCA/cie.cnf -sha256
```

# Self-signature
```
openssl ca -config demoCA/cie.cnf -in /tmp/first.csr -out /tmp/first.crt
```

# PKCS#12 Conversion
```
openssl pkcs12 -export -in /tmp/first.crt -inkey /tmp/first.key -certfile demoCA/cacert.pem -name 'Test PDC 1' -out /tmp/first.p12
```
