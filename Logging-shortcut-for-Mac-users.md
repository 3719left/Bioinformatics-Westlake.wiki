Open a terminal on you own laptop and type

`cd ~/.ssh`

Create a file named config

`nano config`

Type these in config file:

```
Host chem301
    HostName 172.16.43.55
    User yourusername
```

Add permission of the config file

`chmod 600 ~/.ssh/config`

log in now by

`ssh chem301`

Bravo!