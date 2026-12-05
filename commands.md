# Commands

These are the commands I ran to build the CA, in order, with a note on why I ran each one. Steps 1 to 4 are written from my notes of the build, and the signing, verification, and inspection commands in steps 6 to 8 match my shell history. File names are the ones from my own run (`myCA.*`, `ray.test.*`, `app.ray.test.*`).

I worked in a folder in my home directory, `~/certs`, as a normal user, so I never needed `sudo`.

```
mkdir -p ~/certs
cd ~/certs
```

## 0. Check OpenSSL

```
openssl version
```
I checked that OpenSSL was installed before starting. Mine was 3.5.5.

## 1. Create the CA private key

```
openssl genrsa -des3 -out myCA.key 2048
```
This is the key that makes my CA a CA. Whoever holds it can issue certificates that clients would trust, so I protected it with a passphrase and kept it out of Git. I learned the hard way that the passphrase cannot be recovered, so I wrote it down.

## 2. Create the root certificate

```
openssl req -x509 -new -nodes -key myCA.key -sha256 -days 1825 -out myCA.pem
```
This turns the CA key into a self-signed root certificate. `-x509` tells OpenSSL to produce a certificate instead of a request. `myCA.pem` is the public part. It is the file a client installs to trust my CA.

OpenSSL asked me for subject details such as country and organization. In hindsight I would use placeholders instead of personal details, because they end up inside the certificate.

## 3. Create the server key

```
openssl genrsa -out ray.test.key 2048
```
This is the key for the server that will present the certificate. I did not encrypt it, because a web server normally has to start without someone typing a passphrase.

## 4. Create the certificate signing request (CSR)

```
openssl req -new -key ray.test.key -out ray.test.csr
```
The CSR carries the server's public key and subject details. I answered the prompts interactively.

I later realized my Common Name did not match the hostname I used in the SAN. A cleaner way, which skips the prompts and avoids personal details, is:

```
openssl req -new -key ray.test.key -out ray.test.csr \
  -subj "/C=GH/O=Ray Lab/CN=app.ray.test"
```
This replaces the command above and produces the same `ray.test.csr` that step 6 signs.

## 5. Write the extensions file

```
cat > app.ray.test.ext <<'EOF'
authorityKeyIdentifier=keyid,issuer
basicConstraints=CA:FALSE
keyUsage = digitalSignature, nonRepudiation, keyEncipherment, dataEncipherment
subjectAltName = @alt_names

[alt_names]
DNS.1 = app.ray.test
EOF
```
This file tells the CA what to put in the certificate. The important part is the SAN, because browsers check it instead of the Common Name. A copy is in `config/app.ray.test.ext`. I checked the file with `cat app.ray.test.ext` before using it, because a heredoc left open earlier had cost me time.

## 6. Sign the CSR with my CA

```
openssl x509 -req -in ray.test.csr -CA myCA.pem -CAkey myCA.key \
  -CAcreateserial -out app.ray.test.crt -days 825 -sha256 \
  -extfile app.ray.test.ext
```
This is the step where my CA vouches for the server. It asks for the CA key's passphrase and shows nothing as I type, which made it look stuck the first time. `-days 825` keeps the certificate under Apple's limit for user-added roots. `-CAcreateserial` made a `myCA.srl` file that tracks serial numbers.

## 7. Verify

```
openssl verify -CAfile myCA.pem app.ray.test.crt
```
Result:
```
app.ray.test.crt: OK
```

## 8. Inspect the certificate

```
openssl x509 -in app.ray.test.crt -noout -subject -issuer -dates -ext subjectAltName
```
I used this to read the subject, the issuer, the validity dates, and the SAN.

## 9. Install the root in the VM's trust store

```
sudo cp myCA.pem /usr/local/share/ca-certificates/myca.crt
sudo update-ca-certificates
```
The destination file has to end in `.crt` or it is ignored. After this, `openssl verify app.ray.test.crt` works without `-CAfile`.
