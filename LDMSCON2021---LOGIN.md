1. Place the key files (e.g. `user64_id_rsa` and `user64_id_rsa.pub`) into the `~/.ssh/` directory.

2. Add the following entries to `~/.ssh/config`
```
Host ldmscon2021
    Hostname ogc.us
    Port 65422
    User user64  # <-------------------------- Change to the assigned username
    IdentityFile ~/.ssh/user64_id_rsa  # <---- Change to the assigned key file
    IdentitiesOnly yes
```

3. ssh:
```sh
$ ssh ldmscon2021

[sshd:] (git-branch: --)
user64@headnode ~
$
```