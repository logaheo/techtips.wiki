
 `ssh-keygen -t rsa -b 4096`
> Generating public/private rsa key pair.

> Enter file in which to save the key: 

> Enter passphrase (empty for no passphrase): 

`eval $(ssh-agent -s)`

`ssh-add ~/.ssh/id_rsa`

`more ~/.ssh/id_rsa.pub`

_Copy pub key to github_

