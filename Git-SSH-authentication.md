
### 1. Generate keys (if not generated previously)

 `ssh-keygen -t rsa -b 4096`
> Generating public/private rsa key pair.

> Enter file in which to save the key: 

> Enter passphrase (empty for no passphrase): 

`eval $(ssh-agent -s)`

`ssh-add ~/.ssh/id_rsa`


### 2. Show pub key

`more ~/.ssh/id_rsa.pub`

### 3. Copy pub key to github

