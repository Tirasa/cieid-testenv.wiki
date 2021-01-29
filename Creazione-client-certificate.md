# Creazione della CA di test

```
mkdir demoCA
mkdir demoCA/private
mkdir demoCA/newcerts
touch demoCA/index.txt
echo 01 > demoCA/serial
openssl genrsa -out demoCA/private/cakey.pem 2048
openssl req -new -x509 -days 3650 -key demoCA/private/cakey.pem -out demoCA/cacert.pem
```

# Creazione della richiesta di certificato
```
openssl genrsa -out /tmp/first.key 2048
openssl req -new -key /tmp/first.key -out /tmp/first.csr -config cie.cnf -sha256
```

# Firma della richiesta da parte di demoCA
```
openssl ca -in /tmp/first.csr -out /tmp/first.crt
```

# Conversione in PKCS#12
```
openssl pkcs12 -export -in /tmp/first.crt -inkey /tmp/first.key -certfile demoCA/cacert.pem -name 'Test PDC 1' -out /tmp/first.p12
```