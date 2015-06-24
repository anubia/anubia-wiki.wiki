# SSH and key pairs

## SSH basic connection

For a basic SSH connection to a remote server, you need to type:
```bash
ssh user@server
```
- `user` is the remote username
- `server` is remote hostname or ip (i.e. `ssh your_user@192.168.0.10`)
- This will use default port: 22
- This will use default key ids: ~/.ssh/id_rsa, ~/.ssh/id_dsa

If you need to use another port, you can use -p option:
```bash
ssh -p 8022 user@server
```
If you need to use another identity file, you can use -i option:
```bash
ssh -i ~/.ssh/id_rsa_secondary user@server
```

## Create RSA key pairs for SSH
This will create a key pair:
- Private key (without extension): keep it private and safe, do not share it!
- Public key (the one with .pub extension): this is the one to share.
```bash
ssh-keygen -b 4096 -t rsa -C "your_email@example.com"
```

## Authentication
### How to avoid introducing identity passphrase each time and also after each reboot

By default, SSH will ask for the passphrase each time you use an identity.
You can authenticate for your whole session with:
```bash
ssh-add ~/.ssh/id_rsa
```

You can set the validity timespan of SSH authentication with `-t time_in_seconds` option:
```bash
ssh-add  -t 31536000 ~/.ssh/id_rsa
```
In this example, timespan is set for 1 year = (365 days/year * 24h/day * 3600s/h) = 31536000s

### List SSH keys added

This will list SSH keys authentications currently added in this session:
```bash
ssh-add -l
```
