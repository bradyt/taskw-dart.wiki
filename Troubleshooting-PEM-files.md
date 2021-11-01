From <https://github.com/GothenburgBitFactory/taskserver/tree/v1.1.0/pki>:

> Note, you can inspect any cert with the command:
>
>     $ gnutls-certtool -i --infile $CERT

> Validate a certificate with:
>
>     $ gnutls-certtool --verify --infile client.cert.pem --load-ca-certificate ca.cert.pem

Examples:

```sh
> certtool --verify --infile <server.cert> --load-ca-certificate <ca.cert>
> certtool --verify --infile /etc/letsencrypt/live/<domain>/fullchain.pem
```
