`WS` `SRV1` `SRV2`  

# WS
```bash
ssh-keygen
```
```console
Generating public/private rsa key pair.
Enter file in which to save the key (/home/triton/.ssh/id_rsa):
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in /home/triton/.ssh/id_rsa.
Your public key has been saved in /home/triton/.ssh/id_rsa.pub.
The key fingerprint is:
SHA256:O+1W4033BIXHCT3fO2FB7OUyDHqxnERA06PxQ81bP9M triton@WS
The key's randomart image is:
+---[RSA 2048]----+
|         .++.+=+.|
|          ..B +**|
|           O B.*O|
|          o B **E|
|        S  . ..+=|
|         o  o .oo|
|        o .o + oo|
|         o. . . .|
|         ..      |
+----[SHA256]-----+
```

```bash
ssh-copy-id -i ~/.ssh/id_rsa.pub triton@srv1