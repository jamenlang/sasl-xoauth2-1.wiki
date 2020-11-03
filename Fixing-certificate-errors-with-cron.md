If you're seeing the error

`TokenStore::Refresh: http error: error setting certificate verify locations: ...`

Make a small bash script, I named mine `fix_certs.sh`

This will copy over new certificate files in the event that ca-certificates is updated.

```
#!/bin/bash
mkdir -p /var/spool/postfix/etc/ssl/certs
cp /etc/ssl/certs/ca-certificates.crt /var/spool/postfix/etc/ssl/certs/ca-certificates.crt

# and if you're using postmulti add multiple instances.
mkdir -p /var/spool/postfix-2/etc/ssl/certs
cp /etc/ssl/certs/ca-certificates.crt /var/spool/postfix-2/etc/ssl/certs/ca-certificates.crt
```

Make the script executable with `chmod +x`

`$ sudo chmod +x fix_certs.sh`

Run it as often as you'd like with cron.

If you have multiple instances of postmulti, check out [this gist](https://gist.github.com/jamenlang/49513b92f2d063ea132ee583395c75e7) for dynamically managing postmulti instances.