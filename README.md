# Private Certificate Authority Lab (Online Build)

I built a small private Certificate Authority (CA) with OpenSSL in an Ubuntu virtual machine, used it to sign a TLS certificate for a test hostname, and verified the result against my CA's root certificate.

This is a learning project, not a production setup. It is the first of two builds. Next I plan to rebuild it as an offline (air-gapped) two-tier CA with a root and an intermediate. More on that under [Next steps](#next-steps).

## Why I built it

I am working toward a career in cloud IAM and DevSecOps, and I kept running into certificates and trust without really understanding them. Building a CA by hand was the quickest way to see how the pieces fit together:

- what a CA key and a root certificate are,
- how a server asks for a certificate (a CSR),
- how the CA signs it,
- why browsers insist on a Subject Alternative Name (SAN),
- and how a client decides whether to trust the result.

## Environment

| Item | Value |
|---|---|
| Host | MacBook Air (Apple Silicon) |
| Virtualization | UTM |
| Guest OS | Ubuntu (ARM64) |
| OpenSSL | 3.5.5 |
| Network | On (online build) |

## How it fits together

```
  My CA (self-signed root)
        |  signs
        v
  Server certificate for app.ray.test
```

In this build my root CA signs the server certificate directly. That was enough to learn the mechanics, but a real setup keeps the root offline and signs with an intermediate. That is what I want to build next.

## What I did

1. Generated a CA private key and protected it with a passphrase.
2. Created a self-signed root certificate from that key.
3. Generated a server private key and a certificate signing request (CSR).
4. Wrote an extensions file to define the SAN and limit what the certificate can be used for.
5. Signed the CSR with my CA.
6. Verified the certificate against my root certificate.

Every command, with my notes on why I ran it, is in [commands.md](commands.md).

## Result

```
$ openssl verify -CAfile myCA.pem app.ray.test.crt
app.ray.test.crt: OK
```

The same result in the VM's terminal:

![Terminal showing app.ray.test.crt: OK](screenshots/verify-ok.png)

## What the extensions file does

| Line | What I understand it to do |
|---|---|
| `authorityKeyIdentifier=keyid,issuer` | Ties the certificate back to the CA that signed it. |
| `basicConstraints=CA:FALSE` | Marks this as an ordinary certificate that cannot sign other certificates. |
| `keyUsage = ...` | Limits what the key may be used for (signing, key encipherment, data encipherment). |
| `subjectAltName = @alt_names` | Lists the hostnames the certificate is valid for. Browsers check this field rather than the Common Name. |

## Choices I made

- I protected the CA key with a passphrase and kept every key out of this repo with a `.gitignore`.
- I used the reserved `.test` domain for hostnames so they can never clash with a real website.
- I set the certificate lifetime to 825 days for this local lab. Apple’s public TLS certificate lifetime limits apply to certificates issued by preinstalled root CAs, not certificates issued by a user-added root like mine. I used a local test CA, so this limit wasn’t necessary for the project.

## What this build does not do

- **It is single tier.** The root signs the server certificate directly. A real deployment keeps the root offline.
- **It is not air-gapped.** The VM had network access, so the CA key was never isolated.
- **The VM disk is not encrypted.** The keys sat on an unencrypted virtual disk.
- **There is no revocation.** I did not set up a CRL or OCSP.
- **The keys are throwaway.** None of this should be reused for anything real.

## Problems I ran into

I hit a fair number of errors along the way, mostly file names, paths, and shell mistakes. I wrote them up in [troubleshooting.md](troubleshooting.md).

## What I learned


- The CA key is the most sensitive file in the whole setup. Whoever holds it can issue certificates that clients will trust, which is why I protected it with a passphrase and why a real root CA is kept offline.
- A certificate can be perfectly valid and still be rejected if it has no Subject Alternative Name or if the client does not trust the CA. Trust comes from the client installing the root, not from the certificate itself.
- Most of my time went on small mistakes: a file name that did not match, a path without a leading slash, a command pasted without its closing line. I now check names with `ls` before running a command and keep notes as I go.
- When OpenSSL asks for a passphrase it shows nothing as you type, so it looks frozen. It is just waiting.

## Next steps

- Rebuild with a **root CA and an intermediate CA**, and sign the server certificate with the intermediate.
- Repeat the build with the VM's **network device removed** to simulate an air gap, then compare the two runs.
- Move the root key onto **encrypted storage**.
- Generate a **CRL** and try revoking a certificate.
- Add `extendedKeyUsage = serverAuth` to the extensions file, since some clients expect it on a server certificate.
- Write a script that issues a certificate with one command.

## References

I followed these while learning, then worked through the steps again in my own words.

- Delicious Brains, "How to Create Your Own SSL Certificate Authority for Local HTTPS Development"
- KeepItTechie, "Build Your Own Certificate Authority on Linux (Self-Signed SSL Certs)" (YouTube)
- OpenSSL documentation: `openssl-req`, `openssl-x509`, `x509v3_config`
