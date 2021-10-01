Notes adapted from <https://taskwarrior.org/support/faq.html#q12>.

``` sh
sudo certbot certonly # interactive prompts, or use:
# sudo certbot certonly --standalone -m $email --agree-tos --no-eff-email -d $domain
sudo chmod 0755 /etc/letsencrypt/{live,archive} # https://certbot.eff.org/docs/using.html?highlight=renew#where-are-my-certificates
# review link to provide access to privkey1.pem
cd $pki
./generate
./generate testing_account
```

```conf
# $TASKDDATA/config

ca.cert     = /path/to/pki/generated/files/ca.cert.pem
client.cert = /path/to/pki/generated/files/client.cert.pem
client.key  = /path/to/pki/generated/files/client.key.pem
server.cert = /etc/letsencrypt/live/$domain/fullchain.pem
server.key  = /etc/letsencrypt/live/$domain/privkey.pem
```

Check `taskd diagnostics` and make sure `privkey.pem` is readable. If
not, review
<https://certbot.eff.org/docs/using.html?highlight=renew#where-are-my-certificates>.

```conf
# $HOME/.taskrc

taskd.certificate = $home/.task/testing_account.cert.pem
taskd.key         = $home/.task/testing_account.key.pem
taskd.ca          = $home/.task/IdenTrustCommercialRootCA.txt
taskd.server      = $domain:53589
```

Contents of `IdenTrustCommercialRootCA.txt` are from
<https://www.identrust.com/identrust-commercial-root-ca-1>.
